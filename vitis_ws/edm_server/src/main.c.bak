/*
 * EDM Bare Metal Server
 * TCP server for EDM controller on QMTech Zynq-7010 with AD9226 ADC.
 * Streams status JSON and waveform data to the operator console.
 */

#include <stdio.h>
#include <string.h>
#include "xparameters.h"
#include "xil_io.h"
#include "xil_printf.h"
#include "xil_cache.h"
#include "xscutimer.h"
#include "xscugic.h"
#include "lwip/tcp.h"
#include "lwip/init.h"
#include "netif/xadapter.h"

/* EDM Register Map at AXI GP0 base */
#define EDM_BASE       0x43C00000
#define REG_TON        (EDM_BASE + 0x00)
#define REG_TOFF       (EDM_BASE + 0x04)
#define REG_ENABLE     (EDM_BASE + 0x08)
#define REG_PULSE_CNT  (EDM_BASE + 0x0C)
#define REG_HV_ENABLE  (EDM_BASE + 0x10)
#define REG_CAP_LEN    (EDM_BASE + 0x14)
#define REG_WAVE_CNT   (EDM_BASE + 0x18)
#define REG_CH1        (EDM_BASE + 0x1C)
#define REG_CH2        (EDM_BASE + 0x20)
#define REG_TEMP       (EDM_BASE + 0x24)
#define REG_GAP_SUM    (EDM_BASE + 0x28)
#define REG_GAP_COUNT  (EDM_BASE + 0x2C)
#define BRAM_BASE      (EDM_BASE + 0x800)

#define TCP_PORT       5006
#define CLK_MHZ        50   /* FCLK0 = 50 MHz */

/* lwIP globals */
static struct netif server_netif;
struct netif *echo_netif = &server_netif;  /* referenced by platform_zynq.c */
extern volatile int TcpFastTmrFlag;
extern volatile int TcpSlowTmrFlag;
void tcp_fasttmr(void);
void tcp_slowtmr(void);
void lwip_init(void);

/* Platform functions (from Xilinx BSP) */
void platform_setup_timer(void);
void platform_enable_interrupts(void);

/* Client tracking */
#define MAX_CLIENTS 4
static struct tcp_pcb *clients[MAX_CLIENTS];
static int num_clients = 0;

/* Status polling */
static u32 last_wave_cnt = 0;
static int poll_counter = 0;

/*--- EDM Register Access ---*/
static inline u32 edm_read(u32 offset) {
    return Xil_In32(EDM_BASE + offset);
}

static inline void edm_write(u32 offset, u32 value) {
    Xil_Out32(EDM_BASE + offset, value);
}

/*--- TCP Server Callbacks ---*/

static err_t client_recv(void *arg, struct tcp_pcb *tpcb, struct pbuf *p, err_t err)
{
    if (p == NULL) {
        /* Client disconnected */
        tcp_close(tpcb);
        for (int i = 0; i < MAX_CLIENTS; i++) {
            if (clients[i] == tpcb) {
                clients[i] = NULL;
                num_clients--;
                xil_printf("Client disconnected (%d active)\r\n", num_clients);
                break;
            }
        }
        return ERR_OK;
    }

    /* Process received command */
    char *data = (char *)p->payload;
    if (p->len > 0) {
        /* Parse JSON commands from operator console */
        /* Format: {"cmd":"set_ton","value":1000}\n */
        if (strstr(data, "set_ton")) {
            char *v = strstr(data, "value");
            if (v) {
                int val = 0;
                sscanf(v, "value\":%d", &val);
                edm_write(0x00, val);
            }
        } else if (strstr(data, "set_toff")) {
            char *v = strstr(data, "value");
            if (v) {
                int val = 0;
                sscanf(v, "value\":%d", &val);
                edm_write(0x04, val);
            }
        } else if (strstr(data, "set_enable")) {
            char *v = strstr(data, "value");
            if (v) {
                int val = 0;
                sscanf(v, "value\":%d", &val);
                edm_write(0x08, val);
            }
        } else if (strstr(data, "set_capture_len")) {
            char *v = strstr(data, "value");
            if (v) {
                int val = 0;
                sscanf(v, "value\":%d", &val);
                edm_write(0x14, val);
            }
        }
    }

    tcp_recved(tpcb, p->len);
    pbuf_free(p);
    return ERR_OK;
}

static err_t client_accept(void *arg, struct tcp_pcb *newpcb, err_t err)
{
    if (num_clients >= MAX_CLIENTS) {
        tcp_close(newpcb);
        return ERR_MEM;
    }

    for (int i = 0; i < MAX_CLIENTS; i++) {
        if (clients[i] == NULL) {
            clients[i] = newpcb;
            num_clients++;
            break;
        }
    }

    tcp_recv(newpcb, client_recv);
    xil_printf("Client connected (%d active)\r\n", num_clients);
    return ERR_OK;
}

static void start_tcp_server(void)
{
    struct tcp_pcb *pcb = tcp_new();
    tcp_bind(pcb, IP_ADDR_ANY, TCP_PORT);
    pcb = tcp_listen(pcb);
    tcp_accept(pcb, client_accept);
    xil_printf("EDM server listening on port %d\r\n", TCP_PORT);
}

/*--- Status Streaming ---*/

static void send_status(void)
{
    u32 ch1 = edm_read(0x1C) & 0xFFF;
    u32 ch2 = edm_read(0x20) & 0xFFF;
    u32 pc  = edm_read(0x0C);
    u32 hv  = edm_read(0x10) & 1;
    u32 en  = edm_read(0x08) & 1;
    u32 gs  = edm_read(0x28);
    u32 gc  = edm_read(0x2C);

    float gap_avg = (gc > 0) ? (float)gs / (float)gc : 0.0f;

    char buf[256];
    int len = snprintf(buf, sizeof(buf),
        "{\"type\":\"status\",\"ch1\":%lu,\"ch2\":%lu,"
        "\"pulse_count\":%lu,\"hv_enable\":%lu,\"enable\":%lu,"
        "\"gap_avg\":%.1f}\n",
        (unsigned long)ch1, (unsigned long)ch2,
        (unsigned long)pc, (unsigned long)hv, (unsigned long)en,
        gap_avg);

    for (int i = 0; i < MAX_CLIENTS; i++) {
        if (clients[i] != NULL) {
            err_t err = tcp_write(clients[i], buf, len, TCP_WRITE_FLAG_COPY);
            if (err == ERR_OK)
                tcp_output(clients[i]);
        }
    }
}

static void send_waveform(void)
{
    u32 wave_cnt = edm_read(0x18);
    if (wave_cnt == last_wave_cnt)
        return;
    last_wave_cnt = wave_cnt;

    u32 cap_len = edm_read(0x14);
    if (cap_len == 0 || cap_len > 512)
        return;

    /* Read BRAM samples */
    char buf[64];
    int hdr_len = snprintf(buf, sizeof(buf),
        "{\"type\":\"waveform\",\"count\":%lu,\"samples\":[",
        (unsigned long)wave_cnt);

    for (int i = 0; i < MAX_CLIENTS; i++) {
        if (clients[i] == NULL) continue;

        tcp_write(clients[i], buf, hdr_len, TCP_WRITE_FLAG_COPY);

        for (u32 j = 0; j < cap_len; j++) {
            u32 sample = Xil_In32(BRAM_BASE + j * 4);
            char sbuf[16];
            int slen = snprintf(sbuf, sizeof(sbuf), "%s%lu",
                (j > 0) ? "," : "", (unsigned long)sample);
            tcp_write(clients[i], sbuf, slen, TCP_WRITE_FLAG_COPY);
        }

        tcp_write(clients[i], "]}\n", 3, TCP_WRITE_FLAG_COPY);
        tcp_output(clients[i]);
    }
}

/*--- Main ---*/

int main(void)
{
    ip_addr_t ipaddr, netmask, gw;
    unsigned char mac[] = {0x00, 0x0a, 0x35, 0x00, 0x1e, 0x53};

    xil_printf("\r\n=== EDM Bare Metal Server ===\r\n");

    /* Test EDM registers */
    xil_printf("Testing AXI at 0x%08X...\r\n", EDM_BASE);
    u32 test = edm_read(0x00);
    xil_printf("  Ton = %lu\r\n", (unsigned long)test);
    edm_write(0x00, 500);  /* 10us at 50MHz */
    test = edm_read(0x00);
    xil_printf("  Ton after write = %lu\r\n", (unsigned long)test);

    /* Safe defaults */
    edm_write(0x08, 0);       /* enable = 0 */
    edm_write(0x14, 100);     /* capture_len = 100 */
    edm_write(0x00, 500);     /* Ton = 10us at 50MHz */
    edm_write(0x04, 4500);    /* Toff = 90us at 50MHz */
    xil_printf("EDM registers OK\r\n");

    /* Initialize lwIP */
    lwip_init();

    /* DHCP */
    ipaddr.addr = 0;
    netmask.addr = 0;
    gw.addr = 0;

    if (!xemac_add(&server_netif, &ipaddr, &netmask, &gw, mac,
                   XPAR_XEMACPS_0_BASEADDR)) {
        xil_printf("ERROR: xemac_add failed\r\n");
        return -1;
    }
    netif_set_default(&server_netif);
    platform_enable_interrupts();
    netif_set_up(&server_netif);

    /* DHCP */
    dhcp_start(&server_netif);
    xil_printf("Waiting for DHCP...\r\n");

    int dhcp_timeout = 50;
    while (server_netif.ip_addr.addr == 0 && dhcp_timeout > 0) {
        xemacif_input(&server_netif);
        if (TcpFastTmrFlag) { tcp_fasttmr(); TcpFastTmrFlag = 0; }
        if (TcpSlowTmrFlag) { tcp_slowtmr(); TcpSlowTmrFlag = 0; }
        dhcp_timeout--;
    }

    if (server_netif.ip_addr.addr == 0) {
        xil_printf("DHCP timeout, using 192.168.2.10\r\n");
        IP4_ADDR(&server_netif.ip_addr, 192, 168, 2, 10);
        IP4_ADDR(&server_netif.netmask, 255, 255, 255, 0);
        IP4_ADDR(&server_netif.gw, 192, 168, 2, 1);
    }

    xil_printf("IP: %d.%d.%d.%d\r\n",
        ip4_addr1(&server_netif.ip_addr),
        ip4_addr2(&server_netif.ip_addr),
        ip4_addr3(&server_netif.ip_addr),
        ip4_addr4(&server_netif.ip_addr));

    /* Start TCP server */
    start_tcp_server();

    /* Main loop */
    while (1) {
        if (TcpFastTmrFlag) { tcp_fasttmr(); TcpFastTmrFlag = 0; }
        if (TcpSlowTmrFlag) { tcp_slowtmr(); TcpSlowTmrFlag = 0; }
        xemacif_input(&server_netif);

        /* Send status every ~200 iterations (~200 Hz) */
        poll_counter++;
        if (poll_counter >= 200) {
            send_status();
            send_waveform();
            poll_counter = 0;
        }
    }

    return 0;
}
