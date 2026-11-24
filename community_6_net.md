# net

*Community 6 | 14 files | cohesion 0.60*

## Definition

This community groups 14 file(s) rooted at `net` with dominant language c (cohesion 0.60). Central symbols: `CHECK`, `DRIVERS_VIRTIO_NET_H`, `LNX_AF_INET`, `LNX_EAFNOSUPPORT`, `LNX_EAGAIN`, `LNX_EALREADY`, `LNX_EBADF`, `LNX_ECONNREFUSED`. Core file: [`net/net.c`](https://github.com/grisuno/miniOS/blob/a9f8c5e4f9e061b989960360482bae046dad286a/net/net.c) (157 symbols). Documented purpose: Docstring: drivers/virtio_net.c -- Polled legacy virtio-net driver..

## Files

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`drivers/virtio_net.c`](https://github.com/grisuno/miniOS/blob/a9f8c5e4f9e061b989960360482bae046dad286a/drivers/virtio_net.c) | c | infrastructure | 44 | yes |
| [`headers/drivers/virtio_net.h`](https://github.com/grisuno/miniOS/blob/a9f8c5e4f9e061b989960360482bae046dad286a/headers/drivers/virtio_net.h) | h | infrastructure | 9 | yes |
| [`headers/net.h`](https://github.com/grisuno/miniOS/blob/a9f8c5e4f9e061b989960360482bae046dad286a/headers/net.h) | h | utility | 103 | yes |
| [`headers/net/rtl8139.h`](https://github.com/grisuno/miniOS/blob/a9f8c5e4f9e061b989960360482bae046dad286a/headers/net/rtl8139.h) | h | utility | 8 | no |
| [`headers/tls.h`](https://github.com/grisuno/miniOS/blob/a9f8c5e4f9e061b989960360482bae046dad286a/headers/tls.h) | h | utility | 73 | yes |
| [`headers/tls_port.h`](https://github.com/grisuno/miniOS/blob/a9f8c5e4f9e061b989960360482bae046dad286a/headers/tls_port.h) | h | utility | 49 | yes |
| [`headers/tls_roots.h`](https://github.com/grisuno/miniOS/blob/a9f8c5e4f9e061b989960360482bae046dad286a/headers/tls_roots.h) | h | utility | 0 | yes |
| [`net/net.c`](https://github.com/grisuno/miniOS/blob/a9f8c5e4f9e061b989960360482bae046dad286a/net/net.c) | c | utility | 157 | yes |
| [`net/rtl8139.c`](https://github.com/grisuno/miniOS/blob/a9f8c5e4f9e061b989960360482bae046dad286a/net/rtl8139.c) | c | utility | 29 | no |
| [`net/tls.c`](https://github.com/grisuno/miniOS/blob/a9f8c5e4f9e061b989960360482bae046dad286a/net/tls.c) | c | utility | 27 | yes |
| [`net/tls_crypto.c`](https://github.com/grisuno/miniOS/blob/a9f8c5e4f9e061b989960360482bae046dad286a/net/tls_crypto.c) | c | utility | 78 | yes |
| [`net/tls_x509.c`](https://github.com/grisuno/miniOS/blob/a9f8c5e4f9e061b989960360482bae046dad286a/net/tls_x509.c) | c | utility | 23 | yes |
| [`progs/tls_u/tls_u_main.c`](https://github.com/grisuno/miniOS/blob/a9f8c5e4f9e061b989960360482bae046dad286a/progs/tls_u/tls_u_main.c) | c | utility | 5 | yes |
| [`tls_test.c`](https://github.com/grisuno/miniOS/blob/a9f8c5e4f9e061b989960360482bae046dad286a/tls_test.c) | c | testing | 23 | yes |

## Key Symbols

- `VNET_VENDOR` (macro, [`drivers/virtio_net.c:29`](https://github.com/grisuno/miniOS/blob/a9f8c5e4f9e061b989960360482bae046dad286a/drivers/virtio_net.c#L29)) `#define VNET_VENDOR`
- `VNET_DEV_LEGACY` (macro, [`drivers/virtio_net.c:30`](https://github.com/grisuno/miniOS/blob/a9f8c5e4f9e061b989960360482bae046dad286a/drivers/virtio_net.c#L30)) `#define VNET_DEV_LEGACY`
- `VNET_DEV_TRANS` (macro, [`drivers/virtio_net.c:31`](https://github.com/grisuno/miniOS/blob/a9f8c5e4f9e061b989960360482bae046dad286a/drivers/virtio_net.c#L31)) `#define VNET_DEV_TRANS`
- `VNET_F_ACK` (macro, [`drivers/virtio_net.c:33`](https://github.com/grisuno/miniOS/blob/a9f8c5e4f9e061b989960360482bae046dad286a/drivers/virtio_net.c#L33)) `#define VNET_F_ACK`
- `VNET_F_DRIVER` (macro, [`drivers/virtio_net.c:34`](https://github.com/grisuno/miniOS/blob/a9f8c5e4f9e061b989960360482bae046dad286a/drivers/virtio_net.c#L34)) `#define VNET_F_DRIVER`
- `VNET_F_OK` (macro, [`drivers/virtio_net.c:35`](https://github.com/grisuno/miniOS/blob/a9f8c5e4f9e061b989960360482bae046dad286a/drivers/virtio_net.c#L35)) `#define VNET_F_OK`
- `VNET_F_DRIVER_OK` (macro, [`drivers/virtio_net.c:36`](https://github.com/grisuno/miniOS/blob/a9f8c5e4f9e061b989960360482bae046dad286a/drivers/virtio_net.c#L36)) `#define VNET_F_DRIVER_OK`
- `VNET_QNUM` (macro, [`drivers/virtio_net.c:38`](https://github.com/grisuno/miniOS/blob/a9f8c5e4f9e061b989960360482bae046dad286a/drivers/virtio_net.c#L38)) `#define VNET_QNUM`
- `VNET_DESC_SZ` (macro, [`drivers/virtio_net.c:39`](https://github.com/grisuno/miniOS/blob/a9f8c5e4f9e061b989960360482bae046dad286a/drivers/virtio_net.c#L39)) `#define VNET_DESC_SZ`
- `VNET_AVAIL_OFF` (macro, [`drivers/virtio_net.c:40`](https://github.com/grisuno/miniOS/blob/a9f8c5e4f9e061b989960360482bae046dad286a/drivers/virtio_net.c#L40)) `#define VNET_AVAIL_OFF`
- `VNET_USED_OFF` (macro, [`drivers/virtio_net.c:41`](https://github.com/grisuno/miniOS/blob/a9f8c5e4f9e061b989960360482bae046dad286a/drivers/virtio_net.c#L41)) `#define VNET_USED_OFF`
- `VNET_QAREA` (macro, [`drivers/virtio_net.c:42`](https://github.com/grisuno/miniOS/blob/a9f8c5e4f9e061b989960360482bae046dad286a/drivers/virtio_net.c#L42)) `#define VNET_QAREA`
- `VNET_DESC_NEXT` (macro, [`drivers/virtio_net.c:44`](https://github.com/grisuno/miniOS/blob/a9f8c5e4f9e061b989960360482bae046dad286a/drivers/virtio_net.c#L44)) `#define VNET_DESC_NEXT`
- `VNET_DESC_WRITE` (macro, [`drivers/virtio_net.c:45`](https://github.com/grisuno/miniOS/blob/a9f8c5e4f9e061b989960360482bae046dad286a/drivers/virtio_net.c#L45)) `#define VNET_DESC_WRITE`
- `VNET_Q_RX` (macro, [`drivers/virtio_net.c:47`](https://github.com/grisuno/miniOS/blob/a9f8c5e4f9e061b989960360482bae046dad286a/drivers/virtio_net.c#L47)) `#define VNET_Q_RX`
- `VNET_Q_TX` (macro, [`drivers/virtio_net.c:48`](https://github.com/grisuno/miniOS/blob/a9f8c5e4f9e061b989960360482bae046dad286a/drivers/virtio_net.c#L48)) `#define VNET_Q_TX`
- `VNET_HDR_LEN` (macro, [`drivers/virtio_net.c:50`](https://github.com/grisuno/miniOS/blob/a9f8c5e4f9e061b989960360482bae046dad286a/drivers/virtio_net.c#L50)) `#define VNET_HDR_LEN`
- `VNET_RX_BUFS` (macro, [`drivers/virtio_net.c:51`](https://github.com/grisuno/miniOS/blob/a9f8c5e4f9e061b989960360482bae046dad286a/drivers/virtio_net.c#L51)) `#define VNET_RX_BUFS`
- `VNET_RX_SIZE` (macro, [`drivers/virtio_net.c:52`](https://github.com/grisuno/miniOS/blob/a9f8c5e4f9e061b989960360482bae046dad286a/drivers/virtio_net.c#L52)) `#define VNET_RX_SIZE`
- `VNET_TX_SIZE` (macro, [`drivers/virtio_net.c:53`](https://github.com/grisuno/miniOS/blob/a9f8c5e4f9e061b989960360482bae046dad286a/drivers/virtio_net.c#L53)) `#define VNET_TX_SIZE`
- `VNET_MIN_FRAME` (macro, [`drivers/virtio_net.c:54`](https://github.com/grisuno/miniOS/blob/a9f8c5e4f9e061b989960360482bae046dad286a/drivers/virtio_net.c#L54)) `#define VNET_MIN_FRAME`
- `VNET_MAX_FRAME` (macro, [`drivers/virtio_net.c:55`](https://github.com/grisuno/miniOS/blob/a9f8c5e4f9e061b989960360482bae046dad286a/drivers/virtio_net.c#L55)) `#define VNET_MAX_FRAME`
- `VNET_TMO_MS` (macro, [`drivers/virtio_net.c:56`](https://github.com/grisuno/miniOS/blob/a9f8c5e4f9e061b989960360482bae046dad286a/drivers/virtio_net.c#L56)) `#define VNET_TMO_MS`
- `VNET_POLL_MAX` (macro, [`drivers/virtio_net.c:57`](https://github.com/grisuno/miniOS/blob/a9f8c5e4f9e061b989960360482bae046dad286a/drivers/virtio_net.c#L57)) `#define VNET_POLL_MAX`
- `VNET_CFG_MAC` (macro, [`drivers/virtio_net.c:59`](https://github.com/grisuno/miniOS/blob/a9f8c5e4f9e061b989960360482bae046dad286a/drivers/virtio_net.c#L59)) `#define VNET_CFG_MAC`
- `VNET_CFG_STATUS` (macro, [`drivers/virtio_net.c:60`](https://github.com/grisuno/miniOS/blob/a9f8c5e4f9e061b989960360482bae046dad286a/drivers/virtio_net.c#L60)) `#define VNET_CFG_STATUS`
- `VNET_ST_LINK_UP` (macro, [`drivers/virtio_net.c:61`](https://github.com/grisuno/miniOS/blob/a9f8c5e4f9e061b989960360482bae046dad286a/drivers/virtio_net.c#L61)) `#define VNET_ST_LINK_UP`
- `vnet_outb` (function, [`drivers/virtio_net.c:81`](https://github.com/grisuno/miniOS/blob/a9f8c5e4f9e061b989960360482bae046dad286a/drivers/virtio_net.c#L81)) `static void vnet_outb(unsigned short port, unsigned char v)`
- `vnet_outw` (function, [`drivers/virtio_net.c:85`](https://github.com/grisuno/miniOS/blob/a9f8c5e4f9e061b989960360482bae046dad286a/drivers/virtio_net.c#L85)) `static void vnet_outw(unsigned short port, unsigned short v)`
- `vnet_outl` (function, [`drivers/virtio_net.c:89`](https://github.com/grisuno/miniOS/blob/a9f8c5e4f9e061b989960360482bae046dad286a/drivers/virtio_net.c#L89)) `static void vnet_outl(unsigned short port, unsigned v)`

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 21
- Cross-boundary resolved imports (EXTRACTED): 14

## Connections

- [EXTRACTED] depends_on community 6 <-> 0 (strength 0.9): Extracted import edge crosses communities: drivers/virtio_net.c imports headers/drivers/pci.h.
- [EXTRACTED] depends_on community 6 <-> 2 (strength 0.9): Extracted import edge crosses communities: headers/tls_port.h imports kernel/string.c.
- [EXTRACTED] depends_on community 6 <-> 4 (strength 0.9): Extracted import edge crosses communities: headers/tls_port.h imports kernel/time.c.
- [INFERRED] shares_context community 1 <-> 6 (strength 0.5): Inferred shared context (layer utility) with no import path between community 1 (progs/doomgeneric: d_englsh) and community 6 (net).

## Risks

- [dataflow DEAD_STORE] [`drivers/virtio_net.c:146`](https://github.com/grisuno/miniOS/blob/a9f8c5e4f9e061b989960360482bae046dad286a/drivers/virtio_net.c#L146) `vnet_desc` `d`: `d` assigned at line 146 but never read afterwards.
- [dataflow DEAD_STORE] [`net/net.c:302`](https://github.com/grisuno/miniOS/blob/a9f8c5e4f9e061b989960360482bae046dad286a/net/net.c#L302) `net_dns_resolve` `rc`: `rc` assigned at line 302 but never read afterwards.
- [dataflow DEAD_STORE] [`net/net.c:1224`](https://github.com/grisuno/miniOS/blob/a9f8c5e4f9e061b989960360482bae046dad286a/net/net.c#L1224) `net_sys_socket` `nonblock`: `nonblock` assigned at line 1224 but never read afterwards.
- [dataflow DEAD_STORE] [`net/net.c:1225`](https://github.com/grisuno/miniOS/blob/a9f8c5e4f9e061b989960360482bae046dad286a/net/net.c#L1225) `net_sys_socket` `cloexec`: `cloexec` assigned at line 1225 but never read afterwards.
- [dataflow UNINIT_USE] [`net/tls_crypto.c:1227`](https://github.com/grisuno/miniOS/blob/a9f8c5e4f9e061b989960360482bae046dad286a/net/tls_crypto.c#L1227) `ecdsa_verify` `gen`: `gen` may be read before initialization (declared line 1223).

## Open Questions

- Why do 2 file(s) lack file-level docs (e.g. [`headers/net/rtl8139.h`](https://github.com/grisuno/miniOS/blob/a9f8c5e4f9e061b989960360482bae046dad286a/headers/net/rtl8139.h))? What purpose do they serve?
- What would break if the most connected file in net changed?
- Should net be split, given cohesion 0.60?

## Sources

- [`drivers/virtio_net.c`](https://github.com/grisuno/miniOS/blob/a9f8c5e4f9e061b989960360482bae046dad286a/drivers/virtio_net.c)
- [`headers/drivers/virtio_net.h`](https://github.com/grisuno/miniOS/blob/a9f8c5e4f9e061b989960360482bae046dad286a/headers/drivers/virtio_net.h)
- [`headers/net.h`](https://github.com/grisuno/miniOS/blob/a9f8c5e4f9e061b989960360482bae046dad286a/headers/net.h)
- [`headers/net/rtl8139.h`](https://github.com/grisuno/miniOS/blob/a9f8c5e4f9e061b989960360482bae046dad286a/headers/net/rtl8139.h)
- [`headers/tls.h`](https://github.com/grisuno/miniOS/blob/a9f8c5e4f9e061b989960360482bae046dad286a/headers/tls.h)
- [`headers/tls_port.h`](https://github.com/grisuno/miniOS/blob/a9f8c5e4f9e061b989960360482bae046dad286a/headers/tls_port.h)
- [`headers/tls_roots.h`](https://github.com/grisuno/miniOS/blob/a9f8c5e4f9e061b989960360482bae046dad286a/headers/tls_roots.h)
- [`net/net.c`](https://github.com/grisuno/miniOS/blob/a9f8c5e4f9e061b989960360482bae046dad286a/net/net.c)
- [`net/rtl8139.c`](https://github.com/grisuno/miniOS/blob/a9f8c5e4f9e061b989960360482bae046dad286a/net/rtl8139.c)
- [`net/tls.c`](https://github.com/grisuno/miniOS/blob/a9f8c5e4f9e061b989960360482bae046dad286a/net/tls.c)
- [`net/tls_crypto.c`](https://github.com/grisuno/miniOS/blob/a9f8c5e4f9e061b989960360482bae046dad286a/net/tls_crypto.c)
- [`net/tls_x509.c`](https://github.com/grisuno/miniOS/blob/a9f8c5e4f9e061b989960360482bae046dad286a/net/tls_x509.c)
- [`progs/tls_u/tls_u_main.c`](https://github.com/grisuno/miniOS/blob/a9f8c5e4f9e061b989960360482bae046dad286a/progs/tls_u/tls_u_main.c)
- [`tls_test.c`](https://github.com/grisuno/miniOS/blob/a9f8c5e4f9e061b989960360482bae046dad286a/tls_test.c)
