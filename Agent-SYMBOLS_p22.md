# Symbols (page 22 of 26)
Previous: [SYMBOLS_p21.md](Agent-SYMBOLS_p21)

| Symbol | Kind | File:Line | Signature |
|--------|------|-----------|-----------|
| `looks_like_url` | function | [`progs/src/freedom.c:212`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom.c#L212) | `static int looks_like_url(char *s)` |
| `main` | function | [`progs/src/freedom.c:1129`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom.c#L1129) | `int main(int argc, char **argv)` |
| `make_search` | function | [`progs/src/freedom.c:242`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom.c#L242) | `static void make_search(char *out, char *query, int cap)` |
| `memcpy` | function | [`progs/src/freedom.c:69`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom.c#L69) | `int memcpy(char *dst, char *src, int n);` |
| `memset` | function | [`progs/src/freedom.c:70`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom.c#L70) | `int memset(char *dst, int c, int n);` |
| `net_dns_resolve` | function | [`progs/src/freedom.c:41`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom.c#L41) | `int net_dns_resolve(const char *host);` |
| `parse_head` | function | [`progs/src/freedom.c:821`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom.c#L821) | `static void parse_head(void)` |
| `print_css_dump` | function | [`progs/src/freedom.c:1113`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom.c#L1113) | `static void print_css_dump(void)` |
| `print_dom_dump` | function | [`progs/src/freedom.c:1122`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom.c#L1122) | `static void print_dom_dump(void)` |
| `printf` | function | [`progs/src/freedom.c:63`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom.c#L63) | `int printf(char *fmt, ...);` |
| `put_text` | function | [`progs/src/freedom.c:427`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom.c#L427) | `static void put_text(int c)` |
| `put_utf` | function | [`progs/src/freedom.c:377`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom.c#L377) | `static void put_utf(int c)` |
| `put_ws` | function | [`progs/src/freedom.c:366`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom.c#L366) | `static void put_ws(void)` |
| `putchar` | function | [`progs/src/freedom.c:71`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom.c#L71) | `int putchar(int c);` |
| `puts` | function | [`progs/src/freedom.c:64`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom.c#L64) | `int puts(char *s);` |
| `record_attr` | function | [`progs/src/freedom.c:509`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom.c#L509) | `static void record_attr(void)` |
| `recv_body` | function | [`progs/src/freedom.c:843`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom.c#L843) | `static int recv_body(int fd, char *buf, int len)` |
| `recvfrom` | function | [`progs/src/freedom.c:55`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom.c#L55) | `int recvfrom(int fd, char *buf, int len, int flags, void *from, int *fromlen);` |
| `resolve_redirect` | function | [`progs/src/freedom.c:313`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom.c#L313) | `static int resolve_redirect(void)` |
| `send_all` | function | [`progs/src/freedom.c:849`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom.c#L849) | `static int send_all(int fd, char *buf, int len)` |
| `sendto` | function | [`progs/src/freedom.c:54`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom.c#L54) | `int sendto(int fd, char *buf, int len, int flags, void *to, int tolen);` |
| `socket` | function | [`progs/src/freedom.c:52`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom.c#L52) | `int socket(int domain, int type, int proto);` |
| `split_url` | function | [`progs/src/freedom.c:266`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom.c#L266) | `static int split_url(char *url)` |
| `strchr` | function | [`progs/src/freedom.c:66`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom.c#L66) | `char *strchr(char *s, int c);` |
| `strcmp` | function | [`progs/src/freedom.c:67`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom.c#L67) | `int strcmp(char *a, char *b);` |
| `strlen` | function | [`progs/src/freedom.c:65`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom.c#L65) | `int strlen(char *s);` |
| `strncmp` | function | [`progs/src/freedom.c:68`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom.c#L68) | `int strncmp(char *a, char *b, int n);` |
| `tls_close` | function | [`progs/src/freedom.c:58`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom.c#L58) | `static int tls_close(int fd)` |
| `tls_handshake` | function | [`progs/src/freedom.c:42`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom.c#L42) | `int tls_handshake(int fd, char *host);` |
| `tls_recv` | function | [`progs/src/freedom.c:44`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom.c#L44) | `int tls_recv(int fd, char *buf, int len);` |
| `tls_send` | function | [`progs/src/freedom.c:43`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom.c#L43) | `int tls_send(int fd, char *buf, int len);` |
| `FreedomWlConfig` | struct | [`progs/src/freedom_wl.c:76`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom_wl.c#L76) | `` |
| `WL_BODY_CAP` | macro | [`progs/src/freedom_wl.c:54`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom_wl.c#L54) | `#define WL_BODY_CAP` |
| `WL_COLS` | macro | [`progs/src/freedom_wl.c:49`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom_wl.c#L49) | `#define WL_COLS` |
| `WL_ENT_MAX` | macro | [`progs/src/freedom_wl.c:65`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom_wl.c#L65) | `#define WL_ENT_MAX` |
| `WL_FONT_H` | macro | [`progs/src/freedom_wl.c:63`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom_wl.c#L63) | `#define WL_FONT_H` |
| `WL_FONT_W` | macro | [`progs/src/freedom_wl.c:62`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom_wl.c#L62) | `#define WL_FONT_W` |
| `WL_HDR_MAX` | macro | [`progs/src/freedom_wl.c:55`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom_wl.c#L55) | `#define WL_HDR_MAX` |
| `WL_HOPS_MAX` | macro | [`progs/src/freedom_wl.c:61`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom_wl.c#L61) | `#define WL_HOPS_MAX` |
| `WL_HOST_MAX` | macro | [`progs/src/freedom_wl.c:58`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom_wl.c#L58) | `#define WL_HOST_MAX` |
| `WL_LINES_MAX` | macro | [`progs/src/freedom_wl.c:52`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom_wl.c#L52) | `#define WL_LINES_MAX` |
| `WL_LINE_LEN` | macro | [`progs/src/freedom_wl.c:53`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom_wl.c#L53) | `#define WL_LINE_LEN` |
| `WL_NET_BUF` | macro | [`progs/src/freedom_wl.c:56`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom_wl.c#L56) | `#define WL_NET_BUF` |
| `WL_PATH_MAX` | macro | [`progs/src/freedom_wl.c:59`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom_wl.c#L59) | `#define WL_PATH_MAX` |
| `WL_REQ_MAX` | macro | [`progs/src/freedom_wl.c:57`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom_wl.c#L57) | `#define WL_REQ_MAX` |
| `WL_ROWS` | macro | [`progs/src/freedom_wl.c:50`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom_wl.c#L50) | `#define WL_ROWS` |
| `WL_TAG_MAX` | macro | [`progs/src/freedom_wl.c:64`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom_wl.c#L64) | `#define WL_TAG_MAX` |
| `WL_TEXT_ROWS` | macro | [`progs/src/freedom_wl.c:51`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom_wl.c#L51) | `#define WL_TEXT_ROWS` |
| `WL_URL_MAX` | macro | [`progs/src/freedom_wl.c:60`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom_wl.c#L60) | `#define WL_URL_MAX` |
| `freedom_wl_build_palette` | function | [`progs/src/freedom_wl.c:1039`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom_wl.c#L1039) | `static long freedom_wl_build_palette(unsigned char *pal, long cap)` |
| `freedom_wl_clip_rect` | function | [`progs/src/freedom_wl.c:196`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom_wl.c#L196) | `static long freedom_wl_clip_rect(FreedomWlConfig *c, long *x, long *y, long *w, long *h)` |
| `freedom_wl_default` | function | [`progs/src/freedom_wl.c:158`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom_wl.c#L158) | `static FreedomWlConfig freedom_wl_default(void)` |
| `freedom_wl_frame_bytes` | function | [`progs/src/freedom_wl.c:227`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom_wl.c#L227) | `static long freedom_wl_frame_bytes(FreedomWlConfig *c, long w, long h)` |
| `freedom_wl_host_probe` | function | [`progs/src/freedom_wl.c:1696`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom_wl.c#L1696) | `int freedom_wl_host_probe(FreedomWlConfig *c)` |
| `freedom_wl_keysym` | function | [`progs/src/freedom_wl.c:246`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom_wl.c#L246) | `static long freedom_wl_keysym(FreedomWlConfig *c, long sc)` |
| `freedom_wl_sanitize_utf8` | function | [`progs/src/freedom_wl.c:286`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom_wl.c#L286) | `static long freedom_wl_sanitize_utf8(char *s, long cap)` |
| `freedom_wl_selftest` | function | [`progs/src/freedom_wl.c:1613`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom_wl.c#L1613) | `static long freedom_wl_selftest(void)` |
| `freedom_wl_surface_attach` | function | [`progs/src/freedom_wl.c:129`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom_wl.c#L129) | `static long freedom_wl_surface_attach(FreedomWlConfig *c)` |
| `freedom_wl_surface_id` | function | [`progs/src/freedom_wl.c:114`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom_wl.c#L114) | `static long freedom_wl_surface_id(void)` |
| `freedom_wl_sys_kbd` | function | [`progs/src/freedom_wl.c:1090`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom_wl.c#L1090) | `static long freedom_wl_sys_kbd(void)` |
| `freedom_wl_sys_kbd_raw` | function | [`progs/src/freedom_wl.c:1104`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom_wl.c#L1104) | `static long freedom_wl_sys_kbd_raw(long on)` |
| `freedom_wl_sys_mouse` | function | [`progs/src/freedom_wl.c:1083`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom_wl.c#L1083) | `static long freedom_wl_sys_mouse(long *m)` |
| `freedom_wl_sys_palette` | function | [`progs/src/freedom_wl.c:1076`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom_wl.c#L1076) | `static long freedom_wl_sys_palette(unsigned char *pal)` |
| `freedom_wl_sys_present` | function | [`progs/src/freedom_wl.c:1062`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom_wl.c#L1062) | `static long freedom_wl_sys_present(long buf, long origin)` |
| `freedom_wl_sys_title` | function | [`progs/src/freedom_wl.c:1069`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom_wl.c#L1069) | `static long freedom_wl_sys_title(char *t)` |
| `freedom_wl_sys_vga_mode` | function | [`progs/src/freedom_wl.c:1097`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom_wl.c#L1097) | `static long freedom_wl_sys_vga_mode(long on)` |
| `freedom_wl_sys_yield` | function | [`progs/src/freedom_wl.c:1111`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom_wl.c#L1111) | `static long freedom_wl_sys_yield(void)` |
| `freedom_wl_title_ok` | function | [`progs/src/freedom_wl.c:359`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom_wl.c#L359) | `static long freedom_wl_title_ok(FreedomWlConfig *c, char *t, long n)` |
| `main` | function | [`progs/src/freedom_wl.c:1731`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom_wl.c#L1731) | `int main(int argc, char **argv)` |
| `net_dns_resolve` | function | [`progs/src/freedom_wl.c:42`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom_wl.c#L42) | `int net_dns_resolve(const char *host);` |
| `present_buf` | type_alias | [`progs/src/freedom_wl.c:76`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom_wl.c#L76) | `typedef struct FreedomWlConfig { long present_buf;` |
| `tls_close` | function | [`progs/src/freedom_wl.c:46`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom_wl.c#L46) | `void tls_close(int fd);` |
| `tls_handshake` | function | [`progs/src/freedom_wl.c:43`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom_wl.c#L43) | `int tls_handshake(int fd, char *host);` |
| `tls_recv` | function | [`progs/src/freedom_wl.c:45`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom_wl.c#L45) | `int tls_recv(int fd, char *buf, int len);` |
| `tls_send` | function | [`progs/src/freedom_wl.c:44`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom_wl.c#L44) | `int tls_send(int fd, char *buf, int len);` |
| `wl_append` | function | [`progs/src/freedom_wl.c:404`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom_wl.c#L404) | `static long wl_append(char *dst, long pos, char *src, long cap)` |
| `wl_browse` | function | [`progs/src/freedom_wl.c:1532`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom_wl.c#L1532) | `static long wl_browse(FreedomWlConfig *c)` |
| `wl_ci_contains` | function | [`progs/src/freedom_wl.c:453`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom_wl.c#L453) | `static long wl_ci_contains(char *s, char *needle)` |
| `wl_ci_lower` | function | [`progs/src/freedom_wl.c:427`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom_wl.c#L427) | `static long wl_ci_lower(long ch)` |
| `wl_ci_starts` | function | [`progs/src/freedom_wl.c:435`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom_wl.c#L435) | `static long wl_ci_starts(char *s, char *pre)` |
| `wl_copy` | function | [`progs/src/freedom_wl.c:370`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom_wl.c#L370) | `static long wl_copy(char *dst, char *src, long cap)` |
| `wl_fetch_raw` | function | [`progs/src/freedom_wl.c:1210`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom_wl.c#L1210) | `static long wl_fetch_raw(FreedomWlConfig *c, char *host, char *path, long port, long secure)` |
| `wl_filter_wrap` | function | [`progs/src/freedom_wl.c:708`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom_wl.c#L708) | `static long wl_filter_wrap(FreedomWlConfig *c, char *body, long n, char *lines, long maxlines, lo...` |
| `wl_has_scheme` | function | [`progs/src/freedom_wl.c:467`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom_wl.c#L467) | `static long wl_has_scheme(char *s)` |
| `wl_looks_like_url` | function | [`progs/src/freedom_wl.c:493`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom_wl.c#L493) | `static long wl_looks_like_url(char *s)` |
| `wl_make_search` | function | [`progs/src/freedom_wl.c:512`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom_wl.c#L512) | `static long wl_make_search(char *out, char *query, long cap)` |
| `wl_parse_headers` | function | [`progs/src/freedom_wl.c:1118`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom_wl.c#L1118) | `static long wl_parse_headers(FreedomWlConfig *c, char *hdr, long *status, long *clen, long *hascl...` |
| `wl_render` | function | [`progs/src/freedom_wl.c:1445`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom_wl.c#L1445) | `static long wl_render(FreedomWlConfig *c, long off)` |
| `wl_resolve_redirect` | function | [`progs/src/freedom_wl.c:609`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom_wl.c#L609) | `static long wl_resolve_redirect(FreedomWlConfig *c, char *loc, long secure, char *host, char *pat...` |
| `wl_scroll_clamp` | function | [`progs/src/freedom_wl.c:689`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom_wl.c#L689) | `static long wl_scroll_clamp(FreedomWlConfig *c, long off, long nlines)` |
| `wl_split_url` | function | [`progs/src/freedom_wl.c:544`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom_wl.c#L544) | `static long wl_split_url(FreedomWlConfig *c, char *url, char *host, char *path, long *port, long ...` |
| `wl_status_text` | function | [`progs/src/freedom_wl.c:951`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom_wl.c#L951) | `static long wl_status_text(FreedomWlConfig *c, char *host, long nbytes, long off, long nlines, ch...` |
| `wl_strlen` | function | [`progs/src/freedom_wl.c:388`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/freedom_wl.c#L388) | `static long wl_strlen(char *s, long cap)` |
| `errno` | variable | [`progs/src/ftest.c:10`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/ftest.c#L10) | `extern int errno;` |
| `exit` | function | [`progs/src/ftest.c:7`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/ftest.c#L7) | `extern void exit(int code);` |
| `fopen` | function | [`progs/src/ftest.c:11`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/ftest.c#L11) | `extern void *fopen(const char *path, const char *mode);` |
| `fprintf` | function | [`progs/src/ftest.c:4`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/ftest.c#L4) | `extern int fprintf(void *stream, const char *fmt, ...);` |
| `main` | function | [`progs/src/ftest.c:13`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/ftest.c#L13) | `int main(int argc, char **argv)` |
| `printf` | function | [`progs/src/ftest.c:6`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/ftest.c#L6) | `extern int printf(const char *fmt, ...);` |
| `snprintf` | function | [`progs/src/ftest.c:5`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/ftest.c#L5) | `extern int snprintf(char *buf, unsigned long size, const char *fmt, ...);` |
| `stderr` | variable | [`progs/src/ftest.c:9`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/ftest.c#L9) | `extern void *stderr;` |
| `stdout` | variable | [`progs/src/ftest.c:8`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/ftest.c#L8) | `extern void *stdout;` |
| `main` | function | [`progs/src/hello.c:4`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/hello.c#L4) | `int main(int argc, char **argv)` |
| `printf` | function | [`progs/src/hello.c:2`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/hello.c#L2) | `extern int printf(const char *fmt, ...);` |
| `atoi` | function | [`progs/src/http.c:18`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/http.c#L18) | `int atoi(char *s)` |
| `close` | function | [`progs/src/http.c:10`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/http.c#L10) | `int close(int fd);` |
| `connect` | function | [`progs/src/http.c:6`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/http.c#L6) | `int connect(int fd, void *addr, int addrlen);` |
| `kernel` | function | [`progs/src/http.c:3`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/http.c#L3) | `* Hostnames are resolved by the kernel (net_dns_resolve syscall). */ int socket(int domain, int type, int proto);` |
| `main` | function | [`progs/src/http.c:29`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/http.c#L29) | `int main(int argc, char **argv)` |
| `net_dns_resolve` | function | [`progs/src/http.c:11`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/http.c#L11) | `int net_dns_resolve(const char *host);` |
| `printf` | function | [`progs/src/http.c:13`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/http.c#L13) | `int printf(char *fmt, ...);` |
| `putchar` | function | [`progs/src/http.c:15`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/http.c#L15) | `int putchar(int c);` |
| `puts` | function | [`progs/src/http.c:12`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/http.c#L12) | `int puts(char *s);` |
| `recvfrom` | function | [`progs/src/http.c:8`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/http.c#L8) | `int recvfrom(int fd, char *buf, int len, int flags, void *from, int *fromlen);` |
| `sendto` | function | [`progs/src/http.c:7`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/http.c#L7) | `int sendto(int fd, char *buf, int len, int flags, void *to, int tolen);` |
| `shutdown` | function | [`progs/src/http.c:9`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/http.c#L9) | `int shutdown(int fd, int how);` |
| `strlen` | function | [`progs/src/http.c:14`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/http.c#L14) | `int strlen(char *s);` |
| `JS_ARR` | macro | [`progs/src/json.c:35`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/json.c#L35) | `#define JS_ARR` |
| `JS_BOOL` | macro | [`progs/src/json.c:31`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/json.c#L31) | `#define JS_BOOL` |
| `JS_EXIT_FAIL` | macro | [`progs/src/json.c:39`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/json.c#L39) | `#define JS_EXIT_FAIL` |
| `JS_EXIT_OK` | macro | [`progs/src/json.c:38`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/json.c#L38) | `#define JS_EXIT_OK` |
| `JS_MAX_NODES` | macro | [`progs/src/json.c:27`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/json.c#L27) | `#define JS_MAX_NODES` |
| `JS_NULL` | macro | [`progs/src/json.c:30`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/json.c#L30) | `#define JS_NULL` |
| `JS_NUM` | macro | [`progs/src/json.c:32`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/json.c#L32) | `#define JS_NUM` |
| `JS_OBJ` | macro | [`progs/src/json.c:34`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/json.c#L34) | `#define JS_OBJ` |
| `JS_POOL` | macro | [`progs/src/json.c:28`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/json.c#L28) | `#define JS_POOL` |
| `JS_SEEK_END` | macro | [`progs/src/json.c:37`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/json.c#L37) | `#define JS_SEEK_END` |
| `JS_STR` | macro | [`progs/src/json.c:33`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/json.c#L33) | `#define JS_STR` |
| `fclose` | function | [`progs/src/json.c:21`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/json.c#L21) | `int fclose();` |
| `fopen` | function | [`progs/src/json.c:20`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/json.c#L20) | `void *fopen();` |
| `fread` | function | [`progs/src/json.c:22`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/json.c#L22) | `int fread();` |
| `free` | function | [`progs/src/json.c:14`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/json.c#L14) | `void free();` |
| `fseek` | function | [`progs/src/json.c:23`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/json.c#L23) | `int fseek();` |
| `ftell` | function | [`progs/src/json.c:24`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/json.c#L24) | `int ftell();` |
| `js_array_at` | function | [`progs/src/json.c:357`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/json.c#L357) | `static int js_array_at(int arr, int idx)` |
| `js_find_member` | function | [`progs/src/json.c:347`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/json.c#L347) | `static int js_find_member(int obj, const char *key)` |
| `js_indent` | function | [`progs/src/json.c:281`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/json.c#L281) | `static void js_indent(int n)` |
| `js_key_match` | function | [`progs/src/json.c:143`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/json.c#L143) | `static int js_key_match(int child, const char *key)` |
| `js_new` | function | [`progs/src/json.c:76`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/json.c#L76) | `static int js_new(void)` |
| `js_parse_array` | function | [`progs/src/json.c:182`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/json.c#L182) | `static int js_parse_array(void)` |
| `js_parse_number` | function | [`progs/src/json.c:133`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/json.c#L133) | `static int js_parse_number(void)` |
| `js_parse_object` | function | [`progs/src/json.c:147`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/json.c#L147) | `static int js_parse_object(void)` |
| `js_parse_string` | function | [`progs/src/json.c:97`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/json.c#L97) | `static int js_parse_string(void)` |
| `js_parse_value` | function | [`progs/src/json.c:211`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/json.c#L211) | `static int js_parse_value(void)` |
| `js_peek` | function | [`progs/src/json.c:89`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/json.c#L89) | `static int js_peek(void)` |
| `js_print_str` | function | [`progs/src/json.c:286`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/json.c#L286) | `static void js_print_str(const char *s)` |
| `js_print_value` | function | [`progs/src/json.c:303`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/json.c#L303) | `static void js_print_value(int node, int depth)` |
| `js_query` | function | [`progs/src/json.c:369`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/json.c#L369) | `static int js_query(int root, const char *path)` |
| `js_read_all` | function | [`progs/src/json.c:58`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/json.c#L58) | `static char *js_read_all(const char *name, int *len)` |
| `js_skip_ws` | function | [`progs/src/json.c:81`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/json.c#L81) | `static void js_skip_ws(void)` |
| `js_str` | function | [`progs/src/json.c:5`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/json.c#L5) | `* members keep their key in js_str (the member value node) and their value * in the node itself, and object members...` |
| `main` | function | [`progs/src/json.c:401`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/json.c#L401) | `int main(int argc, char **argv)` |
| `printf` | function | [`progs/src/json.c:15`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/json.c#L15) | `int printf();` |
| `putchar` | function | [`progs/src/json.c:16`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/json.c#L16) | `int putchar();` |
| `puts` | function | [`progs/src/json.c:17`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/json.c#L17) | `int puts();` |
| `rewind` | function | [`progs/src/json.c:25`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/json.c#L25) | `void rewind();` |
| `strcmp` | function | [`progs/src/json.c:19`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/json.c#L19) | `int strcmp();` |
| `strlen` | function | [`progs/src/json.c:18`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/json.c#L18) | `int strlen();` |
| `_start` | function | [`progs/src/kmem.c:18`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/kmem.c#L18) | `void _start(void)` |
| `exit_now` | function | [`progs/src/kmem.c:14`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/kmem.c#L14) | `static void exit_now(long code)` |
| `syscall3` | function | [`progs/src/kmem.c:7`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/kmem.c#L7) | `static long syscall3(long n, long a1, long a2, long a3)` |
| `main` | function | [`progs/src/ldhello.c:1`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/ldhello.c#L1) | `int main(void)` |
| `LXABI_A6_MAGIC` | macro | [`progs/src/lxabi.c:54`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxabi.c#L54) | `#define LXABI_A6_MAGIC` |
| `LXABI_CHILD_BAD` | macro | [`progs/src/lxabi.c:55`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxabi.c#L55) | `#define LXABI_CHILD_BAD` |
| `LXABI_CHILD_DELAY_MS` | macro | [`progs/src/lxabi.c:40`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxabi.c#L40) | `#define LXABI_CHILD_DELAY_MS` |
| `LXABI_CLOCK_SKEW_S` | macro | [`progs/src/lxabi.c:50`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxabi.c#L50) | `#define LXABI_CLOCK_SKEW_S` |
| `LXABI_CLONE_NR` | macro | [`progs/src/lxabi.c:52`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxabi.c#L52) | `#define LXABI_CLONE_NR` |
| `LXABI_CLOSE_RANGE_NR` | macro | [`progs/src/lxabi.c:58`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxabi.c#L58) | `#define LXABI_CLOSE_RANGE_NR` |
| `LXABI_COW_WORD` | macro | [`progs/src/lxabi.c:60`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxabi.c#L60) | `#define LXABI_COW_WORD` |
| `LXABI_DETACHED` | macro | [`progs/src/lxabi.c:43`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxabi.c#L43) | `#define LXABI_DETACHED` |
| `LXABI_EPOCH_2023` | macro | [`progs/src/lxabi.c:49`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxabi.c#L49) | `#define LXABI_EPOCH_2023` |
| `LXABI_GROUP_EXIT_CODE` | macro | [`progs/src/lxabi.c:45`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxabi.c#L45) | `#define LXABI_GROUP_EXIT_CODE` |
| `LXABI_MAX_SANE_CPUS` | macro | [`progs/src/lxabi.c:47`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxabi.c#L47) | `#define LXABI_MAX_SANE_CPUS` |
| `LXABI_MKDIR_FILE` | macro | [`progs/src/lxabi.c:57`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxabi.c#L57) | `#define LXABI_MKDIR_FILE` |
| `LXABI_MKDIR_PATH` | macro | [`progs/src/lxabi.c:56`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxabi.c#L56) | `#define LXABI_MKDIR_PATH` |
| `LXABI_PAGE` | macro | [`progs/src/lxabi.c:59`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxabi.c#L59) | `#define LXABI_PAGE` |
| `LXABI_REG_PROBE_WORDS` | macro | [`progs/src/lxabi.c:51`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxabi.c#L51) | `#define LXABI_REG_PROBE_WORDS` |
| `LXABI_SIGCHLD` | macro | [`progs/src/lxabi.c:53`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxabi.c#L53) | `#define LXABI_SIGCHLD` |
| `LXABI_SLEEP_MS` | macro | [`progs/src/lxabi.c:46`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxabi.c#L46) | `#define LXABI_SLEEP_MS` |
| `LXABI_THREADS` | macro | [`progs/src/lxabi.c:41`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxabi.c#L41) | `#define LXABI_THREADS` |
| `LXABI_THREAD_ITERS` | macro | [`progs/src/lxabi.c:42`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxabi.c#L42) | `#define LXABI_THREAD_ITERS` |
| `LXABI_TIMEDWAIT_MS` | macro | [`progs/src/lxabi.c:48`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxabi.c#L48) | `#define LXABI_TIMEDWAIT_MS` |
| `LXABI_WAIT_SPINS` | macro | [`progs/src/lxabi.c:44`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxabi.c#L44) | `#define LXABI_WAIT_SPINS` |
| `_GNU_SOURCE` | macro | [`progs/src/lxabi.c:17`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxabi.c#L17) | `#define _GNU_SOURCE` |
| `abort_from_worker_body` | function | [`progs/src/lxabi.c:554`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxabi.c#L554) | `static void abort_from_worker_body(void)` |
| `busy_wait_ms` | function | [`progs/src/lxabi.c:80`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxabi.c#L80) | `static void busy_wait_ms(long ms)` |
| `check_close_range` | function | [`progs/src/lxabi.c:442`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxabi.c#L442) | `static void check_close_range(void)` |
| `check_condvar` | function | [`progs/src/lxabi.c:284`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxabi.c#L284) | `static void check_condvar(void)` |
| `check_detached_reaped` | function | [`progs/src/lxabi.c:250`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxabi.c#L250) | `static void check_detached_reaped(void)` |
| `check_eventfd` | function | [`progs/src/lxabi.c:417`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxabi.c#L417) | `static void check_eventfd(void)` |
| `check_fork_cow_kernel_write` | function | [`progs/src/lxabi.c:159`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxabi.c#L159) | `static void check_fork_cow_kernel_write(void)` |
| `check_fork_registers` | function | [`progs/src/lxabi.c:137`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxabi.c#L137) | `static void check_fork_registers(void)` |
| `check_limits` | function | [`progs/src/lxabi.c:477`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxabi.c#L477) | `static void check_limits(void)` |
| `check_mkdir` | function | [`progs/src/lxabi.c:463`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxabi.c#L463) | `static void check_mkdir(void)` |
| `check_pipe2_flags` | function | [`progs/src/lxabi.c:306`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxabi.c#L306) | `static void check_pipe2_flags(void)` |
| `check_pipe_blocking` | function | [`progs/src/lxabi.c:333`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxabi.c#L333) | `static void check_pipe_blocking(void)` |
| `check_pipe_epipe` | function | [`progs/src/lxabi.c:355`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxabi.c#L355) | `static void check_pipe_epipe(void)` |
| `check_poll` | function | [`progs/src/lxabi.c:393`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxabi.c#L393) | `static void check_poll(void)` |
| `check_sleep` | function | [`progs/src/lxabi.c:499`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxabi.c#L499) | `static void check_sleep(void)` |
| `check_threads` | function | [`progs/src/lxabi.c:214`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxabi.c#L214) | `static void check_threads(void)` |
| `check_time` | function | [`progs/src/lxabi.c:454`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxabi.c#L454) | `static void check_time(void)` |
| `check_writev_pipe` | function | [`progs/src/lxabi.c:381`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxabi.c#L381) | `static void check_writev_pipe(void)` |
| `child_status` | function | [`progs/src/lxabi.c:534`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxabi.c#L534) | `static int child_status(void (*body)(void))` |
| `detached_worker` | function | [`progs/src/lxabi.c:244`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxabi.c#L244) | `static void *detached_worker(void *arg)` |
| `exit_group_from_worker_body` | function | [`progs/src/lxabi.c:566`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxabi.c#L566) | `static void exit_group_from_worker_body(void)` |
| `fork_probe` | function | [`progs/src/lxabi.c:94`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxabi.c#L94) | `static void fork_probe(uint64_t *out)` |
| `lxabi_exit_group_worker` | function | [`progs/src/lxabi.c:560`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxabi.c#L560) | `static void *lxabi_exit_group_worker(void *arg)` |
| `lxabi_sleeper` | function | [`progs/src/lxabi.c:526`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxabi.c#L526) | `static void *lxabi_sleeper(void *arg)` |
| `main` | function | [`progs/src/lxabi.c:617`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxabi.c#L617) | `int main(void)` |
| `mono_us` | function | [`progs/src/lxabi.c:490`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxabi.c#L490) | `static long mono_us(void)` |
| `now_ms` | function | [`progs/src/lxabi.c:74`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxabi.c#L74) | `static long now_ms(void)` |
| `process` | function | [`progs/src/lxabi.c:580`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxabi.c#L580) | `* process (never a kernel panic), and kill(pid, 0) or a harmless signal  * leaves the target aliv...` |
| `regs_match` | function | [`progs/src/lxabi.c:131`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxabi.c#L131) | `static int regs_match(const uint64_t *r)` |
| `report` | function | [`progs/src/lxabi.c:64`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxabi.c#L64) | `static void report(const char *name, int ok, const char *detail)` |
| `signaller` | function | [`progs/src/lxabi.c:274`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxabi.c#L274) | `static void *signaller(void *arg)` |
| `thread_result` | struct | [`progs/src/lxabi.c:194`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxabi.c#L194) | `` |
| `tls_seen` | type_alias | [`progs/src/lxabi.c:193`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxabi.c#L193) | `typedef struct thread_result { long tls_seen;` |
| `wild_jump_body` | function | [`progs/src/lxabi.c:572`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxabi.c#L572) | `static void wild_jump_body(void)` |
| `worker` | function | [`progs/src/lxabi.c:200`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxabi.c#L200) | `static void *worker(void *arg)` |
| `SYS_exit` | macro | [`progs/src/lxhello.c:21`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxhello.c#L21) | `#define SYS_exit` |
| `SYS_write` | macro | [`progs/src/lxhello.c:20`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxhello.c#L20) | `#define SYS_write` |
| `lmain` | function | [`progs/src/lxhello.c:46`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxhello.c#L46) | `int lmain(long argc, char **argv)` |
| `lx_strlen` | function | [`progs/src/lxhello.c:23`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxhello.c#L23) | `static unsigned long lx_strlen(const char *s)` |
| `lx_syscall3` | function | [`progs/src/lxhello.c:11`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxhello.c#L11) | `static long lx_syscall3(long n, long a1, long a2, long a3)` |
| `lx_write` | function | [`progs/src/lxhello.c:29`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxhello.c#L29) | `static void lx_write(const char *s)` |
| `lx_write_int` | function | [`progs/src/lxhello.c:33`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxhello.c#L33) | `static void lx_write_int(long v)` |
| `LXNET_BUF` | macro | [`progs/src/lxnet.c:41`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxnet.c#L41) | `#define LXNET_BUF` |
| `LXNET_IP_UNKNOWN` | macro | [`progs/src/lxnet.c:45`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxnet.c#L45) | `#define LXNET_IP_UNKNOWN` |
| `LXNET_LOOPBACK` | macro | [`progs/src/lxnet.c:44`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxnet.c#L44) | `#define LXNET_LOOPBACK` |
| `LXNET_TCP_MSG` | macro | [`progs/src/lxnet.c:43`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxnet.c#L43) | `#define LXNET_TCP_MSG` |
| `LXNET_UDP_MSG` | macro | [`progs/src/lxnet.c:42`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxnet.c#L42) | `#define LXNET_UDP_MSG` |
| `LXNET_WAIT_MS` | macro | [`progs/src/lxnet.c:40`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxnet.c#L40) | `#define LXNET_WAIT_MS` |
| `_GNU_SOURCE` | macro | [`progs/src/lxnet.c:24`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxnet.c#L24) | `#define _GNU_SOURCE` |
| `check_misc` | function | [`progs/src/lxnet.c:217`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxnet.c#L217) | `static void check_misc(void)` |
| `check_refused` | function | [`progs/src/lxnet.c:150`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxnet.c#L150) | `static void check_refused(const struct sockaddr_in *peer)` |
| `check_tcp` | function | [`progs/src/lxnet.c:174`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxnet.c#L174) | `static void check_tcp(const struct sockaddr_in *peer)` |
| `check_udp` | function | [`progs/src/lxnet.c:73`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxnet.c#L73) | `static void check_udp(const struct sockaddr_in *peer)` |
| `dial` | function | [`progs/src/lxnet.c:236`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxnet.c#L236) | `static int dial(const char *host, const char *port)` |
| `main` | function | [`progs/src/lxnet.c:280`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxnet.c#L280) | `int main(int argc, char **argv)` |
| `read_all` | function | [`progs/src/lxnet.c:62`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxnet.c#L62) | `static int read_all(int fd, char *buf, size_t len)` |
| `report` | function | [`progs/src/lxnet.c:49`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxnet.c#L49) | `static void report(const char *name, int ok, const char *detail)` |
| `wait_for` | function | [`progs/src/lxnet.c:55`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxnet.c#L55) | `static int wait_for(int fd, short events)` |
| `LXSECC_BAD_CODE` | macro | [`progs/src/lxsecc.c:31`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxsecc.c#L31) | `#define LXSECC_BAD_CODE` |
| `LXSECC_ERRNO_A` | macro | [`progs/src/lxsecc.c:35`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxsecc.c#L35) | `#define LXSECC_ERRNO_A` |
| `LXSECC_ERRNO_B` | macro | [`progs/src/lxsecc.c:36`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxsecc.c#L36) | `#define LXSECC_ERRNO_B` |
| `LXSECC_EXEC_CODE` | macro | [`progs/src/lxsecc.c:29`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxsecc.c#L29) | `#define LXSECC_EXEC_CODE` |
| `LXSECC_EXEC_FLAG` | macro | [`progs/src/lxsecc.c:28`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxsecc.c#L28) | `#define LXSECC_EXEC_FLAG` |
| `LXSECC_EXE_MAX` | macro | [`progs/src/lxsecc.c:32`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxsecc.c#L32) | `#define LXSECC_EXE_MAX` |
| `LXSECC_NAME` | macro | [`progs/src/lxsecc.c:33`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxsecc.c#L33) | `#define LXSECC_NAME` |
| `LXSECC_NAME_MAX` | macro | [`progs/src/lxsecc.c:34`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxsecc.c#L34) | `#define LXSECC_NAME_MAX` |
| `LXSECC_OK_CODE` | macro | [`progs/src/lxsecc.c:30`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxsecc.c#L30) | `#define LXSECC_OK_CODE` |
| `LXSECC_PAGE` | macro | [`progs/src/lxsecc.c:37`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxsecc.c#L37) | `#define LXSECC_PAGE` |
| `LXSECC_STATUS_BYTE` | macro | [`progs/src/lxsecc.c:40`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxsecc.c#L40) | `#define LXSECC_STATUS_BYTE` |
| `LXSECC_STATUS_MASK` | macro | [`progs/src/lxsecc.c:38`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxsecc.c#L38) | `#define LXSECC_STATUS_MASK` |
| `LXSECC_STATUS_SHIFT` | macro | [`progs/src/lxsecc.c:39`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxsecc.c#L39) | `#define LXSECC_STATUS_SHIFT` |
| `_GNU_SOURCE` | macro | [`progs/src/lxsecc.c:13`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxsecc.c#L13) | `#define _GNU_SOURCE` |
| `check_prctl_flags` | function | [`progs/src/lxsecc.c:177`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxsecc.c#L177) | `static void check_prctl_flags(void)` |
| `check_proc_self_exe` | function | [`progs/src/lxsecc.c:197`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxsecc.c#L197) | `static void check_proc_self_exe(const char *argv0)` |
| `child_bad_program` | function | [`progs/src/lxsecc.c:165`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxsecc.c#L165) | `static void child_bad_program(void)` |
| `child_errno_action` | function | [`progs/src/lxsecc.c:100`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxsecc.c#L100) | `static void child_errno_action(void)` |
| `child_inherit` | function | [`progs/src/lxsecc.c:133`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxsecc.c#L133) | `static void child_inherit(void)` |
| `child_kill_action` | function | [`progs/src/lxsecc.c:107`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxsecc.c#L107) | `static void child_kill_action(void)` |
| `child_no_nnp` | function | [`progs/src/lxsecc.c:157`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxsecc.c#L157) | `static void child_no_nnp(void)` |
| `child_stacked` | function | [`progs/src/lxsecc.c:142`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxsecc.c#L142) | `static void child_stacked(void)` |
| `child_strict` | function | [`progs/src/lxsecc.c:150`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxsecc.c#L150) | `static void child_strict(void)` |
| `child_wx` | function | [`progs/src/lxsecc.c:116`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxsecc.c#L116) | `static void child_wx(void)` |
| `exit_code_of` | function | [`progs/src/lxsecc.c:53`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxsecc.c#L53) | `static int exit_code_of(int st)` |
| `grandchild_inherits` | function | [`progs/src/lxsecc.c:127`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxsecc.c#L127) | `static void grandchild_inherits(void)` |
| `install_filter` | function | [`progs/src/lxsecc.c:72`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxsecc.c#L72) | `static int install_filter(unsigned getpid_action)` |
| `main` | function | [`progs/src/lxsecc.c:215`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxsecc.c#L215) | `int main(int argc, char **argv)` |
| `report` | function | [`progs/src/lxsecc.c:44`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxsecc.c#L44) | `static void report(const char *name, int ok, const char *detail)` |
| `run_child` | function | [`progs/src/lxsecc.c:58`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxsecc.c#L58) | `static int run_child(void (*body)(void))` |
| `LXTLS_CA_BUNDLE` | macro | [`progs/src/lxtls.c:34`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxtls.c#L34) | `#define LXTLS_CA_BUNDLE` |
| `LXTLS_CONNECT_S` | macro | [`progs/src/lxtls.c:32`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxtls.c#L32) | `#define LXTLS_CONNECT_S` |
| `LXTLS_MAX_REDIRECTS` | macro | [`progs/src/lxtls.c:33`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxtls.c#L33) | `#define LXTLS_MAX_REDIRECTS` |
| `LXTLS_RAND_BYTES` | macro | [`progs/src/lxtls.c:35`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxtls.c#L35) | `#define LXTLS_RAND_BYTES` |
| `LXTLS_TIMEOUT_S` | macro | [`progs/src/lxtls.c:31`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxtls.c#L31) | `#define LXTLS_TIMEOUT_S` |
| `lxtls_debug` | function | [`progs/src/lxtls.c:46`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxtls.c#L46) | `static int lxtls_debug(CURL *h, curl_infotype type, char *data, size_t size, void *user)` |
| `lxtls_rand` | function | [`progs/src/lxtls.c:73`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxtls.c#L73) | `static int lxtls_rand(void)` |
| `lxtls_sink` | function | [`progs/src/lxtls.c:39`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxtls.c#L39) | `static size_t lxtls_sink(char *data, size_t size, size_t nmemb, void *user)` |
| `lxtls_step` | function | [`progs/src/lxtls.c:65`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxtls.c#L65) | `static int lxtls_step(const char *name, int ok)` |
| `main` | function | [`progs/src/lxtls.c:87`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxtls.c#L87) | `int main(int argc, char **argv)` |
| `LZ4_BOUND_DEN` | macro | [`progs/src/lz4.c:31`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lz4.c#L31) | `#define LZ4_BOUND_DEN` |
| `LZ4_BOUND_SLACK` | macro | [`progs/src/lz4.c:32`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lz4.c#L32) | `#define LZ4_BOUND_SLACK` |
| `LZ4_EXIT_FAIL` | macro | [`progs/src/lz4.c:37`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lz4.c#L37) | `#define LZ4_EXIT_FAIL` |
| `LZ4_HDR_SIZE` | macro | [`progs/src/lz4.c:30`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lz4.c#L30) | `#define LZ4_HDR_SIZE` |
| `LZ4_MAX_BLOCK` | macro | [`progs/src/lz4.c:33`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lz4.c#L33) | `#define LZ4_MAX_BLOCK` |
| `LZ4_SEEK_END` | macro | [`progs/src/lz4.c:35`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lz4.c#L35) | `#define LZ4_SEEK_END` |
| `fclose` | function | [`progs/src/lz4.c:20`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lz4.c#L20) | `int fclose();` |
| `fopen` | function | [`progs/src/lz4.c:19`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lz4.c#L19) | `void *fopen();` |
| `fread` | function | [`progs/src/lz4.c:21`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lz4.c#L21) | `int fread();` |
| `free` | function | [`progs/src/lz4.c:15`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lz4.c#L15) | `void free();` |
| `fseek` | function | [`progs/src/lz4.c:23`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lz4.c#L23) | `int fseek();` |
| `ftell` | function | [`progs/src/lz4.c:24`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lz4.c#L24) | `int ftell();` |
| `fwrite` | function | [`progs/src/lz4.c:22`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lz4.c#L22) | `int fwrite();` |
| `kernel` | function | [`progs/src/lz4.c:6`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lz4.c#L6) | `* * The codec lives in the kernel (lz4_kernel.c, the same one MiniFS uses), so * these tools are thin front-ends...` |
| `lz4_compress` | function | [`progs/src/lz4.c:27`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lz4.c#L27) | `int lz4_compress(char *src, int srclen, char *dst, int dstcap);` |
| `lz4_compress_file` | function | [`progs/src/lz4.c:80`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lz4.c#L80) | `static int lz4_compress_file(const char *src, const char *dst)` |
| `lz4_decompress` | function | [`progs/src/lz4.c:28`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lz4.c#L28) | `int lz4_decompress(char *src, int srclen, char *dst, int dstcap);` |
| `lz4_decompress_file` | function | [`progs/src/lz4.c:117`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lz4.c#L117) | `static int lz4_decompress_file(const char *src, const char *dst)` |
| `lz4_has` | function | [`progs/src/lz4.c:39`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lz4.c#L39) | `static int lz4_has(const char *s, const char *needle)` |
| `lz4_read_all` | function | [`progs/src/lz4.c:53`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lz4.c#L53) | `static char *lz4_read_all(const char *name, int *len)` |
| `lz4_write_all` | function | [`progs/src/lz4.c:70`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lz4.c#L70) | `static int lz4_write_all(const char *name, char *data, int len)` |
| `main` | function | [`progs/src/lz4.c:164`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lz4.c#L164) | `int main(int argc, char **argv)` |
| `printf` | function | [`progs/src/lz4.c:16`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lz4.c#L16) | `int printf();` |
| `rewind` | function | [`progs/src/lz4.c:25`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lz4.c#L25) | `void rewind();` |
| `strcmp` | function | [`progs/src/lz4.c:17`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lz4.c#L17) | `int strcmp();` |
| `strlen` | function | [`progs/src/lz4.c:18`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lz4.c#L18) | `int strlen();` |
| `LZSS_EI` | macro | [`progs/src/lzss.c:26`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lzss.c#L26) | `#define LZSS_EI` |
| `LZSS_EJ` | macro | [`progs/src/lzss.c:27`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lzss.c#L27) | `#define LZSS_EJ` |
| `LZSS_ENC_SLACK` | macro | [`progs/src/lzss.c:39`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lzss.c#L39) | `#define LZSS_ENC_SLACK` |
| `LZSS_ERR_NONE` | macro | [`progs/src/lzss.c:45`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lzss.c#L45) | `#define LZSS_ERR_NONE` |
| `LZSS_ERR_OVERFLOW` | macro | [`progs/src/lzss.c:46`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lzss.c#L46) | `#define LZSS_ERR_OVERFLOW` |
| `LZSS_EXIT_FAIL` | macro | [`progs/src/lzss.c:48`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lzss.c#L48) | `#define LZSS_EXIT_FAIL` |
| `LZSS_EXPAND_DEN` | macro | [`progs/src/lzss.c:41`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lzss.c#L41) | `#define LZSS_EXPAND_DEN` |
| `LZSS_EXPAND_NUM` | macro | [`progs/src/lzss.c:40`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lzss.c#L40) | `#define LZSS_EXPAND_NUM` |
| `LZSS_F` | macro | [`progs/src/lzss.c:30`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lzss.c#L30) | `#define LZSS_F` |
| `LZSS_HDR_SIZE` | macro | [`progs/src/lzss.c:37`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lzss.c#L37) | `#define LZSS_HDR_SIZE` |
| `LZSS_MAGIC0` | macro | [`progs/src/lzss.c:33`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lzss.c#L33) | `#define LZSS_MAGIC0` |
| `LZSS_MAGIC1` | macro | [`progs/src/lzss.c:34`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lzss.c#L34) | `#define LZSS_MAGIC1` |
| `LZSS_MAGIC2` | macro | [`progs/src/lzss.c:35`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lzss.c#L35) | `#define LZSS_MAGIC2` |
| `LZSS_MAGIC3` | macro | [`progs/src/lzss.c:36`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lzss.c#L36) | `#define LZSS_MAGIC3` |
| `LZSS_N` | macro | [`progs/src/lzss.c:29`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lzss.c#L29) | `#define LZSS_N` |
| `LZSS_P` | macro | [`progs/src/lzss.c:28`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lzss.c#L28) | `#define LZSS_P` |
| `LZSS_SEEK_END` | macro | [`progs/src/lzss.c:43`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lzss.c#L43) | `#define LZSS_SEEK_END` |
| `LZSS_WIN` | macro | [`progs/src/lzss.c:31`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lzss.c#L31) | `#define LZSS_WIN` |
| `fclose` | function | [`progs/src/lzss.c:19`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lzss.c#L19) | `int fclose();` |
| `fopen` | function | [`progs/src/lzss.c:18`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lzss.c#L18) | `void *fopen();` |
| `fread` | function | [`progs/src/lzss.c:20`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lzss.c#L20) | `int fread();` |
| `free` | function | [`progs/src/lzss.c:14`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lzss.c#L14) | `void free();` |
| `fseek` | function | [`progs/src/lzss.c:22`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lzss.c#L22) | `int fseek();` |
| `ftell` | function | [`progs/src/lzss.c:23`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lzss.c#L23) | `int ftell();` |
| `fwrite` | function | [`progs/src/lzss.c:21`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lzss.c#L21) | `int fwrite();` |
| `lz_compress` | function | [`progs/src/lzss.c:278`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lzss.c#L278) | `static int lz_compress(const char *src, const char *dst)` |
| `lz_decode` | function | [`progs/src/lzss.c:189`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lzss.c#L189) | `static int lz_decode(void)` |
| `lz_decompress` | function | [`progs/src/lzss.c:325`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lzss.c#L325) | `static int lz_decompress(const char *src, const char *dst)` |
| `lz_encode` | function | [`progs/src/lzss.c:118`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lzss.c#L118) | `static int lz_encode(void)` |
| `lz_flush_bits` | function | [`progs/src/lzss.c:93`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lzss.c#L93) | `static void lz_flush_bits(void)` |
| `lz_getbit` | function | [`progs/src/lzss.c:173`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lzss.c#L173) | `static int lz_getbit(int n)` |
| `lz_has` | function | [`progs/src/lzss.c:237`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lzss.c#L237) | `static int lz_has(const char *s, const char *needle)` |
| `lz_hdr_get` | function | [`progs/src/lzss.c:229`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lzss.c#L229) | `static int lz_hdr_get(char *h)` |
| `lz_hdr_put` | function | [`progs/src/lzss.c:218`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lzss.c#L218) | `static void lz_hdr_put(char *h, int size)` |
| `lz_in_getc` | function | [`progs/src/lzss.c:64`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lzss.c#L64) | `static int lz_in_getc(void)` |
| `lz_out_literal` | function | [`progs/src/lzss.c:97`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lzss.c#L97) | `static void lz_out_literal(int c)` |
| `lz_out_pair` | function | [`progs/src/lzss.c:105`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lzss.c#L105) | `static void lz_out_pair(int x, int y)` |
| `lz_out_put` | function | [`progs/src/lzss.c:69`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lzss.c#L69) | `static void lz_out_put(int c)` |
| `lz_putbit0` | function | [`progs/src/lzss.c:84`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lzss.c#L84) | `static void lz_putbit0(void)` |
| `lz_putbit1` | function | [`progs/src/lzss.c:74`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lzss.c#L74) | `static void lz_putbit1(void)` |
| `lz_read_all` | function | [`progs/src/lzss.c:251`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lzss.c#L251) | `static char *lz_read_all(const char *name, int *len)` |
| `lz_write_all` | function | [`progs/src/lzss.c:268`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lzss.c#L268) | `static int lz_write_all(const char *name, char *data, int len)` |
| `main` | function | [`progs/src/lzss.c:397`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lzss.c#L397) | `int main(int argc, char **argv)` |
| `malloc` | function | [`progs/src/lzss.c:13`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lzss.c#L13) | `void *malloc();` |
| `printf` | function | [`progs/src/lzss.c:15`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lzss.c#L15) | `int printf();` |
| `rewind` | function | [`progs/src/lzss.c:24`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lzss.c#L24) | `void rewind();` |
| `strcmp` | function | [`progs/src/lzss.c:16`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lzss.c#L16) | `int strcmp();` |
| `strlen` | function | [`progs/src/lzss.c:17`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lzss.c#L17) | `int strlen();` |
| `ENOMEM` | function | [`progs/src/mmreuse.c:3`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mmreuse.c#L3) | `* downward mmap cursor drains until a map fails with ENOMEM (-12);` |
| `_start` | function | [`progs/src/mmreuse.c:35`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mmreuse.c#L35) | `void _start(void)` |
| `exit_now` | function | [`progs/src/mmreuse.c:31`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mmreuse.c#L31) | `static void exit_now(long code)` |
| `mmap_anon` | function | [`progs/src/mmreuse.c:7`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mmreuse.c#L7) | `static long mmap_anon(long len)` |
| `munmap` | function | [`progs/src/mmreuse.c:21`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mmreuse.c#L21) | `static long munmap(long addr, long len)` |
| `_start` | function | [`progs/src/mprot.c:48`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mprot.c#L48) | `void _start(void)` |
| `exit_now` | function | [`progs/src/mprot.c:44`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mprot.c#L44) | `static void exit_now(long code)` |
| `mmap_anon` | function | [`progs/src/mprot.c:11`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mprot.c#L11) | `static long mmap_anon(long len)` |
| `mprotect_sys` | function | [`progs/src/mprot.c:25`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mprot.c#L25) | `static long mprotect_sys(long addr, long len, long prot)` |
| `write_str` | function | [`progs/src/mprot.c:36`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mprot.c#L36) | `static long write_str(const char *s, long n)` |
| `MMUTEX_CONTENDED` | macro | [`progs/src/mthreads.h:33`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mthreads.h#L33) | `#define MMUTEX_CONTENDED` |
| `MMUTEX_FREE` | macro | [`progs/src/mthreads.h:31`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mthreads.h#L31) | `#define MMUTEX_FREE` |
| `MMUTEX_HELD` | macro | [`progs/src/mthreads.h:32`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mthreads.h#L32) | `#define MMUTEX_HELD` |
| `MMUTEX_SPINS` | macro | [`progs/src/mthreads.h:34`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mthreads.h#L34) | `#define MMUTEX_SPINS` |
| `MTHREADS_H` | macro | [`progs/src/mthreads.h:24`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mthreads.h#L24) | `#define MTHREADS_H` |
| `MTHREAD_MAX` | macro | [`progs/src/mthreads.h:29`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mthreads.h#L29) | `#define MTHREAD_MAX` |
| `MTHREAD_STACK_SZ` | macro | [`progs/src/mthreads.h:28`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mthreads.h#L28) | `#define MTHREAD_STACK_SZ` |
| `m_syscall6` | function | [`progs/src/mthreads.h:50`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mthreads.h#L50) | `static inline long m_syscall6(long n, long a, long b, long c)` |
| `mfutex_wait` | function | [`progs/src/mthreads.h:63`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mthreads.h#L63) | `static inline long mfutex_wait(volatile int *addr, int val)` |
| `mfutex_wake` | function | [`progs/src/mthreads.h:67`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mthreads.h#L67) | `static inline long mfutex_wake(volatile int *addr, int n)` |
| `mmutex_init` | function | [`progs/src/mthreads.h:71`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mthreads.h#L71) | `static inline void mmutex_init(mmutex_t *m)` |
| `mmutex_lock` | function | [`progs/src/mthreads.h:75`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mthreads.h#L75) | `static inline void mmutex_lock(mmutex_t *m)` |
| `mmutex_t` | struct | [`progs/src/mthreads.h:38`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mthreads.h#L38) | `` |
| `mmutex_unlock` | function | [`progs/src/mthreads.h:90`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mthreads.h#L90) | `static inline void mmutex_unlock(mmutex_t *m)` |
| `mthread_create` | function | [`progs/src/mthreads.h:117`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mthreads.h#L117) | `static int mthread_create(mthread_t *t, void *(*fn)(void *), void *arg)` |
| `mthread_entry` | function | [`progs/src/mthreads.h:98`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mthreads.h#L98) | `static void mthread_entry(void *p)` |
| `mthread_join` | function | [`progs/src/mthreads.h:144`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mthreads.h#L144) | `static int mthread_join(mthread_t t, void **retval)` |
| `mthread_slot_t` | struct | [`progs/src/mthreads.h:42`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mthreads.h#L42) | `` |
| `mthread_t` | type_alias | [`progs/src/mthreads.h:35`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mthreads.h#L35) | `typedef int mthread_t;` |
| `myield` | function | [`progs/src/mthreads.h:59`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mthreads.h#L59) | `static inline void myield(void)` |
| `MTOP_DISK_BUF` | macro | [`progs/src/mtop.c:47`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mtop.c#L47) | `#define MTOP_DISK_BUF` |
| `MTOP_DISK_MAX` | macro | [`progs/src/mtop.c:48`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mtop.c#L48) | `#define MTOP_DISK_MAX` |
| `MTOP_HIST` | macro | [`progs/src/mtop.c:46`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mtop.c#L46) | `#define MTOP_HIST` |
| `MTOP_MINFO` | macro | [`progs/src/mtop.c:49`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mtop.c#L49) | `#define MTOP_MINFO` |
| `close` | function | [`progs/src/mtop.c:43`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mtop.c#L43) | `int close();` |
| `emit` | function | [`progs/src/mtop.c:90`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mtop.c#L90) | `static void emit(char *s)` |
| `fclose` | function | [`progs/src/mtop.c:39`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mtop.c#L39) | `int fclose();` |
| `fopen` | function | [`progs/src/mtop.c:38`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mtop.c#L38) | `void *fopen();` |
| `fread` | function | [`progs/src/mtop.c:40`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mtop.c#L40) | `int fread();` |
| `main` | function | [`progs/src/mtop.c:531`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mtop.c#L531) | `int main(int argc, char **argv)` |
| `mtop_atoi` | function | [`progs/src/mtop.c:117`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mtop.c#L117) | `static int mtop_atoi(char *s)` |
| `mtop_bar` | function | [`progs/src/mtop.c:179`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mtop.c#L179) | `static void mtop_bar(long v, long max, int w)` |
| `mtop_clear` | function | [`progs/src/mtop.c:113`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mtop.c#L113) | `static void mtop_clear(void)` |
| `mtop_clear_ansi` | function | [`progs/src/mtop.c:103`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mtop.c#L103) | `static void mtop_clear_ansi(void)` |
| `mtop_cpu` | function | [`progs/src/mtop.c:253`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mtop.c#L253) | `static long mtop_cpu(long *count, long *busy)` |
| `mtop_disk_open` | function | [`progs/src/mtop.c:289`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mtop.c#L289) | `static void mtop_disk_open(void)` |
| `mtop_disk_read` | function | [`progs/src/mtop.c:313`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mtop.c#L313) | `static long mtop_disk_read(long *bytes)` |
| `mtop_frame` | function | [`progs/src/mtop.c:355`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mtop.c#L355) | `static void mtop_frame(int n)` |
| `mtop_hist_max` | function | [`progs/src/mtop.c:194`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mtop.c#L194) | `static long mtop_hist_max(long *h, int n)` |
| `mtop_hist_push` | function | [`progs/src/mtop.c:204`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mtop.c#L204) | `static void mtop_hist_push(long *h, long v)` |
| `mtop_key` | function | [`progs/src/mtop.c:80`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mtop.c#L80) | `static long mtop_key(void)` |
| `mtop_mem` | function | [`progs/src/mtop.c:242`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mtop.c#L242) | `static long mtop_mem(long *used, long *freeb, long *total)` |
| `mtop_minfo` | function | [`progs/src/mtop.c:84`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mtop.c#L84) | `static long mtop_minfo(long sel, long *o1, long *o2)` |
| `mtop_net_probe` | function | [`progs/src/mtop.c:337`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mtop.c#L337) | `static long mtop_net_probe(long *dns_ms, long *sock_ok)` |
| `mtop_put2` | function | [`progs/src/mtop.c:158`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mtop.c#L158) | `static void mtop_put2(int v)` |
| `mtop_put_kb` | function | [`progs/src/mtop.c:163`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mtop.c#L163) | `static void mtop_put_kb(long kb)` |
| `mtop_putu` | function | [`progs/src/mtop.c:136`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mtop.c#L136) | `static void mtop_putu(long v)` |
| `mtop_quit_key` | function | [`progs/src/mtop.c:94`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mtop.c#L94) | `static int mtop_quit_key(long k)` |
| `mtop_rtc` | function | [`progs/src/mtop.c:76`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mtop.c#L76) | `static long mtop_rtc(int *h, int *m, int *s)` |
| `mtop_spark` | function | [`progs/src/mtop.c:214`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mtop.c#L214) | `static void mtop_spark(long *h, int n)` |
| `mtop_time` | function | [`progs/src/mtop.c:72`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mtop.c#L72) | `static long mtop_time(void)` |
| `net_dns_resolve` | function | [`progs/src/mtop.c:44`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mtop.c#L44) | `int net_dns_resolve();` |
| `putchar` | function | [`progs/src/mtop.c:35`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mtop.c#L35) | `int putchar();` |
| `rewind` | function | [`progs/src/mtop.c:41`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mtop.c#L41) | `void rewind();` |
| `sc3` | function | [`progs/src/mtop.c:63`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mtop.c#L63) | `static long sc3(long n, long a1, long a2, long a3)` |
| `socket` | function | [`progs/src/mtop.c:42`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mtop.c#L42) | `int socket();` |
| `strcmp` | function | [`progs/src/mtop.c:37`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mtop.c#L37) | `int strcmp();` |
| `strlen` | function | [`progs/src/mtop.c:36`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mtop.c#L36) | `int strlen();` |
| `syscall` | function | [`progs/src/mtop.c:12`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mtop.c#L12) | `* * All system figures come from the MINFO syscall (251): heap used / * free, ramdisk used / cap, MiniFS free /...` |
| `lmain` | function | [`progs/src/mvrn.c:32`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mvrn.c#L32) | `int lmain(void)` |
| `mvrn_exit` | function | [`progs/src/mvrn.c:20`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mvrn.c#L20) | `static void mvrn_exit(long code)` |
| `mvrn_fail` | function | [`progs/src/mvrn.c:24`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mvrn.c#L24) | `static void mvrn_fail(int step)` |
| `mvrn_sc3` | function | [`progs/src/mvrn.c:9`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mvrn.c#L9) | `static long mvrn_sc3(long n, long a1, long a2, long a3)` |
| `mvrn_write` | function | [`progs/src/mvrn.c:16`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/mvrn.c#L16) | `static void mvrn_write(const char *s, unsigned long len)` |
| `_start` | function | [`progs/src/nx.c:23`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/nx.c#L23) | `void _start(void)` |
| `exit_now` | function | [`progs/src/nx.c:19`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/nx.c#L19) | `static void exit_now(long code)` |
| `write_str` | function | [`progs/src/nx.c:11`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/nx.c#L11) | `static long write_str(const char *s, long n)` |
| `BUF_MS` | macro | [`progs/src/opl3.c:32`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/opl3.c#L32) | `#define BUF_MS` |
| `F_NUM_FACTOR` | macro | [`progs/src/opl3.c:34`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/opl3.c#L34) | `#define F_NUM_FACTOR` |
| `MONO_BYTES` | macro | [`progs/src/opl3.c:30`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/opl3.c#L30) | `#define MONO_BYTES` |
| `SAMPLE_RATE` | macro | [`progs/src/opl3.c:28`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/opl3.c#L28) | `#define SAMPLE_RATE` |
| `STEREO_FRAMES` | macro | [`progs/src/opl3.c:29`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/opl3.c#L29) | `#define STEREO_FRAMES` |
| `SYS_SB16_OPEN` | macro | [`progs/src/opl3.c:22`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/opl3.c#L22) | `#define SYS_SB16_OPEN` |
| `SYS_SB16_SUBMIT` | macro | [`progs/src/opl3.c:23`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/opl3.c#L23) | `#define SYS_SB16_SUBMIT` |
| `SYS_TIME` | macro | [`progs/src/opl3.c:21`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/opl3.c#L21) | `#define SYS_TIME` |
| `SYS_WRITE` | macro | [`progs/src/opl3.c:24`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/opl3.c#L24) | `#define SYS_WRITE` |
| `busy_ms` | function | [`progs/src/opl3.c:46`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/opl3.c#L46) | `static void busy_ms(long ms)` |
| `main` | function | [`progs/src/opl3.c:107`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/opl3.c#L107) | `int main(void)` |
| `note_t` | struct | [`progs/src/opl3.c:102`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/opl3.c#L102) | `` |
| `opl3_note` | function | [`progs/src/opl3.c:69`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/opl3.c#L69) | `static void opl3_note(opl3_chip *chip, unsigned block, unsigned fnum, int on)` |
| `opl3_set_instrument` | function | [`progs/src/opl3.c:52`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/opl3.c#L52) | `static void opl3_set_instrument(opl3_chip *chip)` |
| `render` | function | [`progs/src/opl3.c:77`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/opl3.c#L77) | `static void render(opl3_chip *chip, long ms, long *fail)` |
| `sys_open` | function | [`progs/src/opl3.c:39`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/opl3.c#L39) | `static long sys_open(long on)` |
| `sys_submit` | function | [`progs/src/opl3.c:42`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/opl3.c#L42) | `static long sys_submit(const void *buf, long len)` |
| `sys_time` | function | [`progs/src/opl3.c:36`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/opl3.c#L36) | `static long sys_time(void)` |
| `_start` | function | [`progs/src/pcmap.c:75`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/pcmap.c#L75) | `void _start(void)` |
| `sc_exit` | function | [`progs/src/pcmap.c:42`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/pcmap.c#L42) | `static void sc_exit(long code)` |
| `sc_fnv` | function | [`progs/src/pcmap.c:46`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/pcmap.c#L46) | `static unsigned long sc_fnv(const char *p, long n)` |
| `sc_hex8` | function | [`progs/src/pcmap.c:56`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/pcmap.c#L56) | `static void sc_hex8(unsigned long v, char *out)` |
| `sc_mmap` | function | [`progs/src/pcmap.c:21`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/pcmap.c#L21) | `static long sc_mmap(long len, long prot, long flags, long fd, long off)` |
| `sc_munmap` | function | [`progs/src/pcmap.c:65`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/pcmap.c#L65) | `static long sc_munmap(long addr, long len)` |
| `sc_open` | function | [`progs/src/pcmap.c:12`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/pcmap.c#L12) | `static long sc_open(const char *p)` |
| `sc_write` | function | [`progs/src/pcmap.c:34`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/pcmap.c#L34) | `static long sc_write(long fd, const char *s, long n)` |
| `lmain` | function | [`progs/src/pollready.c:63`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/pollready.c#L63) | `int lmain(long argc, char **argv)` |
| `p_atoi` | function | [`progs/src/pollready.c:40`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/pollready.c#L40) | `static int p_atoi(const char *s)` |
| `p_parse_ip` | function | [`progs/src/pollready.c:46`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/pollready.c#L46) | `static int p_parse_ip(const char *s, unsigned char out[4])` |
| `p_puts` | function | [`progs/src/pollready.c:36`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/pollready.c#L36) | `static void p_puts(long fd, const char *s)` |
| `p_strlen` | function | [`progs/src/pollready.c:30`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/pollready.c#L30) | `static unsigned long p_strlen(const char *s)` |
| `p_write` | function | [`progs/src/pollready.c:26`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/pollready.c#L26) | `static long p_write(long fd, const char *s, long n)` |
| `BUF` | macro | [`progs/src/sbtone.c:26`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/sbtone.c#L26) | `#define BUF` |
| `RATE` | macro | [`progs/src/sbtone.c:25`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/sbtone.c#L25) | `#define RATE` |
| `SYS_SB16_OPEN` | macro | [`progs/src/sbtone.c:21`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/sbtone.c#L21) | `#define SYS_SB16_OPEN` |
| `SYS_SB16_SUBMIT` | macro | [`progs/src/sbtone.c:22`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/sbtone.c#L22) | `#define SYS_SB16_SUBMIT` |
| `SYS_TIME` | macro | [`progs/src/sbtone.c:23`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/sbtone.c#L23) | `#define SYS_TIME` |
| `WINDOW_MS` | macro | [`progs/src/sbtone.c:27`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/sbtone.c#L27) | `#define WINDOW_MS` |
| `buffers` | function | [`progs/src/sbtone.c:14`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/sbtone.c#L14) | `*  * Exit code is the number of submitted buffers (0 on failure to open).  */  #include <stdio.h>...` |
| `main` | function | [`progs/src/sbtone.c:36`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/sbtone.c#L36) | `int main(void)` |
| `SC_ARENA` | macro | [`progs/src/scfuzz.c:16`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/scfuzz.c#L16) | `#define SC_ARENA` |
| `SC_OPS` | macro | [`progs/src/scfuzz.c:15`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/scfuzz.c#L15) | `#define SC_OPS` |
| `SC_PAGE` | macro | [`progs/src/scfuzz.c:17`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/scfuzz.c#L17) | `#define SC_PAGE` |
| `SC_PAGES` | macro | [`progs/src/scfuzz.c:18`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/scfuzz.c#L18) | `#define SC_PAGES` |
| `SC_T0_BASE` | macro | [`progs/src/scfuzz.c:19`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/scfuzz.c#L19) | `#define SC_T0_BASE` |
| `SC_T0_N` | macro | [`progs/src/scfuzz.c:20`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/scfuzz.c#L20) | `#define SC_T0_N` |
| `SC_T1_BASE` | macro | [`progs/src/scfuzz.c:21`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/scfuzz.c#L21) | `#define SC_T1_BASE` |
| `SC_T1_N` | macro | [`progs/src/scfuzz.c:22`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/scfuzz.c#L22) | `#define SC_T1_N` |
| `_start` | function | [`progs/src/scfuzz.c:160`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/scfuzz.c#L160) | `void _start(void)` |
| `guest` | function | [`progs/src/scfuzz.c:7`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/scfuzz.c#L7) | `* the guest (the BDD timeout then talks). All fuzz maps stay inside  * one private 4 MB arena (pa...` |
| `sc_exit` | function | [`progs/src/scfuzz.c:61`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/scfuzz.c#L61) | `static void sc_exit(long code)` |
| `sc_fold` | function | [`progs/src/scfuzz.c:76`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/scfuzz.c#L76) | `static unsigned long sc_fold(unsigned long h, unsigned long v)` |
| `sc_hex8` | function | [`progs/src/scfuzz.c:88`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/scfuzz.c#L88) | `static void sc_hex8(unsigned long v, char *out)` |
| `sc_mprotect` | function | [`progs/src/scfuzz.c:38`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/scfuzz.c#L38) | `static long sc_mprotect(long addr, long len, long prot)` |
| `sc_munmap` | function | [`progs/src/scfuzz.c:49`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/scfuzz.c#L49) | `static long sc_munmap(long addr, long len)` |
| `sc_rng` | function | [`progs/src/scfuzz.c:67`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/scfuzz.c#L67) | `static unsigned long sc_rng(unsigned long *s)` |
| `sc_thread1` | function | [`progs/src/scfuzz.c:154`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/scfuzz.c#L154) | `static void *sc_thread1(void *arg)` |
| `sc_worker` | function | [`progs/src/scfuzz.c:97`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/scfuzz.c#L97) | `static unsigned long sc_worker(int me, unsigned long seed)` |
| `sc_write` | function | [`progs/src/scfuzz.c:53`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/scfuzz.c#L53) | `static long sc_write(long fd, const char *s, long n)` |
| `expand` | function | [`progs/src/shell.py:30`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/shell.py#L30) | `def expand(line, env)` |

Next: [SYMBOLS_p23.md](Agent-SYMBOLS_p23)
