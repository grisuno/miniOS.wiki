# API (page 19 of 22)
Previous: [API_p18.md](Agent-API_p18)

## progs/src/freedom.c
Depends on: [`kernel/string.c`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/string.c)
- `curlfree` (function) [`progs/src/freedom.c:4`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L4) `* spirit of curlfree (http.c + htmlfilter.c): a bounded header phase, * Content-Length or EOF body reading...`
- `net_dns_resolve` (function) [`progs/src/freedom.c:41`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L41) `int net_dns_resolve(const char *host);` -- Ring-3 TLS build (phase 2 of docs/TLS_MIGRATION.md): host libc for sockets/stdio/strings (identical ABI numbers...
- `tls_handshake` (function) [`progs/src/freedom.c:42`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L42) `int tls_handshake(int fd, char *host);`
- `tls_send` (function) [`progs/src/freedom.c:43`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L43) `int tls_send(int fd, char *buf, int len);`
- `tls_recv` (function) [`progs/src/freedom.c:44`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L44) `int tls_recv(int fd, char *buf, int len);`
- `socket` (function) [`progs/src/freedom.c:52`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L52) `int socket(int domain, int type, int proto);` -- else
- `connect` (function) [`progs/src/freedom.c:53`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L53) `int connect(int fd, void *addr, int addrlen);`
- `sendto` (function) [`progs/src/freedom.c:54`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L54) `int sendto(int fd, char *buf, int len, int flags, void *to, int tolen);`
- `recvfrom` (function) [`progs/src/freedom.c:55`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L55) `int recvfrom(int fd, char *buf, int len, int flags, void *from, int *fromlen);`
- `close` (function) [`progs/src/freedom.c:56`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L56) `int close(int fd);`
- `tls_close` (function) [`progs/src/freedom.c:58`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L58) `static int tls_close(int fd)` -- Session-aware close (frees the TLS session for fd, no-op when none): every fetch path must use this, never raw...
- `printf` (function) [`progs/src/freedom.c:63`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L63) `int printf(char *fmt, ...);`
- `puts` (function) [`progs/src/freedom.c:64`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L64) `int puts(char *s);`
- `strlen` (function) [`progs/src/freedom.c:65`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L65) `int strlen(char *s);`
- `strchr` (function) [`progs/src/freedom.c:66`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L66) `char *strchr(char *s, int c);`
- `strcmp` (function) [`progs/src/freedom.c:67`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L67) `int strcmp(char *a, char *b);`
- `strncmp` (function) [`progs/src/freedom.c:68`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L68) `int strncmp(char *a, char *b, int n);`
- `memcpy` (function) [`progs/src/freedom.c:69`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L69) `int memcpy(char *dst, char *src, int n);`
- `memset` (function) [`progs/src/freedom.c:70`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L70) `int memset(char *dst, int c, int n);`
- `putchar` (function) [`progs/src/freedom.c:71`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L71) `int putchar(int c);`
- `atoi` (function) [`progs/src/freedom.c:151`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L151) `static int atoi(char *s)` -- static char f_dom[FREEDOM_DOM_BUF]; static int  f_domlen; static char f_css[FREEDOM_CSS_BUF]; static int  f_csslen...
- `append` (function) [`progs/src/freedom.c:166`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L166) `static int append(char *dst, int pos, char *src, int cap)` -- Append src to dst at pos; returns the new length or -1 when it does not fit.
- `ci_lower` (function) [`progs/src/freedom.c:176`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L176) `static int ci_lower(int c)`
- `ci_starts` (function) [`progs/src/freedom.c:182`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L182) `static int ci_starts(char *s, char *pre)` -- if (pos < 0) return -1; n = strlen(src); if (pos + n >= cap) return -1; memcpy(dst + pos, src, n); dst[pos + n] = 0...
- `ci_eq` (function) [`progs/src/freedom.c:193`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L193) `static int ci_eq(char *a, char *b)` -- } /* Case-insensitive starts-with. static int ci_starts(char *s, char *pre) { while (*pre) { if (!*s) return 0; if...
- `ci_index` (function) [`progs/src/freedom.c:203`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L203) `static int ci_index(char *s, char *needle)` -- return 1; } /* Case-insensitive equality. static int ci_eq(char *a, char *b) { while (*a && *b) { if (ci_lower(*a)...
- `looks_like_url` (function) [`progs/src/freedom.c:212`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L212) `static int looks_like_url(char *s)` -- } return *a == 0 && *b == 0; } /* Case-insensitive index of needle in haystack, or -1. static int ci_index(char *s...
- `has_scheme` (function) [`progs/src/freedom.c:226`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L226) `static int has_scheme(char *s)` -- Does s begin with "<scheme>:" per RFC 3986 (ALPHA *(ALPHA/DIGIT/+/-/.) ":")?
- `make_search` (function) [`progs/src/freedom.c:242`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L242) `static void make_search(char *out, char *query, int cap)` -- char c; c = s[0]; if (!((c >= 'A' && c <= 'Z') || (c >= 'a' && c <= 'z'))) return 0; for (i = 1; s[i]; i++) { c =...
- `split_url` (function) [`progs/src/freedom.c:266`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L266) `static int split_url(char *url)` -- Split an http:// or https:// URL into f_host, f_path, f_port and f_secure.
- `resolve_redirect` (function) [`progs/src/freedom.c:313`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L313) `static int resolve_redirect(void)` -- Recompute f_host/f_path/f_port/f_secure from the last Location value.
- `put_ws` (function) [`progs/src/freedom.c:366`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L366) `static void put_ws(void)`
- `put_utf` (function) [`progs/src/freedom.c:377`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L377) `static void put_utf(int c)` -- Print one text byte through the UTF-8 gate.
- `put_text` (function) [`progs/src/freedom.c:427`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L427) `static void put_text(int c)` -- Print one text byte: whitespace collapses, everything else goes * through the UTF-8 gate.
- `css_append` (function) [`progs/src/freedom.c:483`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L483) `static void css_append(char *s, int n)`
- `css_line` (function) [`progs/src/freedom.c:489`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L489) `static void css_line(char *s)`
- `dom_append` (function) [`progs/src/freedom.c:494`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L494) `static void dom_append(char *s, int n)`
- `dom_space` (function) [`progs/src/freedom.c:500`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L500) `static void dom_space(void)`
- `dom_nl` (function) [`progs/src/freedom.c:504`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L504) `static void dom_nl(void)`
- `record_attr` (function) [`progs/src/freedom.c:509`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L509) `static void record_attr(void)` -- int i; for (i = 0; i < n && f_domlen < FREEDOM_DOM_BUF - 1; i++) f_dom[f_domlen++] = s[i]; } static void...
- `is_void_tag` (function) [`progs/src/freedom.c:534`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L534) `static int is_void_tag(void)` -- f_hreflen = f_vallen < 127 ? f_vallen : 127; memcpy(f_href, f_val, f_hreflen); f_href[f_hreflen] = 0; } else if...
- `classify_tag` (function) [`progs/src/freedom.c:546`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L546) `static void classify_tag(void)` -- A tag was fully collected into f_tagn (+ attributes).
- `body_byte` (function) [`progs/src/freedom.c:631`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L631) `static void body_byte(int c)` -- } dom_nl(); if (!is_void_tag()) f_depth++; } if (ci_eq(f_tagn, "br") || ci_eq(f_tagn, "p") || ci_eq(f_tagn, "div")...
- `head_line` (function) [`progs/src/freedom.c:796`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L796) `static void head_line(char *line)` -- f_rel_ss = 0; return; } if (c == '&') { f_entlen = 1; f_ent[0] = 0; return; } put_text(c); } /* --- HTTP
- `parse_head` (function) [`progs/src/freedom.c:821`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L821) `static void parse_head(void)` -- Parse the collected header block f_hdr[0..f_hlen-1] (the last four * bytes are the terminating CRLF CRLF).
- `recv_body` (function) [`progs/src/freedom.c:843`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L843) `static int recv_body(int fd, char *buf, int len)` -- f_hdr[lend] = 0; if (i == 0) { char *sp; sp = strchr(f_hdr, ' '); if (sp) f_status = atoi(sp + 1); } else if (lend >...
- `send_all` (function) [`progs/src/freedom.c:849`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L849) `static int send_all(int fd, char *buf, int len)` -- head_line(f_hdr + i); } f_hdr[lend] = '\r'; i = lend + 2; } } /* Receive body bytes: TLS for f_secure, plain TCP...
- `fetch` (function) [`progs/src/freedom.c:860`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L860) `static int fetch(char *host, char *path, int port)` -- Send one HTTP request and process the response body.
- `fetch_css` (function) [`progs/src/freedom.c:1031`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L1031) `static void fetch_css(char *host, char *path)` -- Fetch a linked stylesheet and print its raw body (through the UTF-8 * gate).
- `print_css_dump` (function) [`progs/src/freedom.c:1113`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L1113) `static void print_css_dump(void)` -- } continue; } f_ws = 0; put_utf(c); got++; } } tls_close(fd); putchar('\n'); printf("freedom: %s (%d bytes)\n"...
- `print_dom_dump` (function) [`progs/src/freedom.c:1122`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L1122) `static void print_dom_dump(void)` -- putchar('\n'); printf("freedom: %s (%d bytes)\n", host, got); } /* Print the collected CSS dump. static void...
- `main` (function) [`progs/src/freedom.c:1129`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L1129) `int main(int argc, char **argv)`

## progs/src/freedom_wl.c
Depends on: [`headers/vga_fb.h`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/headers/vga_fb.h), [`kernel/string.c`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/string.c), [`progs/minios_abi.h`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/minios_abi.h), [`progs/nk_palette.h`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/nk_palette.h), [`progs/wl/wl_mini.h`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wl_mini.h)
Imported by: [`tests/test_freedom_wl.c`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tests/test_freedom_wl.c)
- `net_dns_resolve` (function) [`progs/src/freedom_wl.c:42`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L42) `int net_dns_resolve(const char *host);`
- `tls_handshake` (function) [`progs/src/freedom_wl.c:43`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L43) `int tls_handshake(int fd, char *host);`
- `tls_send` (function) [`progs/src/freedom_wl.c:44`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L44) `int tls_send(int fd, char *buf, int len);`
- `tls_recv` (function) [`progs/src/freedom_wl.c:45`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L45) `int tls_recv(int fd, char *buf, int len);`
- `tls_close` (function) [`progs/src/freedom_wl.c:46`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L46) `void tls_close(int fd);`
- `freedom_wl_surface_id` (function) [`progs/src/freedom_wl.c:114`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L114) `static long freedom_wl_surface_id(void)` -- Logical Wayland-mini surface id for this client (ADR-0024).
- `freedom_wl_surface_attach` (function) [`progs/src/freedom_wl.c:129`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L129) `static long freedom_wl_surface_attach(FreedomWlConfig *c)` -- Attach this client to the wlcomp mapping: encode an attach message for the first pool and a commit for our surface...
- `freedom_wl_default` (function) [`progs/src/freedom_wl.c:158`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L158) `static FreedomWlConfig freedom_wl_default(void)` -- if (pool != WL_ID_POOL_BASE || w != (int)c->surface_w || h != (int)c->surface_h) return -1L; n =...
- `freedom_wl_clip_rect` (function) [`progs/src/freedom_wl.c:196`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L196) `static long freedom_wl_clip_rect(FreedomWlConfig *c, long *x, long *y, long *w, long *h)` -- c.hops_max = WL_HOPS_MAX; c.font_w = WL_FONT_W; c.font_h = WL_FONT_H; c.port_http = 80L; c.port_https = 443L...
- `freedom_wl_frame_bytes` (function) [`progs/src/freedom_wl.c:227`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L227) `static long freedom_wl_frame_bytes(FreedomWlConfig *c, long w, long h)` -- } if (*x + *w > c->surface_w) { w = c->surface_w - *x; } if (*y + *h > c->surface_h) { h = c->surface_h - *y; } if...
- `freedom_wl_keysym` (function) [`progs/src/freedom_wl.c:246`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L246) `static long freedom_wl_keysym(FreedomWlConfig *c, long sc)` -- if (w <= 0L || h <= 0L) { return -1L; } if (w > c->surface_w || h > c->surface_h) { return -1L; } bytes_per_pixel =...
- `freedom_wl_sanitize_utf8` (function) [`progs/src/freedom_wl.c:286`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L286) `static long freedom_wl_sanitize_utf8(char *s, long cap)` -- } if (make == 0x39L) { return 32L; } if (make == 0x0EL) { return 8L; } if (make == 0x0FL) { return 9L; } return -1L...
- `freedom_wl_title_ok` (function) [`progs/src/freedom_wl.c:359`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L359) `static long freedom_wl_title_ok(FreedomWlConfig *c, char *t, long n)` -- i++; } if (o >= cap - 1L) { break; } } if (o >= cap) { return -1L; } s[o] = 0; return o; } /** Validate a window...
- `wl_copy` (function) [`progs/src/freedom_wl.c:370`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L370) `static long wl_copy(char *dst, char *src, long cap)` -- } /** Validate a window title against the kernel title bound. static long freedom_wl_title_ok(FreedomWlConfig *c...
- `wl_strlen` (function) [`progs/src/freedom_wl.c:388`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L388) `static long wl_strlen(char *s, long cap)` -- } i = 0L; while (src[i] != 0) { if (i + 1L >= cap) { return -1L; } dst[i] = src[i]; i++; } dst[i] = 0; return 0L; }...
- `wl_append` (function) [`progs/src/freedom_wl.c:404`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L404) `static long wl_append(char *dst, long pos, char *src, long cap)` -- if (!s || cap <= 0L) { return -1L; } i = 0L; while (i < cap && s[i] != 0) { i++; } if (i >= cap) { return -1L; }...
- `wl_ci_lower` (function) [`progs/src/freedom_wl.c:427`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L427) `static long wl_ci_lower(long ch)` -- } if (pos + n >= cap) { return -1L; } i = 0L; while (i < n) { dst[pos + i] = src[i]; i++; } dst[pos + n] = 0; return...
- `wl_ci_starts` (function) [`progs/src/freedom_wl.c:435`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L435) `static long wl_ci_starts(char *s, char *pre)` -- } dst[pos + n] = 0; return pos + n; } /** ASCII lowercase fold. static long wl_ci_lower(long ch) { if (ch >= 'A' &&...
- `wl_ci_contains` (function) [`progs/src/freedom_wl.c:453`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L453) `static long wl_ci_contains(char *s, char *needle)` -- while (*pre) { if (*s == 0) { return 0L; } if (wl_ci_lower(*s) != wl_ci_lower(*pre)) { return 0L; } s++; pre++; }...
- `wl_has_scheme` (function) [`progs/src/freedom_wl.c:467`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L467) `static long wl_has_scheme(char *s)` -- static long wl_ci_contains(char *s, char *needle) { if (!s || !needle) { return 0L; } while (*s) { if...
- `wl_looks_like_url` (function) [`progs/src/freedom_wl.c:493`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L493) `static long wl_looks_like_url(char *s)` -- ch = s[i]; if (ch == ':') { return 1L; } if (!((ch >= 'A' && ch <= 'Z') || (ch >= 'a' && ch <= 'z') || (ch >= '0' &&...
- `wl_make_search` (function) [`progs/src/freedom_wl.c:512`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L512) `static long wl_make_search(char *out, char *query, long cap)` -- dot = 0L; while (*s) { if (*s == ' ' || *s == '\t') { return 0L; } if (*s == '.') { dot = 1L; } s++; } return dot; }...
- `wl_split_url` (function) [`progs/src/freedom_wl.c:544`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L544) `static long wl_split_url(FreedomWlConfig *c, char *url, char *host, char *path, long *port, long ...` -- } else { out[pos] = *query; pos++; out[pos] = 0; } if (pos < 0L) { return -1L; } query++; } return pos; } /** Split...
- `wl_resolve_redirect` (function) [`progs/src/freedom_wl.c:609`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L609) `static long wl_resolve_redirect(FreedomWlConfig *c, char *loc, long secure, char *host, char *pat...` -- if (plen < 0L) { return 0L; } if (wl_copy(path, p + hl, c->path_max) < 0L) { return 0L; } } else { path[0] = '/'...
- `wl_scroll_clamp` (function) [`progs/src/freedom_wl.c:689`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L689) `static long wl_scroll_clamp(FreedomWlConfig *c, long off, long nlines)` -- if (last + 1L + l >= c->path_max) { return 0L; } i = 0L; while (i < l) { path[last + 1L + i] = loc[i]; i++; }...
- `wl_filter_wrap` (function) [`progs/src/freedom_wl.c:708`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L708) `static long wl_filter_wrap(FreedomWlConfig *c, char *body, long n, char *lines, long maxlines, lo...` -- if (nlines <= c->text_rows) { return 0L; } maxoff = nlines - c->text_rows; if (off < 0L) { return 0L; } if (off >...
- `wl_status_text` (function) [`progs/src/freedom_wl.c:951`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L951) `static long wl_status_text(FreedomWlConfig *c, char *host, long nbytes, long off, long nlines, ch...` -- lines[li * linelen + co] = (char)ch; co++; lines[li * linelen + co] = 0; } if (co > 0L) { return li + 1L; } if (li...
- `freedom_wl_build_palette` (function) [`progs/src/freedom_wl.c:1039`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L1039) `static long freedom_wl_build_palette(unsigned char *pal, long cap)` -- Shared hybrid palette, one table for every NK-window app (progs/nk_palette.h); this wrapper keeps the historic name...
- `freedom_wl_sys_present` (function) [`progs/src/freedom_wl.c:1062`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L1062) `static long freedom_wl_sys_present(long buf, long origin)` -- static char w_host[WL_HOST_MAX]; static char w_path[WL_PATH_MAX]; static char w_loc[WL_URL_MAX]; static char...
- `freedom_wl_sys_title` (function) [`progs/src/freedom_wl.c:1069`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L1069) `static long freedom_wl_sys_title(char *t)` -- static long w_nbytes; static long w_secure; static long w_port; static long w_status; static long w_truncated; /**...
- `freedom_wl_sys_palette` (function) [`progs/src/freedom_wl.c:1076`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L1076) `static long freedom_wl_sys_palette(unsigned char *pal)` -- static long freedom_wl_sys_present(long buf, long origin) { long ret; __asm__ volatile("syscall" : "=a"(ret)...
- `freedom_wl_sys_mouse` (function) [`progs/src/freedom_wl.c:1083`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L1083) `static long freedom_wl_sys_mouse(long *m)` -- static long freedom_wl_sys_title(char *t) { long ret; __asm__ volatile("syscall" : "=a"(ret)...
- `freedom_wl_sys_kbd` (function) [`progs/src/freedom_wl.c:1090`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L1090) `static long freedom_wl_sys_kbd(void)` -- static long freedom_wl_sys_palette(unsigned char *pal) { long ret; __asm__ volatile("syscall" : "=a"(ret)...
- `freedom_wl_sys_vga_mode` (function) [`progs/src/freedom_wl.c:1097`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L1097) `static long freedom_wl_sys_vga_mode(long on)` -- static long freedom_wl_sys_mouse(long *m) { long ret; __asm__ volatile("syscall" : "=a"(ret)...
- `freedom_wl_sys_kbd_raw` (function) [`progs/src/freedom_wl.c:1104`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L1104) `static long freedom_wl_sys_kbd_raw(long on)` -- static long freedom_wl_sys_kbd(void) { long ret; __asm__ volatile("syscall" : "=a"(ret) : "a"(MINIOS_SYS_KBD)...
- `freedom_wl_sys_yield` (function) [`progs/src/freedom_wl.c:1111`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L1111) `static long freedom_wl_sys_yield(void)` -- static long freedom_wl_sys_vga_mode(long on) { long ret; __asm__ volatile("syscall" : "=a"(ret)...
- `wl_parse_headers` (function) [`progs/src/freedom_wl.c:1118`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L1118) `static long wl_parse_headers(FreedomWlConfig *c, char *hdr, long *status, long *clen, long *hascl...` -- static long freedom_wl_sys_kbd_raw(long on) { long ret; __asm__ volatile("syscall" : "=a"(ret)...
- `wl_fetch_raw` (function) [`progs/src/freedom_wl.c:1210`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L1210) `static long wl_fetch_raw(FreedomWlConfig *c, char *host, char *path, long port, long secure)` -- if (!wl_ci_starts(hdr + k, "text")) { istext = 0L; } } } line++; while (hdr[i] == '\r' || hdr[i] == '\n') { i++; } }...
- `wl_render` (function) [`progs/src/freedom_wl.c:1445`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L1445) `static long wl_render(FreedomWlConfig *c, long off)` -- if (got < c->body_cap) { w_body[got] = (char)ch; got++; } else { w_truncated = 1L; } } } } tls_close((int)fd)...
- `wl_browse` (function) [`progs/src/freedom_wl.c:1532`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L1532) `static long wl_browse(FreedomWlConfig *c)` -- long ink; if (bits & (0x80 >> px)) { ink = c->bar_fg; } else { ink = c->bar_bg; } fb[(c->text_rows * c->font_h +...
- `freedom_wl_selftest` (function) [`progs/src/freedom_wl.c:1613`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L1613) `static long freedom_wl_selftest(void)` -- off = off + (long)m[3] * c->scroll_step; changed = 1L; } if (changed) { off = wl_scroll_clamp(c, off, w_nlines); if...
- `freedom_wl_host_probe` (function) [`progs/src/freedom_wl.c:1696`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L1696) `int freedom_wl_host_probe(FreedomWlConfig *c)` -- return 1L; } if (freedom_wl_sys_kbd() > 0x7FFFFFFFL) { printf("freedom_wl: kbd out of range\n"); return 1L; }...
- `main` (function) [`progs/src/freedom_wl.c:1731`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L1731) `int main(int argc, char **argv)` -- } buf[0] = 'h'; buf[1] = 'i'; buf[2] = 0; if (freedom_wl_sanitize_utf8(buf, 16L) != 2L) { return 1; } if...

## progs/src/ftest.c
- `fprintf` (function) [`progs/src/ftest.c:4`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/ftest.c#L4) `extern int fprintf(void *stream, const char *fmt, ...);` -- Exercises the kernel libc surface used by loaded .o programs: fprintf to stdout/stderr, snprintf into a buffer...
- `snprintf` (function) [`progs/src/ftest.c:5`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/ftest.c#L5) `extern int snprintf(char *buf, unsigned long size, const char *fmt, ...);`
- `printf` (function) [`progs/src/ftest.c:6`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/ftest.c#L6) `extern int printf(const char *fmt, ...);`
- `exit` (function) [`progs/src/ftest.c:7`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/ftest.c#L7) `extern void exit(int code);`
- `fopen` (function) [`progs/src/ftest.c:11`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/ftest.c#L11) `extern void *fopen(const char *path, const char *mode);`
- `main` (function) [`progs/src/ftest.c:13`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/ftest.c#L13) `int main(int argc, char **argv)`

## progs/src/getty.c
Depends on: [`progs/minios_abi.h`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/minios_abi.h)
- `root` (function) [`progs/src/getty.c:4`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/getty.c#L4) `* * The serial console starts as root (docs/spec/users.md);`
- `gt_syscall6` (function) [`progs/src/getty.c:28`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/getty.c#L28) `static long gt_syscall6(long n, long a1, long a2, long a3, long a4, long a5, long a6)`
- `gt_strlen` (function) [`progs/src/getty.c:48`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/getty.c#L48) `static unsigned long gt_strlen(const char *s)`
- `gt_write` (function) [`progs/src/getty.c:54`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/getty.c#L54) `static void gt_write(const char *s)`
- `gt_line_mode` (function) [`progs/src/getty.c:60`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/getty.c#L60) `static void gt_line_mode(void)` -- Canonical terminal mode: the kernel line discipline owns echo, * erase, kill and word erase (docs/spec/users.md).
- `gt_read_line` (function) [`progs/src/getty.c:74`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/getty.c#L74) `static void gt_read_line(char *buf, unsigned cap)`
- `gt_entry` (function) [`progs/src/getty.c:91`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/getty.c#L91) `void gt_entry(long argc, char **argv)`

## progs/src/hello.c
- `printf` (function) [`progs/src/hello.c:2`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/hello.c#L2) `extern int printf(const char *fmt, ...);` -- /* MiniOS test program — compiled as relocatable .o, loaded by kernel ELF loader
- `main` (function) [`progs/src/hello.c:4`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/hello.c#L4) `int main(int argc, char **argv)`

## progs/src/http.c
- `kernel` (function) [`progs/src/http.c:3`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/http.c#L3) `* Hostnames are resolved by the kernel (net_dns_resolve syscall). */ int socket(int domain, int type, int proto);`
- `connect` (function) [`progs/src/http.c:6`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/http.c#L6) `int connect(int fd, void *addr, int addrlen);`
- `sendto` (function) [`progs/src/http.c:7`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/http.c#L7) `int sendto(int fd, char *buf, int len, int flags, void *to, int tolen);`
- `recvfrom` (function) [`progs/src/http.c:8`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/http.c#L8) `int recvfrom(int fd, char *buf, int len, int flags, void *from, int *fromlen);`
- `shutdown` (function) [`progs/src/http.c:9`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/http.c#L9) `int shutdown(int fd, int how);`
- `close` (function) [`progs/src/http.c:10`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/http.c#L10) `int close(int fd);`
- `net_dns_resolve` (function) [`progs/src/http.c:11`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/http.c#L11) `int net_dns_resolve(const char *host);`
- `puts` (function) [`progs/src/http.c:12`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/http.c#L12) `int puts(char *s);`
- `printf` (function) [`progs/src/http.c:13`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/http.c#L13) `int printf(char *fmt, ...);`
- `strlen` (function) [`progs/src/http.c:14`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/http.c#L14) `int strlen(char *s);`
- `putchar` (function) [`progs/src/http.c:15`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/http.c#L15) `int putchar(int c);`
- `atoi` (function) [`progs/src/http.c:18`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/http.c#L18) `int atoi(char *s)` -- int socket(int domain, int type, int proto); int connect(int fd, void *addr, int addrlen); int sendto(int fd, char...
- `main` (function) [`progs/src/http.c:29`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/http.c#L29) `int main(int argc, char **argv)`

## progs/src/idtest.c
- `id_syscall6` (function) [`progs/src/idtest.c:11`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/idtest.c#L11) `static long id_syscall6(long n, long a1, long a2, long a3, long a4, long a5, long a6)`
- `id_strlen` (function) [`progs/src/idtest.c:41`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/idtest.c#L41) `static unsigned long id_strlen(const char *s)`
- `id_write` (function) [`progs/src/idtest.c:47`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/idtest.c#L47) `static void id_write(const char *s)`
- `id_putnum` (function) [`progs/src/idtest.c:51`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/idtest.c#L51) `static void id_putnum(unsigned long v)`
- `id_kv` (function) [`progs/src/idtest.c:65`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/idtest.c#L65) `static void id_kv(const char *k, long v)`
- `id_fail` (function) [`progs/src/idtest.c:76`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/idtest.c#L76) `static void id_fail(const char *msg, long rc)`
- `id_show` (function) [`progs/src/idtest.c:84`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/idtest.c#L84) `static void id_show(void)`
- `id_base` (function) [`progs/src/idtest.c:111`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/idtest.c#L111) `static const char *id_base(const char *p)`
- `id_prep` (function) [`progs/src/idtest.c:120`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/idtest.c#L120) `static void id_prep(const char *self)`
- `id_entry` (function) [`progs/src/idtest.c:134`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/idtest.c#L134) `void id_entry(long argc, char **argv)`

## progs/src/json.c
- `js_str` (function) [`progs/src/json.c:5`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L5) `* members keep their key in js_str (the member value node) and their value * in the node itself, and object members...`
- `free` (function) [`progs/src/json.c:14`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L14) `void free();`
- `printf` (function) [`progs/src/json.c:15`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L15) `int printf();`
- `putchar` (function) [`progs/src/json.c:16`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L16) `int putchar();`
- `puts` (function) [`progs/src/json.c:17`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L17) `int puts();`
- `strlen` (function) [`progs/src/json.c:18`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L18) `int strlen();`
- `strcmp` (function) [`progs/src/json.c:19`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L19) `int strcmp();`
- `fopen` (function) [`progs/src/json.c:20`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L20) `void *fopen();`
- `fclose` (function) [`progs/src/json.c:21`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L21) `int fclose();`
- `fread` (function) [`progs/src/json.c:22`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L22) `int fread();`
- `fseek` (function) [`progs/src/json.c:23`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L23) `int fseek();`
- `ftell` (function) [`progs/src/json.c:24`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L24) `int ftell();`
- `rewind` (function) [`progs/src/json.c:25`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L25) `void rewind();`
- `js_read_all` (function) [`progs/src/json.c:58`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L58) `static char *js_read_all(const char *name, int *len)`
- `js_new` (function) [`progs/src/json.c:76`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L76) `static int js_new(void)`
- `js_skip_ws` (function) [`progs/src/json.c:81`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L81) `static void js_skip_ws(void)`
- `js_peek` (function) [`progs/src/json.c:89`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L89) `static int js_peek(void)`
- `js_parse_string` (function) [`progs/src/json.c:97`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L97) `static int js_parse_string(void)`
- `js_parse_number` (function) [`progs/src/json.c:133`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L133) `static int js_parse_number(void)`
- `js_key_match` (function) [`progs/src/json.c:143`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L143) `static int js_key_match(int child, const char *key)`
- `js_parse_object` (function) [`progs/src/json.c:147`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L147) `static int js_parse_object(void)`
- `js_parse_array` (function) [`progs/src/json.c:182`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L182) `static int js_parse_array(void)`
- `js_parse_value` (function) [`progs/src/json.c:211`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L211) `static int js_parse_value(void)`
- `js_indent` (function) [`progs/src/json.c:281`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L281) `static void js_indent(int n)`
- `js_print_str` (function) [`progs/src/json.c:286`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L286) `static void js_print_str(const char *s)`
- `js_print_value` (function) [`progs/src/json.c:303`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L303) `static void js_print_value(int node, int depth)`
- `js_find_member` (function) [`progs/src/json.c:347`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L347) `static int js_find_member(int obj, const char *key)`
- `js_array_at` (function) [`progs/src/json.c:357`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L357) `static int js_array_at(int arr, int idx)`
- `js_query` (function) [`progs/src/json.c:369`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L369) `static int js_query(int root, const char *path)`
- `main` (function) [`progs/src/json.c:401`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L401) `int main(int argc, char **argv)`

## progs/src/kmem.c
- `syscall3` (function) [`progs/src/kmem.c:7`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/kmem.c#L7) `static long syscall3(long n, long a1, long a2, long a3)` -- Kernel-pointer rejection probe.
- `exit_now` (function) [`progs/src/kmem.c:14`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/kmem.c#L14) `static void exit_now(long code)`

## progs/src/ldhello.c
- `main` (function) [`progs/src/ldhello.c:1`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/ldhello.c#L1) `int main(void)`

## progs/src/login.c
Depends on: [`progs/minios_abi.h`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/minios_abi.h)
- `lg_syscall6` (function) [`progs/src/login.c:30`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L30) `static long lg_syscall6(long n, long a1, long a2, long a3, long a4, long a5, long a6)`
- `lg_ror` (function) [`progs/src/login.c:80`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L80) `static unsigned lg_ror(unsigned x, unsigned n)`
- `lg_sha_block` (function) [`progs/src/login.c:82`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L82) `static void lg_sha_block(struct lg_sha *c, const unsigned char *p)`
- `lg_sha_init` (function) [`progs/src/login.c:106`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L106) `static void lg_sha_init(struct lg_sha *c)`
- `lg_sha_update` (function) [`progs/src/login.c:113`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L113) `static void lg_sha_update(struct lg_sha *c, const void *data, unsigned long len)`
- `lg_sha_final` (function) [`progs/src/login.c:125`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L125) `static void lg_sha_final(struct lg_sha *c, unsigned char out[32])`
- `lg_hmac` (function) [`progs/src/login.c:143`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L143) `static void lg_hmac(const unsigned char *key, unsigned klen,
                    const unsigned c...`
- `lg_pbkdf2` (function) [`progs/src/login.c:167`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L167) `static void lg_pbkdf2(const char *pass, unsigned plen,
                      const unsigned char ...`
- `lg_strlen` (function) [`progs/src/login.c:183`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L183) `static unsigned long lg_strlen(const char *s)`
- `lg_write` (function) [`progs/src/login.c:189`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L189) `static void lg_write(const char *s)`
- `lg_streq` (function) [`progs/src/login.c:193`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L193) `static int lg_streq(const char *a, const char *b)`
- `lg_hexval` (function) [`progs/src/login.c:198`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L198) `static int lg_hexval(int c)`
- `lg_hex2` (function) [`progs/src/login.c:204`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L204) `static int lg_hex2(const char *s, unsigned char *out, unsigned cap, unsigned *len)`
- `lg_read_file` (function) [`progs/src/login.c:216`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L216) `static int lg_read_file(const char *path, char *buf, unsigned cap)`
- `lg_lflag` (function) [`progs/src/login.c:243`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L243) `static unsigned lg_lflag(const unsigned char *tio)`
- `lg_set_lflag` (function) [`progs/src/login.c:248`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L248) `static void lg_set_lflag(unsigned char *tio, unsigned v)`
- `lg_get_tio` (function) [`progs/src/login.c:255`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L255) `static int lg_get_tio(unsigned char *tio)`
- `lg_set_tio` (function) [`progs/src/login.c:259`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L259) `static void lg_set_tio(unsigned char *tio)`
- `lg_read_line` (function) [`progs/src/login.c:263`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L263) `static int lg_read_line(char *buf, unsigned cap, int secret)`
- `lg_field` (function) [`progs/src/login.c:292`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L292) `static const char *lg_field(const char *line, int idx, char *out, unsigned cap)` -- lg_syscall6(LG_SYS_nanosleep, 0, 0, 0, 0, 0, 0); } if (c == '\n') break; buf[n++] = c; } buf[n] = 0; if (restore) {...
- `lg_parse_uint` (function) [`progs/src/login.c:308`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L308) `static int lg_parse_uint(const char *s, unsigned *out)`
- `lg_find_user` (function) [`progs/src/login.c:320`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L320) `static int lg_find_user(const char *user, unsigned *uid, unsigned *gid,
                        c...`
- `lg_shadow_hash` (function) [`progs/src/login.c:340`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L340) `static int lg_shadow_hash(const char *user, char *hash, unsigned cap)`
- `lg_member` (function) [`progs/src/login.c:357`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L357) `static int lg_member(const char *list, const char *user)`
- `lg_collect_groups` (function) [`progs/src/login.c:372`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L372) `static int lg_collect_groups(const char *user, unsigned primary,
                             uns...`
- `lg_verify` (function) [`progs/src/login.c:395`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L395) `static int lg_verify(const char *user, const char *pass)`
- `lg_entry` (function) [`progs/src/login.c:437`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L437) `void lg_entry(long argc, char **argv)`

## progs/src/lxabi.c
Depends on: [`headers/sched.h`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/headers/sched.h), [`kernel/signal.c`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/signal.c), [`kernel/string.c`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/string.c), [`kernel/time.c`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/time.c)
- `report` (function) [`progs/src/lxabi.c:65`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L65) `static void report(const char *name, int ok, const char *detail)`
- `now_ms` (function) [`progs/src/lxabi.c:75`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L75) `static long now_ms(void)`
- `busy_wait_ms` (function) [`progs/src/lxabi.c:81`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L81) `static void busy_wait_ms(long ms)`
- `fork_probe` (function) [`progs/src/lxabi.c:95`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L95) `static void fork_probe(uint64_t *out)` -- Raw clone(SIGCHLD) with known values in every callee-saved register and in * the argument registers; both sides...
- `regs_match` (function) [`progs/src/lxabi.c:132`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L132) `static int regs_match(const uint64_t *r)`
- `check_fork_registers` (function) [`progs/src/lxabi.c:138`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L138) `static void check_fork_registers(void)`
- `check_fork_cow_kernel_write` (function) [`progs/src/lxabi.c:160`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L160) `static void check_fork_cow_kernel_write(void)`
- `worker` (function) [`progs/src/lxabi.c:201`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L201) `static void *worker(void *arg)`
- `check_threads` (function) [`progs/src/lxabi.c:215`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L215) `static void check_threads(void)`
- `detached_worker` (function) [`progs/src/lxabi.c:245`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L245) `static void *detached_worker(void *arg)`
- `check_detached_reaped` (function) [`progs/src/lxabi.c:251`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L251) `static void check_detached_reaped(void)`
- `signaller` (function) [`progs/src/lxabi.c:275`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L275) `static void *signaller(void *arg)`
- `check_condvar` (function) [`progs/src/lxabi.c:285`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L285) `static void check_condvar(void)`
- `check_pipe2_flags` (function) [`progs/src/lxabi.c:307`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L307) `static void check_pipe2_flags(void)`
- `check_pipe_blocking` (function) [`progs/src/lxabi.c:334`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L334) `static void check_pipe_blocking(void)`
- `check_pipe_epipe` (function) [`progs/src/lxabi.c:356`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L356) `static void check_pipe_epipe(void)`
- `check_writev_pipe` (function) [`progs/src/lxabi.c:382`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L382) `static void check_writev_pipe(void)`
- `check_poll` (function) [`progs/src/lxabi.c:394`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L394) `static void check_poll(void)`
- `check_eventfd` (function) [`progs/src/lxabi.c:418`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L418) `static void check_eventfd(void)`
- `check_close_range` (function) [`progs/src/lxabi.c:443`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L443) `static void check_close_range(void)`
- `check_time` (function) [`progs/src/lxabi.c:455`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L455) `static void check_time(void)`
- `check_mkdir` (function) [`progs/src/lxabi.c:464`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L464) `static void check_mkdir(void)`
- `check_limits` (function) [`progs/src/lxabi.c:478`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L478) `static void check_limits(void)` -- The answers glibc sizes memory from: a finite stack limit (thread stacks default to it) and a CPU count that matches...
- `mono_us` (function) [`progs/src/lxabi.c:491`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L491) `static long mono_us(void)`
- `check_sleep` (function) [`progs/src/lxabi.c:500`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L500) `static void check_sleep(void)` -- Sleeps really wait: nanosleep for a relative interval, clock_nanosleep until an absolute monotonic deadline, and a...
- `lxabi_sleeper` (function) [`progs/src/lxabi.c:527`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L527) `static void *lxabi_sleeper(void *arg)` -- rc = clock_nanosleep(CLOCK_MONOTONIC, TIMER_ABSTIME, &abs_t, NULL); waited = mono_us() - t0...
- `child_status` (function) [`progs/src/lxabi.c:535`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L535) `static int child_status(void (*body)(void))` -- Fork a child that runs body, wait for it with a bounded spin and return * its wait status, or -1 when it never ended...
- `abort_from_worker_body` (function) [`progs/src/lxabi.c:555`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L555) `static void abort_from_worker_body(void)`
- `lxabi_exit_group_worker` (function) [`progs/src/lxabi.c:561`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L561) `static void *lxabi_exit_group_worker(void *arg)`
- `exit_group_from_worker_body` (function) [`progs/src/lxabi.c:567`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L567) `static void exit_group_from_worker_body(void)`
- `wild_jump_body` (function) [`progs/src/lxabi.c:573`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L573) `static void wild_jump_body(void)`
- `process` (function) [`progs/src/lxabi.c:581`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L581) `* process (never a kernel panic), and kill(pid, 0) or a harmless signal
 * leaves the target aliv...`
- `check_uid_gid` (function) [`progs/src/lxabi.c:642`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L642) `static void check_uid_gid(void)` -- Every process runs as root (uid/gid 0); glibc and CPython's startup * read these, and -ENOSYS made them answer...
- `check_rename_dir` (function) [`progs/src/lxabi.c:649`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L649) `static void check_rename_dir(void)` -- Directory rename within one parent: Linux allows it, and pip's * uninstall stashes a whole dist-info/pycache...
- `copy_dentry_name` (function) [`progs/src/lxabi.c:715`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L715) `static void copy_dentry_name(char *dst, size_t cap, const char *src)` -- getdents64 (217): a directory fd enumerates MiniFS entries with the right d_type and resumes across calls; a regular...
- `check_getdents64` (function) [`progs/src/lxabi.c:722`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L722) `static void check_getdents64(void)`
- `main` (function) [`progs/src/lxabi.c:789`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L789) `int main(void)`

## progs/src/lxhello.c
- `lx_syscall3` (function) [`progs/src/lxhello.c:11`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxhello.c#L11) `static long lx_syscall3(long n, long a1, long a2, long a3)`
- `lx_strlen` (function) [`progs/src/lxhello.c:23`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxhello.c#L23) `static unsigned long lx_strlen(const char *s)`
- `lx_write` (function) [`progs/src/lxhello.c:29`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxhello.c#L29) `static void lx_write(const char *s)`
- `lx_write_int` (function) [`progs/src/lxhello.c:33`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxhello.c#L33) `static void lx_write_int(long v)`
- `lmain` (function) [`progs/src/lxhello.c:46`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxhello.c#L46) `int lmain(long argc, char **argv)` -- static void lx_write_int(long v) { char buf[24]; int i = (int)sizeof(buf); int neg = 0; buf[--i] = 0; if (v < 0) {...

## progs/src/lxnet.c
Depends on: [`kernel/string.c`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/string.c)
- `report` (function) [`progs/src/lxnet.c:49`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxnet.c#L49) `static void report(const char *name, int ok, const char *detail)`
- `wait_for` (function) [`progs/src/lxnet.c:55`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxnet.c#L55) `static int wait_for(int fd, short events)`
- `read_all` (function) [`progs/src/lxnet.c:62`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxnet.c#L62) `static int read_all(int fd, char *buf, size_t len)` -- static void report(const char *name, int ok, const char *detail) { if (ok) printf("lxnet: %s ok\n", name); else {...
- `check_udp` (function) [`progs/src/lxnet.c:73`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxnet.c#L73) `static void check_udp(const struct sockaddr_in *peer)`
- `check_refused` (function) [`progs/src/lxnet.c:150`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxnet.c#L150) `static void check_refused(const struct sockaddr_in *peer)` -- A non-blocking connect to a port nobody listens on fails through poll * (POLLERR) with SO_ERROR = ECONNREFUSED...
- `check_tcp` (function) [`progs/src/lxnet.c:174`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxnet.c#L174) `static void check_tcp(const struct sockaddr_in *peer)`
- `check_misc` (function) [`progs/src/lxnet.c:217`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxnet.c#L217) `static void check_misc(void)`
- `dial` (function) [`progs/src/lxnet.c:236`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxnet.c#L236) `static int dial(const char *host, const char *port)` -- if (fd >= 0) close(fd); struct addrinfo hints, *res = NULL; memset(&hints, 0, sizeof hints); hints.ai_family =...
- `main` (function) [`progs/src/lxnet.c:280`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxnet.c#L280) `int main(int argc, char **argv)`

## progs/src/lxproc.c
Depends on: [`progs/minios_abi.h`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/minios_abi.h)
- `report_exe` (function) [`progs/src/lxproc.c:50`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxproc.c#L50) `static int report_exe(void)` -- uint32_t namesz; uint32_t descsz; uint32_t type; char     name[sizeof MINIOS_NOTE_NAME]; uint32_t desc; }...
- `report_fork` (function) [`progs/src/lxproc.c:64`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxproc.c#L64) `static int report_fork(void)` -- Fork a child that exits with LXPROC_CHILD_CODE and reap it; 0 when the * outcome is one of the two the contract allows.
- `main` (function) [`progs/src/lxproc.c:91`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxproc.c#L91) `int main(void)`

## progs/src/lxsecc.c
Depends on: [`kernel/string.c`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/string.c)
- `report` (function) [`progs/src/lxsecc.c:44`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxsecc.c#L44) `static void report(const char *name, int ok, const char *detail)`
- `exit_code_of` (function) [`progs/src/lxsecc.c:53`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxsecc.c#L53) `static int exit_code_of(int st)` -- Exit code of a reaped child under both encodings: Linux's status word (code << 8, signal in the low bits) and...
- `run_child` (function) [`progs/src/lxsecc.c:58`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxsecc.c#L58) `static int run_child(void (*body)(void))`
- `install_filter` (function) [`progs/src/lxsecc.c:72`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxsecc.c#L72) `static int install_filter(unsigned getpid_action)` -- Filter: arch guard, getpid -> ERRNO(err_getpid), write/exit/exit_group/ * rt_sigreturn/mprotect(no PROT_EXEC)/fork...
- `child_errno_action` (function) [`progs/src/lxsecc.c:100`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxsecc.c#L100) `static void child_errno_action(void)`
- `child_kill_action` (function) [`progs/src/lxsecc.c:107`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxsecc.c#L107) `static void child_kill_action(void)`
- `child_wx` (function) [`progs/src/lxsecc.c:116`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxsecc.c#L116) `static void child_wx(void)` -- The page is the child's own anonymous mapping, made before the filter (which forbids mmap): a copy-on-write page...
- `grandchild_inherits` (function) [`progs/src/lxsecc.c:127`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxsecc.c#L127) `static void grandchild_inherits(void)`
- `child_inherit` (function) [`progs/src/lxsecc.c:133`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxsecc.c#L133) `static void child_inherit(void)`
- `child_stacked` (function) [`progs/src/lxsecc.c:142`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxsecc.c#L142) `static void child_stacked(void)`
- `child_strict` (function) [`progs/src/lxsecc.c:150`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxsecc.c#L150) `static void child_strict(void)`
- `child_no_nnp` (function) [`progs/src/lxsecc.c:157`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxsecc.c#L157) `static void child_no_nnp(void)`
- `child_bad_program` (function) [`progs/src/lxsecc.c:165`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxsecc.c#L165) `static void child_bad_program(void)`
- `check_prctl_flags` (function) [`progs/src/lxsecc.c:177`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxsecc.c#L177) `static void check_prctl_flags(void)`
- `check_proc_self_exe` (function) [`progs/src/lxsecc.c:197`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxsecc.c#L197) `static void check_proc_self_exe(const char *argv0)`
- `main` (function) [`progs/src/lxsecc.c:215`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxsecc.c#L215) `int main(int argc, char **argv)`

## progs/src/lxsel.c
Depends on: [`kernel/time.c`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/time.c)
- `report` (function) [`progs/src/lxsel.c:36`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxsel.c#L36) `static void report(const char *name, int ok)`
- `raw_select` (function) [`progs/src/lxsel.c:45`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxsel.c#L45) `static long raw_select(long nfds, fd_set *r, fd_set *w, fd_set *e,
                       struct ...`
- `raw_pselect6` (function) [`progs/src/lxsel.c:50`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxsel.c#L50) `static long raw_pselect6(long nfds, fd_set *r, fd_set *w, fd_set *e,
                         str...`
- `elapsed_ms` (function) [`progs/src/lxsel.c:55`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxsel.c#L55) `static long elapsed_ms(struct timespec *a, struct timespec *b)`
- `main` (function) [`progs/src/lxsel.c:60`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxsel.c#L60) `int main(void)`

## progs/src/lxtls.c
Depends on: [`kernel/string.c`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/string.c)
- `lxtls_sink` (function) [`progs/src/lxtls.c:39`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxtls.c#L39) `static size_t lxtls_sink(char *data, size_t size, size_t nmemb, void *user)` -- Count the body without storing it: the probe proves transport, not * content.
- `lxtls_debug` (function) [`progs/src/lxtls.c:46`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxtls.c#L46) `static int lxtls_debug(CURL *h, curl_infotype type, char *data, size_t size, void *user)` -- Count the body without storing it: the probe proves transport, not * content. static size_t lxtls_sink(char *data...
- `lxtls_step` (function) [`progs/src/lxtls.c:65`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxtls.c#L65) `static int lxtls_step(const char *name, int ok)` -- return 0; for (i = 0; i <= size; i++) { if (i == size || data[i] == '\n') { size_t len = i - start; if (len > 0 &&...
- `lxtls_rand` (function) [`progs/src/lxtls.c:73`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxtls.c#L73) `static int lxtls_rand(void)` -- } fflush(stdout); return 0; } /* Report one RAND step and, on failure, OpenSSL's error queue. static int...
- `main` (function) [`progs/src/lxtls.c:87`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxtls.c#L87) `int main(int argc, char **argv)`

## progs/src/lz4.c
- `kernel` (function) [`progs/src/lz4.c:6`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lz4.c#L6) `* * The codec lives in the kernel (lz4_kernel.c, the same one MiniFS uses), so * these tools are thin front-ends...`
- `free` (function) [`progs/src/lz4.c:15`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lz4.c#L15) `void free();`
- `printf` (function) [`progs/src/lz4.c:16`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lz4.c#L16) `int printf();`
- `strcmp` (function) [`progs/src/lz4.c:17`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lz4.c#L17) `int strcmp();`
- `strlen` (function) [`progs/src/lz4.c:18`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lz4.c#L18) `int strlen();`
- `fopen` (function) [`progs/src/lz4.c:19`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lz4.c#L19) `void *fopen();`
- `fclose` (function) [`progs/src/lz4.c:20`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lz4.c#L20) `int fclose();`
- `fread` (function) [`progs/src/lz4.c:21`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lz4.c#L21) `int fread();`
- `fwrite` (function) [`progs/src/lz4.c:22`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lz4.c#L22) `int fwrite();`
- `fseek` (function) [`progs/src/lz4.c:23`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lz4.c#L23) `int fseek();`
- `ftell` (function) [`progs/src/lz4.c:24`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lz4.c#L24) `int ftell();`
- `rewind` (function) [`progs/src/lz4.c:25`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lz4.c#L25) `void rewind();`
- `lz4_compress` (function) [`progs/src/lz4.c:27`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lz4.c#L27) `int lz4_compress(char *src, int srclen, char *dst, int dstcap);`
- `lz4_decompress` (function) [`progs/src/lz4.c:28`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lz4.c#L28) `int lz4_decompress(char *src, int srclen, char *dst, int dstcap);`
- `lz4_has` (function) [`progs/src/lz4.c:39`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lz4.c#L39) `static int lz4_has(const char *s, const char *needle)`
- `lz4_read_all` (function) [`progs/src/lz4.c:53`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lz4.c#L53) `static char *lz4_read_all(const char *name, int *len)`
- `lz4_write_all` (function) [`progs/src/lz4.c:70`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lz4.c#L70) `static int lz4_write_all(const char *name, char *data, int len)`
- `lz4_compress_file` (function) [`progs/src/lz4.c:80`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lz4.c#L80) `static int lz4_compress_file(const char *src, const char *dst)`
- `lz4_decompress_file` (function) [`progs/src/lz4.c:117`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lz4.c#L117) `static int lz4_decompress_file(const char *src, const char *dst)`
- `main` (function) [`progs/src/lz4.c:164`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lz4.c#L164) `int main(int argc, char **argv)`

## progs/src/lzss.c
- `malloc` (function) [`progs/src/lzss.c:13`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lzss.c#L13) `void *malloc();`
- `free` (function) [`progs/src/lzss.c:14`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lzss.c#L14) `void free();`
- `printf` (function) [`progs/src/lzss.c:15`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lzss.c#L15) `int printf();`
- `strcmp` (function) [`progs/src/lzss.c:16`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lzss.c#L16) `int strcmp();`
- `strlen` (function) [`progs/src/lzss.c:17`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lzss.c#L17) `int strlen();`
- `fopen` (function) [`progs/src/lzss.c:18`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lzss.c#L18) `void *fopen();`
- `fclose` (function) [`progs/src/lzss.c:19`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lzss.c#L19) `int fclose();`
- `fread` (function) [`progs/src/lzss.c:20`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lzss.c#L20) `int fread();`
- `fwrite` (function) [`progs/src/lzss.c:21`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lzss.c#L21) `int fwrite();`
- `fseek` (function) [`progs/src/lzss.c:22`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lzss.c#L22) `int fseek();`
- `ftell` (function) [`progs/src/lzss.c:23`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lzss.c#L23) `int ftell();`
- `rewind` (function) [`progs/src/lzss.c:24`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lzss.c#L24) `void rewind();`
- `lz_in_getc` (function) [`progs/src/lzss.c:64`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lzss.c#L64) `static int lz_in_getc(void)`
- `lz_out_put` (function) [`progs/src/lzss.c:69`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lzss.c#L69) `static void lz_out_put(int c)`
- `lz_putbit1` (function) [`progs/src/lzss.c:74`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lzss.c#L74) `static void lz_putbit1(void)`
- `lz_putbit0` (function) [`progs/src/lzss.c:84`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lzss.c#L84) `static void lz_putbit0(void)`
- `lz_flush_bits` (function) [`progs/src/lzss.c:93`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lzss.c#L93) `static void lz_flush_bits(void)`
- `lz_out_literal` (function) [`progs/src/lzss.c:97`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lzss.c#L97) `static void lz_out_literal(int c)`
- `lz_out_pair` (function) [`progs/src/lzss.c:105`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lzss.c#L105) `static void lz_out_pair(int x, int y)`
- `lz_encode` (function) [`progs/src/lzss.c:118`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lzss.c#L118) `static int lz_encode(void)`
- `lz_getbit` (function) [`progs/src/lzss.c:173`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lzss.c#L173) `static int lz_getbit(int n)`
- `lz_decode` (function) [`progs/src/lzss.c:189`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lzss.c#L189) `static int lz_decode(void)`
- `lz_hdr_put` (function) [`progs/src/lzss.c:218`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lzss.c#L218) `static void lz_hdr_put(char *h, int size)`
- `lz_hdr_get` (function) [`progs/src/lzss.c:229`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lzss.c#L229) `static int lz_hdr_get(char *h)`
- `lz_has` (function) [`progs/src/lzss.c:237`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lzss.c#L237) `static int lz_has(const char *s, const char *needle)`
- `lz_read_all` (function) [`progs/src/lzss.c:251`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lzss.c#L251) `static char *lz_read_all(const char *name, int *len)`
- `lz_write_all` (function) [`progs/src/lzss.c:268`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lzss.c#L268) `static int lz_write_all(const char *name, char *data, int len)`
- `lz_compress` (function) [`progs/src/lzss.c:278`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lzss.c#L278) `static int lz_compress(const char *src, const char *dst)`
- `lz_decompress` (function) [`progs/src/lzss.c:325`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lzss.c#L325) `static int lz_decompress(const char *src, const char *dst)`
- `main` (function) [`progs/src/lzss.c:397`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lzss.c#L397) `int main(int argc, char **argv)`

## progs/src/mmreuse.c
- `ENOMEM` (function) [`progs/src/mmreuse.c:3`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/mmreuse.c#L3) `* downward mmap cursor drains until a map fails with ENOMEM (-12);`
- `mmap_anon` (function) [`progs/src/mmreuse.c:7`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/mmreuse.c#L7) `static long mmap_anon(long len)` -- mmap/munmap reclaim stress test.
- `munmap` (function) [`progs/src/mmreuse.c:21`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/mmreuse.c#L21) `static long munmap(long addr, long len)`
- `exit_now` (function) [`progs/src/mmreuse.c:31`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/mmreuse.c#L31) `static void exit_now(long code)`

## progs/src/mprot.c
- `mmap_anon` (function) [`progs/src/mprot.c:11`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/mprot.c#L11) `static long mmap_anon(long len)`
- `mprotect_sys` (function) [`progs/src/mprot.c:25`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/mprot.c#L25) `static long mprotect_sys(long addr, long len, long prot)`
- `write_str` (function) [`progs/src/mprot.c:36`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/mprot.c#L36) `static long write_str(const char *s, long n)`
- `exit_now` (function) [`progs/src/mprot.c:44`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/mprot.c#L44) `static void exit_now(long code)`

## progs/src/mthreads.h
Depends on: [`progs/minios_abi.h`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/minios_abi.h)
Imported by: [`progs/src/fptest.c`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/fptest.c), [`progs/src/scfuzz.c`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/scfuzz.c), [`progs/src/thdemo.c`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/thdemo.c)
- `m_syscall6` (function) [`progs/src/mthreads.h:50`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/mthreads.h#L50) `static inline long m_syscall6(long n, long a, long b, long c)`
- `myield` (function) [`progs/src/mthreads.h:59`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/mthreads.h#L59) `static inline void myield(void)`
- `mfutex_wait` (function) [`progs/src/mthreads.h:63`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/mthreads.h#L63) `static inline long mfutex_wait(volatile int *addr, int val)`
- `mfutex_wake` (function) [`progs/src/mthreads.h:67`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/mthreads.h#L67) `static inline long mfutex_wake(volatile int *addr, int n)`
- `mmutex_init` (function) [`progs/src/mthreads.h:71`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/mthreads.h#L71) `static inline void mmutex_init(mmutex_t *m)`
- `mmutex_lock` (function) [`progs/src/mthreads.h:75`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/mthreads.h#L75) `static inline void mmutex_lock(mmutex_t *m)`
- `mmutex_unlock` (function) [`progs/src/mthreads.h:90`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/mthreads.h#L90) `static inline void mmutex_unlock(mmutex_t *m)`
- `mthread_entry` (function) [`progs/src/mthreads.h:98`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/mthreads.h#L98) `static void mthread_entry(void *p)` -- Thread entry trampoline: runs fn(arg), stores the return, exits 0. * The exit code is always 0; join reads retval...
- `mthread_create` (function) [`progs/src/mthreads.h:117`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/mthreads.h#L117) `static int mthread_create(mthread_t *t, void *(*fn)(void *), void *arg)`
- `mthread_join` (function) [`progs/src/mthreads.h:144`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/mthreads.h#L144) `static int mthread_join(mthread_t t, void **retval)` -- Join: wait4 (Linux semantics) answers the reaped pid and stores the status word; the thread always exits 0, so a...

## progs/src/mtop.c
- `syscall` (function) [`progs/src/mtop.c:12`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/mtop.c#L12) `* * All system figures come from the MINFO syscall (251): heap used / * free, ramdisk used / cap, MiniFS free /...`
- `putchar` (function) [`progs/src/mtop.c:35`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/mtop.c#L35) `int putchar();`
- `strlen` (function) [`progs/src/mtop.c:36`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/mtop.c#L36) `int strlen();`
- `strcmp` (function) [`progs/src/mtop.c:37`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/mtop.c#L37) `int strcmp();`
- `fopen` (function) [`progs/src/mtop.c:38`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/mtop.c#L38) `void *fopen();`
- `fclose` (function) [`progs/src/mtop.c:39`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/mtop.c#L39) `int fclose();`
- `fread` (function) [`progs/src/mtop.c:40`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/mtop.c#L40) `int fread();`
- `rewind` (function) [`progs/src/mtop.c:41`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/mtop.c#L41) `void rewind();`
- `socket` (function) [`progs/src/mtop.c:42`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/mtop.c#L42) `int socket();`
- `close` (function) [`progs/src/mtop.c:43`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/mtop.c#L43) `int close();`
- `net_dns_resolve` (function) [`progs/src/mtop.c:44`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/mtop.c#L44) `int net_dns_resolve();`
- `sc3` (function) [`progs/src/mtop.c:63`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/mtop.c#L63) `static long sc3(long n, long a1, long a2, long a3)`
- `mtop_time` (function) [`progs/src/mtop.c:72`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/mtop.c#L72) `static long mtop_time(void)`
- `mtop_rtc` (function) [`progs/src/mtop.c:76`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/mtop.c#L76) `static long mtop_rtc(int *h, int *m, int *s)`
- `mtop_key` (function) [`progs/src/mtop.c:80`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/mtop.c#L80) `static long mtop_key(void)`
- `mtop_minfo` (function) [`progs/src/mtop.c:84`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/mtop.c#L84) `static long mtop_minfo(long sel, long *o1, long *o2)`
- `emit` (function) [`progs/src/mtop.c:90`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/mtop.c#L90) `static void emit(char *s)`
- `mtop_quit_key` (function) [`progs/src/mtop.c:94`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/mtop.c#L94) `static int mtop_quit_key(long k)`
- `mtop_clear_ansi` (function) [`progs/src/mtop.c:103`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/mtop.c#L103) `static void mtop_clear_ansi(void)`
- `mtop_clear` (function) [`progs/src/mtop.c:113`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/mtop.c#L113) `static void mtop_clear(void)`
- `mtop_atoi` (function) [`progs/src/mtop.c:117`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/mtop.c#L117) `static int mtop_atoi(char *s)`
- `mtop_putu` (function) [`progs/src/mtop.c:136`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/mtop.c#L136) `static void mtop_putu(long v)`
- `mtop_put2` (function) [`progs/src/mtop.c:158`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/mtop.c#L158) `static void mtop_put2(int v)`
- `mtop_put_kb` (function) [`progs/src/mtop.c:163`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/mtop.c#L163) `static void mtop_put_kb(long kb)`
- `mtop_bar` (function) [`progs/src/mtop.c:179`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/mtop.c#L179) `static void mtop_bar(long v, long max, int w)`
- `mtop_hist_max` (function) [`progs/src/mtop.c:194`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/mtop.c#L194) `static long mtop_hist_max(long *h, int n)`
- `mtop_hist_push` (function) [`progs/src/mtop.c:204`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/mtop.c#L204) `static void mtop_hist_push(long *h, long v)`
- `mtop_spark` (function) [`progs/src/mtop.c:214`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/mtop.c#L214) `static void mtop_spark(long *h, int n)`
- `mtop_mem` (function) [`progs/src/mtop.c:242`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/mtop.c#L242) `static long mtop_mem(long *used, long *freeb, long *total)`
- `mtop_cpu` (function) [`progs/src/mtop.c:253`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/mtop.c#L253) `static long mtop_cpu(long *count, long *busy)`
- `mtop_disk_open` (function) [`progs/src/mtop.c:289`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/mtop.c#L289) `static void mtop_disk_open(void)`
- `mtop_disk_read` (function) [`progs/src/mtop.c:313`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/mtop.c#L313) `static long mtop_disk_read(long *bytes)`
- `mtop_net_probe` (function) [`progs/src/mtop.c:337`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/mtop.c#L337) `static long mtop_net_probe(long *dns_ms, long *sock_ok)`
- `mtop_frame` (function) [`progs/src/mtop.c:355`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/mtop.c#L355) `static void mtop_frame(int n)`
- `main` (function) [`progs/src/mtop.c:531`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/mtop.c#L531) `int main(int argc, char **argv)`

## progs/src/mvrn.c
- `mvrn_sc3` (function) [`progs/src/mvrn.c:9`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/mvrn.c#L9) `static long mvrn_sc3(long n, long a1, long a2, long a3)` -- mvrn -- rename(82) syscall probe.
- `mvrn_write` (function) [`progs/src/mvrn.c:16`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/mvrn.c#L16) `static void mvrn_write(const char *s, unsigned long len)`
- `mvrn_exit` (function) [`progs/src/mvrn.c:20`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/mvrn.c#L20) `static void mvrn_exit(long code)`
- `mvrn_fail` (function) [`progs/src/mvrn.c:24`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/mvrn.c#L24) `static void mvrn_fail(int step)`
- `lmain` (function) [`progs/src/mvrn.c:32`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/mvrn.c#L32) `int lmain(void)`

## progs/src/nx.c
- `write_str` (function) [`progs/src/nx.c:11`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/nx.c#L11) `static long write_str(const char *s, long n)`
- `exit_now` (function) [`progs/src/nx.c:19`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/nx.c#L19) `static void exit_now(long code)`

## progs/src/opl3.c
Depends on: [`kernel/string.c`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/string.c), [`progs/minios_abi.h`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/minios_abi.h)
Imported by: [`progs/piano/piano.c`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/piano/piano.c)
- `sys_time` (function) [`progs/src/opl3.c:36`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/opl3.c#L36) `static long sys_time(void)`
- `sys_open` (function) [`progs/src/opl3.c:39`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/opl3.c#L39) `static long sys_open(long on)`
- `sys_submit` (function) [`progs/src/opl3.c:42`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/opl3.c#L42) `static long sys_submit(const void *buf, long len)`
- `busy_ms` (function) [`progs/src/opl3.c:46`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/opl3.c#L46) `static void busy_ms(long ms)`
- `opl3_set_instrument` (function) [`progs/src/opl3.c:52`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/opl3.c#L52) `static void opl3_set_instrument(opl3_chip *chip)` -- } static long sys_open(long on) { long r; __asm__ volatile("syscall":"=a"(r):"a"(SYS_SB16_OPEN),"D"(on):"rcx","r11","...
- `opl3_note` (function) [`progs/src/opl3.c:69`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/opl3.c#L69) `static void opl3_note(opl3_chip *chip, unsigned block, unsigned fnum, int on)`
- `render` (function) [`progs/src/opl3.c:77`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/opl3.c#L77) `static void render(opl3_chip *chip, long ms, long *fail)` -- Render `ms` of the current note and stream it to the SB16.
- `main` (function) [`progs/src/opl3.c:107`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/opl3.c#L107) `int main(void)`

## progs/src/pcmap.c
- `sc_open` (function) [`progs/src/pcmap.c:12`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/pcmap.c#L12) `static long sc_open(const char *p)` -- pcmap probe: file-backed MAP_PRIVATE mmap shares text.
- `sc_mmap` (function) [`progs/src/pcmap.c:21`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/pcmap.c#L21) `static long sc_mmap(long len, long prot, long flags, long fd, long off)`
- `sc_write` (function) [`progs/src/pcmap.c:34`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/pcmap.c#L34) `static long sc_write(long fd, const char *s, long n)`
- `sc_exit` (function) [`progs/src/pcmap.c:42`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/pcmap.c#L42) `static void sc_exit(long code)`
- `sc_fnv` (function) [`progs/src/pcmap.c:46`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/pcmap.c#L46) `static unsigned long sc_fnv(const char *p, long n)`
- `sc_hex8` (function) [`progs/src/pcmap.c:56`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/pcmap.c#L56) `static void sc_hex8(unsigned long v, char *out)`
- `sc_munmap` (function) [`progs/src/pcmap.c:65`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/pcmap.c#L65) `static long sc_munmap(long addr, long len)`

## progs/src/pgrptest.c
- `kill` (function) [`progs/src/pgrptest.c:9`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/pgrptest.c#L9) `* its own group with kill(-pgrp, 0), a dead group with -ESRCH and rejects
 * a negative pgid with...`
- `px_strlen` (function) [`progs/src/pgrptest.c:39`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/pgrptest.c#L39) `static unsigned long px_strlen(const char *s)`
- `px_write` (function) [`progs/src/pgrptest.c:45`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/pgrptest.c#L45) `static void px_write(const char *s)`
- `px_exit` (function) [`progs/src/pgrptest.c:49`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/pgrptest.c#L49) `static void px_exit(long code)`

## progs/src/pip.c
Depends on: [`kernel/string.c`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/string.c), [`progs/minios_abi.h`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/minios_abi.h)
- `main` (function) [`progs/src/pip.c:45`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/pip.c#L45) `int main(int argc, char **argv)` -- uint32_t namesz; uint32_t descsz; uint32_t type; char     name[sizeof MINIOS_NOTE_NAME]; uint32_t desc; }...

## progs/src/pollready.c
- `p_write` (function) [`progs/src/pollready.c:26`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/pollready.c#L26) `static long p_write(long fd, const char *s, long n)`
- `p_strlen` (function) [`progs/src/pollready.c:30`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/pollready.c#L30) `static unsigned long p_strlen(const char *s)`
- `p_puts` (function) [`progs/src/pollready.c:36`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/pollready.c#L36) `static void p_puts(long fd, const char *s)`
- `p_atoi` (function) [`progs/src/pollready.c:40`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/pollready.c#L40) `static int p_atoi(const char *s)`
- `p_parse_ip` (function) [`progs/src/pollready.c:46`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/pollready.c#L46) `static int p_parse_ip(const char *s, unsigned char out[4])`
- `lmain` (function) [`progs/src/pollready.c:63`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/pollready.c#L63) `int lmain(long argc, char **argv)` -- int v = 0; int digits = 0; while (*s >= '0' && *s <= '9') { v = v * 10 + (*s - '0'); s++; digits++; } if (!digits ||...


Next: [API_p20.md](Agent-API_p20)
