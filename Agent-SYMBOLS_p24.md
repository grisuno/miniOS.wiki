# Symbols (page 24 of 25)
Previous: [SYMBOLS_p23.md](Agent-SYMBOLS_p23)

| Symbol | Kind | File:Line | Signature |
|--------|------|-----------|-----------|
| `str_probe` | function | [`tests/test_sanitize.c:54`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tests/test_sanitize.c#L54) | `static long str_probe(unsigned long p)` |
| `user_range_ok` | function | [`tests/test_sanitize.c:20`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tests/test_sanitize.c#L20) | `int user_range_ok(unsigned long p, unsigned long len)` |
| `user_str_ok` | function | [`tests/test_sanitize.c:26`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tests/test_sanitize.c#L26) | `int user_str_ok(unsigned long p, unsigned long maxlen)` |
| `CHECK` | macro | [`tests/test_sync.c:37`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tests/test_sync.c#L37) | `#define CHECK(cond, msg)` |
| `fresh_all` | function | [`tests/test_sync.c:52`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tests/test_sync.c#L52) | `static void fresh_all(void)` |
| `fresh_proc` | function | [`tests/test_sync.c:44`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tests/test_sync.c#L44) | `static void fresh_proc(int pid)` |
| `main` | function | [`tests/test_sync.c:63`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tests/test_sync.c#L63) | `int main(void)` |
| `proc_get` | function | [`tests/test_sync.c:24`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tests/test_sync.c#L24) | `proc_t *proc_get(int pid)` |
| `schedule` | function | [`tests/test_sync.c:30`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tests/test_sync.c#L30) | `void schedule(void)` |
| `CHECK` | macro | [`tests/test_theme.c:16`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tests/test_theme.c#L16) | `#define CHECK(cond, msg)` |
| `X` | macro | [`tests/test_theme.c:29`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tests/test_theme.c#L29) | `#define X(k, i)` |
| `check_theme_file` | function | [`tests/test_theme.c:78`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tests/test_theme.c#L78) | `static void check_theme_file(const char *path)` |
| `cube_exact` | function | [`tests/test_theme.c:74`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tests/test_theme.c#L74) | `static int cube_exact(long v)` |
| `main` | function | [`tests/test_theme.c:107`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tests/test_theme.c#L107) | `int main(void)` |
| `t_name_ok` | function | [`tests/test_theme.c:34`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tests/test_theme.c#L34) | `static int t_name_ok(const char *name)` |
| `t_parse_line` | function | [`tests/test_theme.c:46`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tests/test_theme.c#L46) | `static int t_parse_line(const char *line, int *idx, long v[3])` |
| `tslot` | struct | [`tests/test_theme.c:23`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tests/test_theme.c#L23) | `` |
| `CHECK` | macro | [`tests/test_tick.c:17`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tests/test_tick.c#L17) | `#define CHECK(cond, msg)` |
| `dummy` | function | [`tests/test_tick.c:47`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tests/test_tick.c#L47) | `static void dummy(void *ctx)` |
| `main` | function | [`tests/test_tick.c:52`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tests/test_tick.c#L52) | `int main(void)` |
| `rec_a` | function | [`tests/test_tick.c:24`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tests/test_tick.c#L24) | `static void rec_a(void *ctx)` |
| `rec_b` | function | [`tests/test_tick.c:31`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tests/test_tick.c#L31) | `static void rec_b(void *ctx)` |
| `rec_d` | function | [`tests/test_tick.c:38`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tests/test_tick.c#L38) | `static void rec_d(void *ctx)` |
| `CHECK` | macro | [`tests/test_usbblk.c:36`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tests/test_usbblk.c#L36) | `#define CHECK(cond, msg)` |
| `device_find` | function | [`tests/test_usbblk.c:26`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tests/test_usbblk.c#L26) | `device_t *device_find(const char *name)` |
| `device_register` | function | [`tests/test_usbblk.c:20`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tests/test_usbblk.c#L20) | `int device_register(device_t *dev)` |
| `main` | function | [`tests/test_usbblk.c:43`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tests/test_usbblk.c#L43) | `int main(void)` |
| `CHECK` | macro | [`tests/test_usbhid.c:41`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tests/test_usbhid.c#L41) | `#define CHECK(cond, msg)` |
| `check_usage` | function | [`tests/test_usbhid.c:48`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tests/test_usbhid.c#L48) | `static void check_usage(unsigned usage, unsigned char want_sc, int want_e0,                      ...` |
| `kbd_feed_scancode` | function | [`tests/test_usbhid.c:22`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tests/test_usbhid.c#L22) | `int kbd_feed_scancode(unsigned char sc)` |
| `kbd_q_push` | function | [`tests/test_usbhid.c:30`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tests/test_usbhid.c#L30) | `void kbd_q_push(unsigned char c)` |
| `main` | function | [`tests/test_usbhid.c:59`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tests/test_usbhid.c#L59) | `int main(void)` |
| `CHECK` | macro | [`tests/test_vedit_build.c:33`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tests/test_vedit_build.c#L33) | `#define CHECK(cond, msg)` |
| `main` | function | [`tests/test_vedit_build.c:345`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tests/test_vedit_build.c#L345) | `int main(void)` |
| `t_base_of` | function | [`tests/test_vedit_build.c:51`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tests/test_vedit_build.c#L51) | `static int t_base_of(const char *fname, char *dst, size_t cap)` |
| `t_cmd` | function | [`tests/test_vedit_build.c:299`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tests/test_vedit_build.c#L299) | `static int t_cmd(const char *name)` |
| `t_has_ext` | function | [`tests/test_vedit_build.c:40`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tests/test_vedit_build.c#L40) | `static int t_has_ext(const char *fname, const char *ext)` |
| `t_join` | function | [`tests/test_vedit_build.c:71`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tests/test_vedit_build.c#L71) | `static int t_join(const char *dir, const char *base, const char *ext,                   char *dst...` |
| `t_lang_of` | function | [`tests/test_vedit_build.c:101`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tests/test_vedit_build.c#L101) | `static int t_lang_of(const char *fname)` |
| `t_link_fmt` | function | [`tests/test_vedit_build.c:87`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tests/test_vedit_build.c#L87) | `static int t_link_fmt(const char *s)` |
| `t_magic` | function | [`tests/test_vedit_build.c:268`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tests/test_vedit_build.c#L268) | `static int t_magic(const char *text, const char *pat, int *mlen)` |
| `t_matom` | function | [`tests/test_vedit_build.c:188`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tests/test_vedit_build.c#L188) | `static int t_matom(const char *pat, int c, int *atom_len)` |
| `t_mclass` | function | [`tests/test_vedit_build.c:166`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tests/test_vedit_build.c#L166) | `static int t_mclass(int c, const char *cls)` |
| `t_mhere` | function | [`tests/test_vedit_build.c:211`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tests/test_vedit_build.c#L211) | `static int t_mhere(const char *text, const char *pat, int *mlen)` |
| `t_parse_key` | function | [`tests/test_vedit_build.c:312`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tests/test_vedit_build.c#L312) | `static int t_parse_key(const char *s)` |
| `t_run_kind` | function | [`tests/test_vedit_build.c:121`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tests/test_vedit_build.c#L121) | `static int t_run_kind(const char *fname)` |
| `t_str_case` | function | [`tests/test_vedit_build.c:131`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tests/test_vedit_build.c#L131) | `static void t_str_case(char *s, int mode)` |
| `t_transpose` | function | [`tests/test_vedit_build.c:157`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tests/test_vedit_build.c#L157) | `static void t_transpose(char *s, int len, int pos)` |
| `CHECK` | macro | [`tests/test_vma.c:20`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tests/test_vma.c#L20) | `#define CHECK(cond, msg)` |
| `black_height` | function | [`tests/test_vma.c:27`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tests/test_vma.c#L27) | `static int black_height(const vma_node_t *n)` |
| `count_nodes` | function | [`tests/test_vma.c:75`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tests/test_vma.c#L75) | `static int count_nodes(const vma_node_t *root)` |
| `main` | function | [`tests/test_vma.c:199`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tests/test_vma.c#L199) | `int main(void)` |
| `test_file_tags_and_containing` | function | [`tests/test_vma.c:167`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tests/test_vma.c#L167) | `static void test_file_tags_and_containing(void)` |
| `test_full_drain` | function | [`tests/test_vma.c:153`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tests/test_vma.c#L153) | `static void test_full_drain(void)` |
| `test_insert_find_delete` | function | [`tests/test_vma.c:89`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tests/test_vma.c#L89) | `static void test_insert_find_delete(void)` |
| `test_pool_exhaustion` | function | [`tests/test_vma.c:136`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tests/test_vma.c#L136) | `static void test_pool_exhaustion(void)` |
| `tree_valid` | function | [`tests/test_vma.c:38`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tests/test_vma.c#L38) | `static int tree_valid(const vma_node_t *root)` |
| `LIST_MAX` | macro | [`tests/test_vma_bench.c:20`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tests/test_vma_bench.c#L20) | `#define LIST_MAX` |
| `bench` | function | [`tests/test_vma_bench.c:34`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tests/test_vma_bench.c#L34) | `static void bench(int n)` |
| `l_find` | function | [`tests/test_vma_bench.c:28`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tests/test_vma_bench.c#L28) | `static int l_find(unsigned long b)` |
| `l_insert` | function | [`tests/test_vma_bench.c:23`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tests/test_vma_bench.c#L23) | `static void l_insert(unsigned long b)` |
| `main` | function | [`tests/test_vma_bench.c:54`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tests/test_vma_bench.c#L54) | `int main(void)` |
| `now_us` | function | [`tests/test_vma_bench.c:13`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tests/test_vma_bench.c#L13) | `static long now_us(void)` |
| `CHECK` | macro | [`tests/test_wl.c:20`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tests/test_wl.c#L20) | `#define CHECK(cond, msg)` |
| `main` | function | [`tests/test_wl.c:27`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tests/test_wl.c#L27) | `int main(void)` |
| `CHECK` | macro | [`tests/test_wm.c:22`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tests/test_wm.c#L22) | `#define CHECK(cond, msg)` |
| `main` | function | [`tests/test_wm.c:29`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tests/test_wm.c#L29) | `int main(void)` |
| `CHECK` | macro | [`tests/test_xhci.c:23`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tests/test_xhci.c#L23) | `#define CHECK(cond, msg)` |
| `main` | function | [`tests/test_xhci.c:30`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tests/test_xhci.c#L30) | `int main(void)` |
| `CHECK` | macro | [`tls_test.c:62`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tls_test.c#L62) | `#define CHECK(name, cond)` |
| `bytes_eq` | function | [`tls_test.c:80`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tls_test.c#L80) | `static int bytes_eq(const unsigned char *a, const unsigned char *b, int n)` |
| `hexdigit` | function | [`tls_test.c:67`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tls_test.c#L67) | `static int hexdigit(int c)` |
| `http_over_tls` | function | [`tls_test.c:265`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tls_test.c#L265) | `static int http_over_tls(int port, const char *host)` |
| `main` | function | [`tls_test.c:349`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tls_test.c#L349) | `int main(int argc, char **argv)` |
| `scenario_bad_ca` | function | [`tls_test.c:329`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tls_test.c#L329) | `static int scenario_bad_ca(int port)` |
| `scenario_bad_host` | function | [`tls_test.c:319`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tls_test.c#L319) | `static int scenario_bad_host(int port)` |
| `scenario_expired` | function | [`tls_test.c:339`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tls_test.c#L339) | `static int scenario_expired(int port)` |
| `scenario_good` | function | [`tls_test.c:290`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tls_test.c#L290) | `static int scenario_good(int port)` |
| `scenario_wild_deep` | function | [`tls_test.c:309`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tls_test.c#L309) | `static int scenario_wild_deep(int port)` |
| `scenario_wild_good` | function | [`tls_test.c:295`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tls_test.c#L295) | `static int scenario_wild_good(int port)` |
| `scenario_wild_root` | function | [`tls_test.c:299`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tls_test.c#L299) | `static int scenario_wild_root(int port)` |
| `tcp_connect` | function | [`tls_test.c:249`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tls_test.c#L249) | `static int tcp_connect(int port)` |
| `test_gcm` | function | [`tls_test.c:114`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tls_test.c#L114) | `static void test_gcm(void)` |
| `test_p256` | function | [`tls_test.c:154`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tls_test.c#L154) | `static void test_p256(void)` |
| `test_rsa_ecdsa_vectors` | function | [`tls_test.c:200`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tls_test.c#L200) | `static void test_rsa_ecdsa_vectors(void)` |
| `test_sha256` | function | [`tls_test.c:88`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tls_test.c#L88) | `static void test_sha256(void)` |
| `test_sha384` | function | [`tls_test.c:103`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tls_test.c#L103) | `static void test_sha384(void)` |
| `tls_test_close` | function | [`tls_test.c:54`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tls_test.c#L54) | `void tls_test_close(int fd)` |
| `tls_test_recv` | function | [`tls_test.c:36`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tls_test.c#L36) | `int tls_test_recv(int fd, char *buf, int len)` |
| `tls_test_recv_timeout` | function | [`tls_test.c:41`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tls_test.c#L41) | `int tls_test_recv_timeout(int fd, char *buf, int len, unsigned long ms)` |
| `tls_test_send` | function | [`tls_test.c:26`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tls_test.c#L26) | `int tls_test_send(int fd, const char *buf, int len)` |
| `unhex` | function | [`tls_test.c:74`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tls_test.c#L74) | `static void unhex(const char *hex, unsigned char *out, int n)` |
| `main` | function | [`tools/abi_stamp.c:14`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/abi_stamp.c#L14) | `int main(void)` |
| `WlBoot` | class | [`tools/boot_wl.py:67`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/boot_wl.py#L67) | `class WlBoot` |
| `WlBootConfig` | class | [`tools/boot_wl.py:40`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/boot_wl.py#L40) | `class WlBootConfig` |
| `__init__` | method | [`tools/boot_wl.py:68`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/boot_wl.py#L68) | `def __init__(self, cfg)` |
| `boot` | method | [`tools/boot_wl.py:91`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/boot_wl.py#L91) | `def boot(self)` |
| `close` | method | [`tools/boot_wl.py:80`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/boot_wl.py#L80) | `def close(self)` |
| `fail` | method | [`tools/boot_wl.py:75`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/boot_wl.py#L75) | `def fail(self, msg)` |
| `headless` | method | [`tools/boot_wl.py:182`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/boot_wl.py#L182) | `def headless(self)` |
| `main` | method | [`tools/boot_wl.py:226`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/boot_wl.py#L226) | `def main()` |
| `proxy` | method | [`tools/boot_wl.py:195`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/boot_wl.py#L195) | `def proxy(self)` |
| `qmp` | method | [`tools/boot_wl.py:165`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/boot_wl.py#L165) | `def qmp(self, obj)` |
| `send` | method | [`tools/boot_wl.py:135`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/boot_wl.py#L135) | `def send(self, line)` |
| `send_wait` | method | [`tools/boot_wl.py:142`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/boot_wl.py#L142) | `def send_wait(self, line, timeout)` |
| `setup` | method | [`tools/boot_wl.py:154`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/boot_wl.py#L154) | `def setup(self)` |
| `snapshot` | method | [`tools/boot_wl.py:107`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/boot_wl.py#L107) | `def snapshot(self, timeout)` |
| `wait_prompt` | method | [`tools/boot_wl.py:124`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/boot_wl.py#L124) | `def wait_prompt(self)` |
| `main` | function | [`tools/check_abi_numbers.py:156`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/check_abi_numbers.py#L156) | `def main()` |
| `normalize` | function | [`tools/check_abi_numbers.py:128`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/check_abi_numbers.py#L128) | `def normalize(minios_name)` |
| `parse_abi` | function | [`tools/check_abi_numbers.py:132`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/check_abi_numbers.py#L132) | `def parse_abi(path)` |
| `parse_dispatch` | function | [`tools/check_abi_numbers.py:143`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/check_abi_numbers.py#L143) | `def parse_dispatch(path)` |
| `load_parser` | function | [`tools/check_addons.py:22`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/check_addons.py#L22) | `def load_parser()` |
| `main` | function | [`tools/check_addons.py:31`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/check_addons.py#L31) | `def main()` |
| `compute_cohesion` | function | [`tools/check_cohesion.py:31`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/check_cohesion.py#L31) | `def compute_cohesion(community_nodes, community_edges)` |
| `extract_communities` | function | [`tools/check_cohesion.py:42`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/check_cohesion.py#L42) | `def extract_communities(cpg)` |
| `load_cpg` | function | [`tools/check_cohesion.py:23`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/check_cohesion.py#L23) | `def load_cpg(path)` |
| `main` | function | [`tools/check_cohesion.py:58`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/check_cohesion.py#L58) | `def main()` |
| `count_symbols` | function | [`tools/check_complexity.py:24`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/check_complexity.py#L24) | `def count_symbols(filepath)` |
| `load_approval` | function | [`tools/check_complexity.py:46`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/check_complexity.py#L46) | `def load_approval(policy_path)` |
| `main` | function | [`tools/check_complexity.py:61`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/check_complexity.py#L61) | `def main()` |
| `Config` | class | [`tools/check_fork_stubs.py:18`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/check_fork_stubs.py#L18) | `class Config` |
| `check_stubs` | method | [`tools/check_fork_stubs.py:37`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/check_fork_stubs.py#L37) | `def check_stubs(text, cfg)` |
| `handler_body` | method | [`tools/check_fork_stubs.py:27`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/check_fork_stubs.py#L27) | `def handler_body(text, name)` |
| `main` | method | [`tools/check_fork_stubs.py:52`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/check_fork_stubs.py#L52) | `def main()` |
| `main` | function | [`tools/check_kb_sync.py:43`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/check_kb_sync.py#L43) | `def main()` |
| `regenerate_kb` | function | [`tools/check_kb_sync.py:24`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/check_kb_sync.py#L24) | `def regenerate_kb()` |
| `Config` | class | [`tools/check_mutant_anchors.py:17`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/check_mutant_anchors.py#L17) | `class Config` |
| `anchor_matches` | method | [`tools/check_mutant_anchors.py:67`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/check_mutant_anchors.py#L67) | `def anchor_matches(repo, target, expr)` |
| `bash_unquote` | method | [`tools/check_mutant_anchors.py:26`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/check_mutant_anchors.py#L26) | `def bash_unquote(expr)` |
| `main` | method | [`tools/check_mutant_anchors.py:86`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/check_mutant_anchors.py#L86) | `def main()` |
| `parse_mutations` | method | [`tools/check_mutant_anchors.py:41`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/check_mutant_anchors.py#L41) | `def parse_mutations(text)` |
| `Config` | class | [`tools/check_spin_discipline.py:23`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/check_spin_discipline.py#L23) | `class Config` |
| `check_file` | method | [`tools/check_spin_discipline.py:64`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/check_spin_discipline.py#L64) | `def check_file(path)` |
| `iter_functions` | method | [`tools/check_spin_discipline.py:38`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/check_spin_discipline.py#L38) | `def iter_functions(path)` |
| `main` | method | [`tools/check_spin_discipline.py:99`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/check_spin_discipline.py#L99) | `def main(argv)` |
| `bfs_min_hops` | function | [`tools/check_surprising.py:56`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/check_surprising.py#L56) | `def bfs_min_hops(nodes, edges, source, target_community, max_hops)` |
| `build_graph` | function | [`tools/check_surprising.py:33`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/check_surprising.py#L33) | `def build_graph(cpg)` |
| `find_surprising_connections` | function | [`tools/check_surprising.py:87`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/check_surprising.py#L87) | `def find_surprising_connections(nodes, edges, min_hops)` |
| `load_cpg` | function | [`tools/check_surprising.py:25`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/check_surprising.py#L25) | `def load_cpg(path)` |
| `main` | function | [`tools/check_surprising.py:118`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/check_surprising.py#L118) | `def main()` |
| `Config` | class | [`tools/check_syscall_sanitize.py:18`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/check_syscall_sanitize.py#L18) | `class Config` |
| `audit_body` | method | [`tools/check_syscall_sanitize.py:162`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/check_syscall_sanitize.py#L162) | `def audit_body(name, body)` |
| `audit_file` | method | [`tools/check_syscall_sanitize.py:217`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/check_syscall_sanitize.py#L217) | `def audit_file(path)` |
| `checked_names` | method | [`tools/check_syscall_sanitize.py:112`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/check_syscall_sanitize.py#L112) | `def checked_names(body)` |
| `delegated_only` | method | [`tools/check_syscall_sanitize.py:122`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/check_syscall_sanitize.py#L122) | `def delegated_only(body, alias)` |
| `main` | method | [`tools/check_syscall_sanitize.py:228`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/check_syscall_sanitize.py#L228) | `def main()` |
| `split_functions` | method | [`tools/check_syscall_sanitize.py:69`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/check_syscall_sanitize.py#L69) | `def split_functions(lines)` |
| `split_top_args` | method | [`tools/check_syscall_sanitize.py:143`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/check_syscall_sanitize.py#L143) | `def split_top_args(argtext)` |
| `ClipBridgeConfig` | class | [`tools/clip_bridge.py:30`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/clip_bridge.py#L30) | `class ClipBridgeConfig` |
| `build_plan` | method | [`tools/clip_bridge.py:59`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/clip_bridge.py#L59) | `def build_plan(text, dst, cfg)` |
| `main` | method | [`tools/clip_bridge.py:84`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/clip_bridge.py#L84) | `def main(argv)` |
| `printable_line` | method | [`tools/clip_bridge.py:52`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/clip_bridge.py#L52) | `def printable_line(line, cfg)` |
| `valid_dst` | method | [`tools/clip_bridge.py:41`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/clip_bridge.py#L41) | `def valid_dst(name, cfg)` |
| `DoomPwadConfig` | class | [`tools/doom_pwad.py:52`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/doom_pwad.py#L52) | `class DoomPwadConfig` |
| `PwadError` | class | [`tools/doom_pwad.py:161`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/doom_pwad.py#L161) | `class PwadError(Exception)` |
| `build_lumps` | method | [`tools/doom_pwad.py:516`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/doom_pwad.py#L516) | `def build_lumps(rows)` |
| `build_pwad` | method | [`tools/doom_pwad.py:597`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/doom_pwad.py#L597) | `def build_pwad(rows)` |
| `cell_class` | method | [`tools/doom_pwad.py:279`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/doom_pwad.py#L279) | `def cell_class(cell)` |
| `cell_corners` | method | [`tools/doom_pwad.py:269`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/doom_pwad.py#L269) | `def cell_corners(row, col)` |
| `check_multiple` | method | [`tools/doom_pwad.py:655`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/doom_pwad.py#L655) | `def check_multiple(name, fmt)` |
| `check_pwad` | method | [`tools/doom_pwad.py:639`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/doom_pwad.py#L639) | `def check_pwad(data)` |
| `cmd_build` | method | [`tools/doom_pwad.py:816`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/doom_pwad.py#L816) | `def cmd_build(grid_path, out_path)` |
| `cmd_check` | method | [`tools/doom_pwad.py:826`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/doom_pwad.py#L826) | `def cmd_check(path)` |
| `compile_geometry` | method | [`tools/doom_pwad.py:371`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/doom_pwad.py#L371) | `def compile_geometry(rows, exit_pos, wall_side)` |
| `compile_things` | method | [`tools/doom_pwad.py:485`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/doom_pwad.py#L485) | `def compile_things(rows)` |
| `flood_reachable` | method | [`tools/doom_pwad.py:210`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/doom_pwad.py#L210) | `def flood_reachable(rows)` |
| `grid_extents` | method | [`tools/doom_pwad.py:195`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/doom_pwad.py#L195) | `def grid_extents(rows)` |
| `is_wall` | method | [`tools/doom_pwad.py:203`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/doom_pwad.py#L203) | `def is_wall(rows, row, col)` |
| `label_regions` | method | [`tools/doom_pwad.py:291`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/doom_pwad.py#L291) | `def label_regions(rows)` |
| `main` | method | [`tools/doom_pwad.py:834`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/doom_pwad.py#L834) | `def main(argv)` |
| `pad_tex` | method | [`tools/doom_pwad.py:165`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/doom_pwad.py#L165) | `def pad_tex(raw)` |
| `parse_grid` | method | [`tools/doom_pwad.py:172`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/doom_pwad.py#L172) | `def parse_grid(text)` |
| `payload` | method | [`tools/doom_pwad.py:650`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/doom_pwad.py#L650) | `def payload(name)` |
| `read_pwad` | method | [`tools/doom_pwad.py:616`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/doom_pwad.py#L616) | `def read_pwad(data)` |
| `region_sector` | method | [`tools/doom_pwad.py:326`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/doom_pwad.py#L326) | `def region_sector(region, door_tag)` |
| `seg_angle` | method | [`tools/doom_pwad.py:506`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/doom_pwad.py#L506) | `def seg_angle(dx, dy)` |
| `validate_grid` | method | [`tools/doom_pwad.py:240`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/doom_pwad.py#L240) | `def validate_grid(rows)` |
| `vertex` | method | [`tools/doom_pwad.py:386`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/doom_pwad.py#L386) | `def vertex(x, y)` |
| `main` | function | [`tools/gdb_repro.py:27`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/gdb_repro.py#L27) | `def main()` |
| `quit_doom` | function | [`tools/gdb_repro.py:70`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/gdb_repro.py#L70) | `def quit_doom()` |
| `rs` | function | [`tools/gdb_repro.py:23`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/gdb_repro.py#L23) | `def rs(m, t)` |
| `send` | function | [`tools/gdb_repro.py:65`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/gdb_repro.py#L65) | `def send(line)` |
| `main` | function | [`tools/gen_desktop_pngs.py:75`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/gen_desktop_pngs.py#L75) | `def main()` |
| `write_atomic` | function | [`tools/gen_desktop_pngs.py:69`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/gen_desktop_pngs.py#L69) | `def write_atomic(img, path)` |
| `main` | function | [`tools/gen_icons.py:214`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/gen_icons.py#L214) | `def main()` |
| `make_chunk` | function | [`tools/gen_icons.py:209`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/gen_icons.py#L209) | `def make_chunk(chunk_type, data)` |
| `make_png` | function | [`tools/gen_icons.py:179`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/gen_icons.py#L179) | `def make_png(pixels, palette, width, height)` |
| `main` | function | [`tools/gen_zip_fixtures.py:42`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/gen_zip_fixtures.py#L42) | `def main()` |
| `write_zip` | function | [`tools/gen_zip_fixtures.py:28`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/gen_zip_fixtures.py#L28) | `def write_zip(path, entries)` |
| `SurveyConfig` | class | [`tools/kernel_feature_survey.py:18`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/kernel_feature_survey.py#L18) | `class SurveyConfig` |
| `count_params` | method | [`tools/kernel_feature_survey.py:59`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/kernel_feature_survey.py#L59) | `def count_params(params)` |
| `find_asm_constraints` | method | [`tools/kernel_feature_survey.py:49`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/kernel_feature_survey.py#L49) | `def find_asm_constraints(path, text)` |
| `find_fnptr_hits` | method | [`tools/kernel_feature_survey.py:43`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/kernel_feature_survey.py#L43) | `def find_fnptr_hits(path, text)` |
| `iter_sources` | method | [`tools/kernel_feature_survey.py:34`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/kernel_feature_survey.py#L34) | `def iter_sources(root)` |
| `main` | method | [`tools/kernel_feature_survey.py:122`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/kernel_feature_survey.py#L122) | `def main(argv)` |
| `render_text` | method | [`tools/kernel_feature_survey.py:103`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/kernel_feature_survey.py#L103) | `def render_text(findings)` |
| `survey` | method | [`tools/kernel_feature_survey.py:67`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/kernel_feature_survey.py#L67) | `def survey(root)` |
| `die` | function | [`tools/lisp_scoped.sh:9`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/lisp_scoped.sh#L9) | `` |
| `lisp_mut` | function | [`tools/lisp_scoped.sh:41`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/lisp_scoped.sh#L41) | `` |
| `mut_usage` | function | [`tools/lisp_scoped.sh:63`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/lisp_scoped.sh#L63) | `` |
| `mutant` | function | [`tools/lisp_scoped.sh:20`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/lisp_scoped.sh#L20) | `` |
| `say` | function | [`tools/lisp_scoped.sh:8`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/lisp_scoped.sh#L8) | `` |
| `usage` | function | [`tools/make_usb.sh:40`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/make_usb.sh#L40) | `` |
| `wizard` | function | [`tools/make_usb.sh:56`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/make_usb.sh#L56) | `` |
| `FS` | class | [`tools/minifs_dump.py:25`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minifs_dump.py#L25) | `class FS` |
| `__init__` | method | [`tools/minifs_dump.py:26`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minifs_dump.py#L26) | `def __init__(self, fn)` |
| `_sb` | method | [`tools/minifs_dump.py:30`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minifs_dump.py#L30) | `def _sb(self)` |
| `blk` | method | [`tools/minifs_dump.py:29`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minifs_dump.py#L29) | `def blk(self, n)` |
| `inode` | method | [`tools/minifs_dump.py:38`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minifs_dump.py#L38) | `def inode(self, i)` |
| `ls` | method | [`tools/minifs_dump.py:86`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minifs_dump.py#L86) | `def ls(self, ino, prefix)` |
| `main` | method | [`tools/minifs_dump.py:105`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minifs_dump.py#L105) | `def main()` |
| `mode_str` | function | [`tools/minifs_dump.py:16`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minifs_dump.py#L16) | `def mode_str(m)` |
| `read` | method | [`tools/minifs_dump.py:47`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minifs_dump.py#L47) | `def read(self, ino)` |
| `resolve` | method | [`tools/minifs_dump.py:67`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minifs_dump.py#L67) | `def resolve(self, path)` |
| `u16` | function | [`tools/minifs_dump.py:13`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minifs_dump.py#L13) | `def u16(d, o)` |
| `u32` | function | [`tools/minifs_dump.py:14`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minifs_dump.py#L14) | `def u32(d, o)` |
| `FSCK` | class | [`tools/minifs_fsck.py:23`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minifs_fsck.py#L23) | `class FSCK` |
| `__init__` | method | [`tools/minifs_fsck.py:24`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minifs_fsck.py#L24) | `def __init__(self, fn)` |
| `_find_base` | method | [`tools/minifs_fsck.py:31`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minifs_fsck.py#L31) | `def _find_base(self)` |
| `_sb` | method | [`tools/minifs_fsck.py:52`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minifs_fsck.py#L52) | `def _sb(self)` |
| `blk` | method | [`tools/minifs_fsck.py:49`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minifs_fsck.py#L49) | `def blk(self, n)` |
| `crc32` | function | [`tools/minifs_fsck.py:15`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minifs_fsck.py#L15) | `def crc32(data)` |
| `err` | method | [`tools/minifs_fsck.py:86`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minifs_fsck.py#L86) | `def err(self, msg)` |
| `inode` | method | [`tools/minifs_fsck.py:58`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minifs_fsck.py#L58) | `def inode(self, i)` |
| `inode_crc_ok` | method | [`tools/minifs_fsck.py:65`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minifs_fsck.py#L65) | `def inode_crc_ok(self, i)` |
| `main` | method | [`tools/minifs_fsck.py:152`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minifs_fsck.py#L152) | `def main()` |
| `mark_block` | method | [`tools/minifs_fsck.py:88`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minifs_fsck.py#L88) | `def mark_block(self, n)` |
| `read` | method | [`tools/minifs_fsck.py:71`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minifs_fsck.py#L71) | `def read(self, ino)` |
| `run` | method | [`tools/minifs_fsck.py:137`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minifs_fsck.py#L137) | `def run(self)` |
| `scan_dir` | method | [`tools/minifs_fsck.py:105`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minifs_fsck.py#L105) | `def scan_dir(self, ino)` |
| `scan_inode` | method | [`tools/minifs_fsck.py:93`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minifs_fsck.py#L93) | `def scan_inode(self, i)` |
| `u16` | function | [`tools/minifs_fsck.py:13`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minifs_fsck.py#L13) | `def u16(d, o)` |
| `u32` | function | [`tools/minifs_fsck.py:14`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minifs_fsck.py#L14) | `def u32(d, o)` |
| `FS` | class | [`tools/minifs_saves.py:85`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minifs_saves.py#L85) | `class FS` |
| `Image` | class | [`tools/minifs_saves.py:61`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minifs_saves.py#L61) | `class Image` |
| `__init__` | method | [`tools/minifs_saves.py:64`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minifs_saves.py#L64) | `def __init__(self, fn, base)` |
| `__init__` | method | [`tools/minifs_saves.py:86`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minifs_saves.py#L86) | `def __init__(self, img)` |
| `blk` | method | [`tools/minifs_saves.py:75`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minifs_saves.py#L75) | `def blk(self, n)` |
| `close` | method | [`tools/minifs_saves.py:72`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minifs_saves.py#L72) | `def close(self)` |
| `cmd_backup` | method | [`tools/minifs_saves.py:271`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minifs_saves.py#L271) | `def cmd_backup(img_path, stage)` |
| `find_partition_base` | method | [`tools/minifs_saves.py:233`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minifs_saves.py#L233) | `def find_partition_base(fn)` |
| `inode` | method | [`tools/minifs_saves.py:95`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minifs_saves.py#L95) | `def inode(self, i)` |
| `is_dir` | method | [`tools/minifs_saves.py:110`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minifs_saves.py#L110) | `def is_dir(self, st)` |
| `listdir` | method | [`tools/minifs_saves.py:146`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minifs_saves.py#L146) | `def listdir(self, ino)` |
| `main` | method | [`tools/minifs_saves.py:343`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minifs_saves.py#L343) | `def main(argv)` |
| `read_file` | method | [`tools/minifs_saves.py:113`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minifs_saves.py#L113) | `def read_file(self, ino)` |
| `read_file_dir` | method | [`tools/minifs_saves.py:165`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minifs_saves.py#L165) | `def read_file_dir(self, ino)` |
| `read_file_raw` | method | [`tools/minifs_saves.py:173`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minifs_saves.py#L173) | `def read_file_raw(self, st)` |
| `resolve` | method | [`tools/minifs_saves.py:197`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minifs_saves.py#L197) | `def resolve(self, path)` |
| `strict_name` | method | [`tools/minifs_saves.py:224`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minifs_saves.py#L224) | `def strict_name(nm)` |
| `u16` | function | [`tools/minifs_saves.py:53`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minifs_saves.py#L53) | `def u16(d, o)` |
| `u32` | function | [`tools/minifs_saves.py:57`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minifs_saves.py#L57) | `def u32(d, o)` |
| `valid_name` | method | [`tools/minifs_saves.py:216`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minifs_saves.py#L216) | `def valid_name(nm)` |
| `walk` | method | [`tools/minifs_saves.py:293`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minifs_saves.py#L293) | `def walk(dir_ino, rel)` |
| `Client` | class | [`tools/minios_cli.py:38`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minios_cli.py#L38) | `class Client` |
| `__init__` | method | [`tools/minios_cli.py:39`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minios_cli.py#L39) | `def __init__(self)` |
| `close` | method | [`tools/minios_cli.py:87`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minios_cli.py#L87) | `def close(self)` |
| `main` | method | [`tools/minios_cli.py:100`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minios_cli.py#L100) | `def main()` |
| `request` | method | [`tools/minios_cli.py:56`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minios_cli.py#L56) | `def request(self, method, params)` |
| `tool` | method | [`tools/minios_cli.py:77`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minios_cli.py#L77) | `def tool(self, name, params)` |
| `QMP` | class | [`tools/minios_gui.py:66`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minios_gui.py#L66) | `class QMP` |
| `__init__` | method | [`tools/minios_gui.py:67`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minios_gui.py#L67) | `def __init__(self, path)` |
| `_recv` | method | [`tools/minios_gui.py:83`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minios_gui.py#L83) | `def _recv(self)` |
| `cmd` | method | [`tools/minios_gui.py:79`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minios_gui.py#L79) | `def cmd(self, obj)` |
| `key` | method | [`tools/minios_gui.py:108`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minios_gui.py#L108) | `def key(self, qcode, up)` |
| `main` | method | [`tools/minios_gui.py:118`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minios_gui.py#L118) | `def main()` |
| `mouse` | method | [`tools/minios_gui.py:98`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minios_gui.py#L98) | `def mouse(self, dx, dy, click)` |
| `read_serial` | function | [`tools/minios_gui.py:50`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minios_gui.py#L50) | `def read_serial(master, timeout)` |
| `screendump` | method | [`tools/minios_gui.py:114`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minios_gui.py#L114) | `def screendump(self, path)` |
| `FrameDiff` | class | [`tools/minios_hyper.py:339`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minios_hyper.py#L339) | `class FrameDiff` |
| `GdbChannel` | class | [`tools/minios_hyper.py:152`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minios_hyper.py#L152) | `class GdbChannel` |
| `Guest` | class | [`tools/minios_hyper.py:211`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minios_hyper.py#L211) | `class Guest` |
| `HyperChecks` | class | [`tools/minios_hyper.py:409`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minios_hyper.py#L409) | `class HyperChecks` |
| `HyperConfig` | class | [`tools/minios_hyper.py:50`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minios_hyper.py#L50) | `class HyperConfig` |
| `QmpChannel` | class | [`tools/minios_hyper.py:96`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minios_hyper.py#L96) | `class QmpChannel` |
| `RspCodec` | class | [`tools/minios_hyper.py:73`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minios_hyper.py#L73) | `class RspCodec` |
| `__init__` | method | [`tools/minios_hyper.py:99`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minios_hyper.py#L99) | `def __init__(self, path)` |
| `__init__` | method | [`tools/minios_hyper.py:155`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minios_hyper.py#L155) | `def __init__(self, port)` |
| `__init__` | method | [`tools/minios_hyper.py:214`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minios_hyper.py#L214) | `def __init__(self, with_gdb)` |
| `__init__` | method | [`tools/minios_hyper.py:412`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minios_hyper.py#L412) | `def __init__(self, guest)` |
| `_cmd` | method | [`tools/minios_hyper.py:168`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minios_hyper.py#L168) | `def _cmd(self, payload)` |
| `_drain` | method | [`tools/minios_hyper.py:162`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minios_hyper.py#L162) | `def _drain(self)` |
| `_last_frames` | method | [`tools/minios_hyper.py:476`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minios_hyper.py#L476) | `def _last_frames(self)` |
| `_reader` | method | [`tools/minios_hyper.py:260`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minios_hyper.py#L260) | `def _reader(self)` |
| `_roundtrip` | method | [`tools/minios_hyper.py:109`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minios_hyper.py#L109) | `def _roundtrip(self, obj)` |
| `_ser` | method | [`tools/minios_hyper.py:248`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minios_hyper.py#L248) | `def _ser(self)` |
| `check` | method | [`tools/minios_hyper.py:495`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minios_hyper.py#L495) | `def check(ok, msg)` |
| `close` | method | [`tools/minios_hyper.py:145`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minios_hyper.py#L145) | `def close(self)` |
| `close` | method | [`tools/minios_hyper.py:204`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minios_hyper.py#L204) | `def close(self)` |
| `cont` | method | [`tools/minios_hyper.py:201`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minios_hyper.py#L201) | `def cont(self)` |
| `count_cursors` | method | [`tools/minios_hyper.py:394`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minios_hyper.py#L394) | `def count_cursors(shot_path)` |
| `cursor_positions` | method | [`tools/minios_hyper.py:356`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minios_hyper.py#L356) | `def cursor_positions(shot_path)` |
| `decode` | method | [`tools/minios_hyper.py:85`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minios_hyper.py#L85) | `def decode(frame)` |
| `dump` | method | [`tools/minios_hyper.py:308`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minios_hyper.py#L308) | `def dump(self, name)` |
| `encode` | method | [`tools/minios_hyper.py:77`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minios_hyper.py#L77) | `def encode(payload)` |
| `gdb_chan` | method | [`tools/minios_hyper.py:303`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minios_hyper.py#L303) | `def gdb_chan(self)` |
| `gfx_frames` | method | [`tools/minios_hyper.py:439`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minios_hyper.py#L439) | `def gfx_frames(self)` |
| `halt` | method | [`tools/minios_hyper.py:195`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minios_hyper.py#L195) | `def halt(self)` |
| `key` | method | [`tools/minios_hyper.py:132`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minios_hyper.py#L132) | `def key(self, qcode)` |
| `main` | method | [`tools/minios_hyper.py:591`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minios_hyper.py#L591) | `def main(argv)` |
| `mean_diff` | method | [`tools/minios_hyper.py:343`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minios_hyper.py#L343) | `def mean_diff(a_path, b_path)` |
| `moved_cursors` | method | [`tools/minios_hyper.py:399`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minios_hyper.py#L399) | `def moved_cursors(before_path, after_path)` |
| `pixel_oob` | method | [`tools/minios_hyper.py:452`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minios_hyper.py#L452) | `def pixel_oob(self)` |
| `qmp_chan` | method | [`tools/minios_hyper.py:298`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minios_hyper.py#L298) | `def qmp_chan(self)` |
| `raw` | method | [`tools/minios_hyper.py:117`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minios_hyper.py#L117) | `def raw(self, obj)` |
| `read_mem` | method | [`tools/minios_hyper.py:185`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minios_hyper.py#L185) | `def read_mem(self, addr, length)` |
| `regs` | method | [`tools/minios_hyper.py:181`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minios_hyper.py#L181) | `def regs(self)` |
| `rel` | method | [`tools/minios_hyper.py:126`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minios_hyper.py#L126) | `def rel(self, dx, dy)` |
| `repl` | method | [`tools/minios_hyper.py:561`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minios_hyper.py#L561) | `def repl(guest)` |
| `run_boot` | method | [`tools/minios_hyper.py:523`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minios_hyper.py#L523) | `def run_boot(checks, extra_shell, interactive)` |
| `run_selftest` | method | [`tools/minios_hyper.py:491`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minios_hyper.py#L491) | `def run_selftest()` |
| `screendump` | method | [`tools/minios_hyper.py:121`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minios_hyper.py#L121) | `def screendump(self, path)` |
| `send` | method | [`tools/minios_hyper.py:288`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minios_hyper.py#L288) | `def send(self, line, settle)` |
| `snapshot` | method | [`tools/minios_hyper.py:276`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minios_hyper.py#L276) | `def snapshot(self)` |
| `status` | method | [`tools/minios_hyper.py:141`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minios_hyper.py#L141) | `def status(self)` |
| `stop` | method | [`tools/minios_hyper.py:314`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minios_hyper.py#L314) | `def stop(self)` |
| `sys_trace` | method | [`tools/minios_hyper.py:465`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minios_hyper.py#L465) | `def sys_trace(self)` |
| `vga_cursor` | method | [`tools/minios_hyper.py:427`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minios_hyper.py#L427) | `def vga_cursor(self)` |
| `vga_idle` | method | [`tools/minios_hyper.py:415`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minios_hyper.py#L415) | `def vga_idle(self)` |
| `wait_for` | method | [`tools/minios_hyper.py:280`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/minios_hyper.py#L280) | `def wait_for(self, marker, timeout)` |
| `MiniFS` | class | [`tools/mkfs.minifs.py:44`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/mkfs.minifs.py#L44) | `class MiniFS` |
| `__init__` | method | [`tools/mkfs.minifs.py:45`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/mkfs.minifs.py#L45) | `def __init__(self, total_blocks)` |
| `add_dir_entry` | method | [`tools/mkfs.minifs.py:136`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/mkfs.minifs.py#L136) | `def add_dir_entry(self, dir_ino, name, child_ino, ftype)` |
| `alloc_block` | method | [`tools/mkfs.minifs.py:81`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/mkfs.minifs.py#L81) | `def alloc_block(self)` |
| `alloc_inode` | method | [`tools/mkfs.minifs.py:75`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/mkfs.minifs.py#L75) | `def alloc_inode(self)` |
| `crc16` | function | [`tools/mkfs.minifs.py:28`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/mkfs.minifs.py#L28) | `def crc16(data)` |
| `crc32` | function | [`tools/mkfs.minifs.py:36`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/mkfs.minifs.py#L36) | `def crc32(data)` |
| `create_inode` | method | [`tools/mkfs.minifs.py:95`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/mkfs.minifs.py#L95) | `def create_inode(self, mode)` |
| `create_root` | method | [`tools/mkfs.minifs.py:87`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/mkfs.minifs.py#L87) | `def create_root(self)` |
| `div_round_up` | function | [`tools/mkfs.minifs.py:25`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/mkfs.minifs.py#L25) | `def div_round_up(n, d)` |
| `inode_set_block` | method | [`tools/mkfs.minifs.py:106`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/mkfs.minifs.py#L106) | `def inode_set_block(self, ino, logblk, phys)` |
| `inode_set_size` | method | [`tools/mkfs.minifs.py:102`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/mkfs.minifs.py#L102) | `def inode_set_size(self, ino, size)` |
| `main` | method | [`tools/mkfs.minifs.py:241`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/mkfs.minifs.py#L241) | `def main()` |
| `mark_blocks_used` | method | [`tools/mkfs.minifs.py:71`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/mkfs.minifs.py#L71) | `def mark_blocks_used(self, start, count)` |
| `mark_inodes_used` | method | [`tools/mkfs.minifs.py:67`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/mkfs.minifs.py#L67) | `def mark_inodes_used(self, start, count)` |
| `pack_tree` | method | [`tools/mkfs.minifs.py:271`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/mkfs.minifs.py#L271) | `def pack_tree(parent_ino, path, rel)` |
| `roundup4` | function | [`tools/mkfs.minifs.py:22`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/mkfs.minifs.py#L22) | `def roundup4(v)` |
| `serialize` | method | [`tools/mkfs.minifs.py:197`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/mkfs.minifs.py#L197) | `def serialize(self)` |
| `write_dir` | method | [`tools/mkfs.minifs.py:191`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/mkfs.minifs.py#L191) | `def write_dir(self, parent_ino, name)` |
| `write_file` | method | [`tools/mkfs.minifs.py:174`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/mkfs.minifs.py#L174) | `def write_file(self, parent_ino, name, data)` |
| `main` | function | [`tools/mkpak1.py:29`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/mkpak1.py#L29) | `def main()` |
| `main` | function | [`tools/mkramdisk.py:48`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/mkramdisk.py#L48) | `def main()` |
| `pack_name` | function | [`tools/mkramdisk.py:38`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/mkramdisk.py#L38) | `def pack_name(path, common)` |
| `bytes_to_unicode` | function | [`tools/mkvocab.py:18`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/mkvocab.py#L18) | `def bytes_to_unicode()` |
| `main` | function | [`tools/mkvocab.py:35`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/mkvocab.py#L35) | `def main(encoder_path, vocab_path)` |
| `cleanup` | function | [`tools/mutate.sh:134`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/mutate.sh#L134) | `` |
| `find_index` | function | [`tools/mutate.sh:424`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/mutate.sh#L424) | `` |
| `record` | function | [`tools/mutate.sh:418`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/mutate.sh#L418) | `` |
| `restore_sources` | function | [`tools/mutate.sh:127`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/mutate.sh#L127) | `` |
| `usage` | function | [`tools/mutate.sh:51`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/mutate.sh#L51) | `` |
| `dump` | function | [`tools/probe_compute_vga.py:104`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/probe_compute_vga.py#L104) | `def dump(name)` |
| `main` | function | [`tools/probe_compute_vga.py:22`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/probe_compute_vga.py#L22) | `def main()` |
| `poll` | function | [`tools/probe_compute_vga.py:61`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/probe_compute_vga.py#L61) | `def poll(timeout)` |
| `qmp` | function | [`tools/probe_compute_vga.py:88`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/probe_compute_vga.py#L88) | `def qmp(obj)` |
| `rel` | function | [`tools/probe_compute_vga.py:97`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/probe_compute_vga.py#L97) | `def rel(dx, dy)` |
| `send` | function | [`tools/probe_compute_vga.py:55`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/probe_compute_vga.py#L55) | `def send(line)` |
| `grab` | function | [`tools/probe_minicraft.py:85`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/probe_minicraft.py#L85) | `def grab(pat, timeout)` |
| `main` | function | [`tools/probe_minicraft.py:34`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/probe_minicraft.py#L34) | `def main()` |
| `poll` | function | [`tools/probe_minicraft.py:74`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/probe_minicraft.py#L74) | `def poll(timeout)` |
| `pos` | function | [`tools/probe_minicraft.py:154`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/probe_minicraft.py#L154) | `def pos(tag)` |
| `qkey` | function | [`tools/probe_minicraft.py:143`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/probe_minicraft.py#L143) | `def qkey(qcode, down)` |
| `send` | function | [`tools/probe_minicraft.py:68`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/probe_minicraft.py#L68) | `def send(line)` |
| `connect` | function | [`tools/qga_client.py:57`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/qga_client.py#L57) | `def connect(path)` |
| `main` | function | [`tools/qga_client.py:74`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/qga_client.py#L74) | `def main(argv)` |
| `read_reply` | function | [`tools/qga_client.py:41`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/qga_client.py#L41) | `def read_reply(sock, timeout)` |
| `send_command` | function | [`tools/qga_client.py:33`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/qga_client.py#L33) | `def send_command(sock, cmd, args)` |
| `check` | function | [`tools/qga_test.sh:31`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/qga_test.sh#L31) | `` |
| `cleanup` | function | [`tools/qga_test.sh:25`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/qga_test.sh#L25) | `` |
| `expect_in` | function | [`tools/qga_test.sh:43`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/qga_test.sh#L43) | `` |
| `QMP` | class | [`tools/repro_gui.py:46`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/repro_gui.py#L46) | `class QMP` |
| `__init__` | method | [`tools/repro_gui.py:47`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/repro_gui.py#L47) | `def __init__(self, path)` |
| `_recv` | method | [`tools/repro_gui.py:63`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/repro_gui.py#L63) | `def _recv(self)` |
| `cmd` | method | [`tools/repro_gui.py:59`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/repro_gui.py#L59) | `def cmd(self, obj)` |
| `key` | method | [`tools/repro_gui.py:87`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/repro_gui.py#L87) | `def key(self, qcode, down)` |
| `main` | method | [`tools/repro_gui.py:92`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/repro_gui.py#L92) | `def main()` |
| `mouse` | method | [`tools/repro_gui.py:78`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/repro_gui.py#L78) | `def mouse(self, dx, dy, left)` |
| `mouse_state` | method | [`tools/repro_gui.py:118`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/repro_gui.py#L118) | `def mouse_state()` |
| `read_serial` | function | [`tools/repro_gui.py:30`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/repro_gui.py#L30) | `def read_serial(master, timeout)` |
| `send` | method | [`tools/repro_gui.py:113`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/repro_gui.py#L113) | `def send(line)` |
| `cleanup_stale_qemu` | function | [`tools/test_bdd.sh:43`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_bdd.sh#L43) | `` |
| `expect` | function | [`tools/test_bdd.sh:97`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_bdd.sh#L97) | `` |
| `expect_count` | function | [`tools/test_bdd.sh:119`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_bdd.sh#L119) | `` |
| `http_fixture_start` | function | [`tools/test_bdd.sh:1292`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_bdd.sh#L1292) | `` |
| `http_fixture_stop` | function | [`tools/test_bdd.sh:1299`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_bdd.sh#L1299) | `` |
| `http_server_start` | function | [`tools/test_bdd.sh:1280`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_bdd.sh#L1280) | `` |
| `http_server_stop` | function | [`tools/test_bdd.sh:1287`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_bdd.sh#L1287) | `` |
| `refute` | function | [`tools/test_bdd.sh:142`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_bdd.sh#L142) | `` |
| `scenario` | function | [`tools/test_bdd.sh:54`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_bdd.sh#L54) | `` |
| `scenario_smp` | function | [`tools/test_bdd.sh:74`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_bdd.sh#L74) | `` |
| `scenario_uefi` | function | [`tools/test_bdd.sh:167`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_bdd.sh#L167) | `` |
| `should_run` | function | [`tools/test_bdd.sh:35`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_bdd.sh#L35) | `` |
| `AlignConfig` | class | [`tools/test_call_align.py:24`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_call_align.py#L24) | `class AlignConfig` |
| `find_minigcc` | method | [`tools/test_call_align.py:59`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_call_align.py#L59) | `def find_minigcc(explicit)` |
| `main` | method | [`tools/test_call_align.py:79`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_call_align.py#L79) | `def main(argv)` |
| `run` | method | [`tools/test_call_align.py:74`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_call_align.py#L74) | `def run(argv)` |
| `Guest` | class | [`tools/test_gui_fashion.py:45`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_fashion.py#L45) | `class Guest` |
| `__init__` | method | [`tools/test_gui_fashion.py:46`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_fashion.py#L46) | `def __init__(self)` |
| `_qmp` | method | [`tools/test_gui_fashion.py:141`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_fashion.py#L141) | `def _qmp(self, obj)` |
| `_reader` | method | [`tools/test_gui_fashion.py:82`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_fashion.py#L82) | `def _reader(self)` |
| `_ser` | method | [`tools/test_gui_fashion.py:70`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_fashion.py#L70) | `def _ser(self)` |
| `count_arrows` | method | [`tools/test_gui_fashion.py:206`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_fashion.py#L206) | `def count_arrows(shot_path)` |
| `dump` | method | [`tools/test_gui_fashion.py:168`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_fashion.py#L168) | `def dump(self, name)` |
| `key` | method | [`tools/test_gui_fashion.py:149`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_fashion.py#L149) | `def key(self, qcode, down, up)` |
| `main` | method | [`tools/test_gui_fashion.py:239`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_fashion.py#L239) | `def main()` |
| `meandiff` | method | [`tools/test_gui_fashion.py:190`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_fashion.py#L190) | `def meandiff(a_path, b_path)` |
| `note` | function | [`tools/test_gui_fashion.py:39`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_fashion.py#L39) | `def note(ok, msg)` |
| `qmp_cmd` | method | [`tools/test_gui_fashion.py:128`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_fashion.py#L128) | `def qmp_cmd(self, obj)` |
| `rel` | method | [`tools/test_gui_fashion.py:161`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_fashion.py#L161) | `def rel(self, dx, dy)` |
| `send` | method | [`tools/test_gui_fashion.py:118`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_fashion.py#L118) | `def send(self, line, settle)` |
| `snapshot` | method | [`tools/test_gui_fashion.py:98`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_fashion.py#L98) | `def snapshot(self)` |
| `stop` | method | [`tools/test_gui_fashion.py:175`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_fashion.py#L175) | `def stop(self)` |
| `wait_for` | method | [`tools/test_gui_fashion.py:110`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_fashion.py#L110) | `def wait_for(self, marker, timeout)` |
| `wait_prompt` | method | [`tools/test_gui_fashion.py:102`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_fashion.py#L102) | `def wait_prompt(self, timeout)` |
| `Config` | class | [`tools/test_gui_freedom.py:36`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_freedom.py#L36) | `class Config` |
| `Guest` | class | [`tools/test_gui_freedom.py:73`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_freedom.py#L73) | `class Guest` |
| `__init__` | method | [`tools/test_gui_freedom.py:76`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_freedom.py#L76) | `def __init__(self, work)` |
| `_connect` | method | [`tools/test_gui_freedom.py:100`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_freedom.py#L100) | `def _connect(self, path)` |
| `_qmp` | method | [`tools/test_gui_freedom.py:155`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_freedom.py#L155) | `def _qmp(self, obj)` |
| `_reader` | method | [`tools/test_gui_freedom.py:114`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_freedom.py#L114) | `def _reader(self)` |
| `_serial` | method | [`tools/test_gui_freedom.py:109`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_freedom.py#L109) | `def _serial(self)` |
| `button` | method | [`tools/test_gui_freedom.py:182`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_freedom.py#L182) | `def button(self, down)` |
| `chord` | method | [`tools/test_gui_freedom.py:174`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_freedom.py#L174) | `def chord(self, mod, qcode)` |
| `content_origin` | method | [`tools/test_gui_freedom.py:221`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_freedom.py#L221) | `def content_origin(listing)` |
| `dump` | method | [`tools/test_gui_freedom.py:188`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_freedom.py#L188) | `def dump(self, name)` |
| `keys` | method | [`tools/test_gui_freedom.py:163`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_freedom.py#L163) | `def keys(self, events)` |
| `main` | method | [`tools/test_gui_freedom.py:247`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_freedom.py#L247) | `def main()` |
| `move_to` | method | [`tools/test_gui_freedom.py:235`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_freedom.py#L235) | `def move_to(g, frame_size, target)` |
| `note` | method | [`tools/test_gui_freedom.py:66`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_freedom.py#L66) | `def note(ok, msg)` |
| `qmp_cmd` | method | [`tools/test_gui_freedom.py:148`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_freedom.py#L148) | `def qmp_cmd(self, obj)` |
| `region_diff` | method | [`tools/test_gui_freedom.py:213`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_freedom.py#L213) | `def region_diff(a_path, b_path, box)` |
| `rel` | method | [`tools/test_gui_freedom.py:177`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_freedom.py#L177) | `def rel(self, dx, dy)` |
| `screen_box` | method | [`tools/test_gui_freedom.py:230`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_freedom.py#L230) | `def screen_box(origin, box)` |
| `send` | method | [`tools/test_gui_freedom.py:137`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_freedom.py#L137) | `def send(self, line, settle)` |
| `snapshot` | method | [`tools/test_gui_freedom.py:125`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_freedom.py#L125) | `def snapshot(self)` |
| `stop` | method | [`tools/test_gui_freedom.py:194`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_freedom.py#L194) | `def stop(self)` |
| `tap` | method | [`tools/test_gui_freedom.py:171`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_freedom.py#L171) | `def tap(self, qcode)` |
| `wait_for` | method | [`tools/test_gui_freedom.py:129`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_freedom.py#L129) | `def wait_for(self, text, timeout)` |
| `Config` | class | [`tools/test_gui_gfxview.py:39`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_gfxview.py#L39) | `class Config` |
| `dark_share` | method | [`tools/test_gui_gfxview.py:84`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_gfxview.py#L84) | `def dark_share(img, box)` |
| `gfx_row` | method | [`tools/test_gui_gfxview.py:72`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_gfxview.py#L72) | `def gfx_row(g)` |
| `last_line` | method | [`tools/test_gui_gfxview.py:62`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_gfxview.py#L62) | `def last_line(g, prefix)` |
| `main` | method | [`tools/test_gui_gfxview.py:109`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_gfxview.py#L109) | `def main()` |
| `note` | method | [`tools/test_gui_gfxview.py:55`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_gfxview.py#L55) | `def note(ok, msg)` |
| `wait_frames` | method | [`tools/test_gui_gfxview.py:94`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_gfxview.py#L94) | `def wait_frames(g, want)` |
| `Guest` | class | [`tools/test_gui_icon_cwd.py:42`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_icon_cwd.py#L42) | `class Guest` |
| `__init__` | method | [`tools/test_gui_icon_cwd.py:43`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_icon_cwd.py#L43) | `def __init__(self)` |
| `_qmp` | method | [`tools/test_gui_icon_cwd.py:130`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_icon_cwd.py#L130) | `def _qmp(self, obj)` |
| `_reader` | method | [`tools/test_gui_icon_cwd.py:79`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_icon_cwd.py#L79) | `def _reader(self)` |
| `_ser` | method | [`tools/test_gui_icon_cwd.py:67`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_icon_cwd.py#L67) | `def _ser(self)` |
| `click` | method | [`tools/test_gui_icon_cwd.py:145`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_icon_cwd.py#L145) | `def click(self)` |
| `dump` | method | [`tools/test_gui_icon_cwd.py:155`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_icon_cwd.py#L155) | `def dump(self, name)` |
| `find_icon` | method | [`tools/test_gui_icon_cwd.py:180`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_icon_cwd.py#L180) | `def find_icon(shot_path, icon_path)` |
| `main` | method | [`tools/test_gui_icon_cwd.py:228`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_icon_cwd.py#L228) | `def main()` |
| `note` | function | [`tools/test_gui_icon_cwd.py:36`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_icon_cwd.py#L36) | `def note(ok, msg)` |
| `qmp_cmd` | method | [`tools/test_gui_icon_cwd.py:117`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_icon_cwd.py#L117) | `def qmp_cmd(self, obj)` |
| `rel` | method | [`tools/test_gui_icon_cwd.py:138`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_icon_cwd.py#L138) | `def rel(self, dx, dy)` |
| `send` | method | [`tools/test_gui_icon_cwd.py:107`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_icon_cwd.py#L107) | `def send(self, line, settle)` |
| `snapshot` | method | [`tools/test_gui_icon_cwd.py:95`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_icon_cwd.py#L95) | `def snapshot(self)` |
| `stop` | method | [`tools/test_gui_icon_cwd.py:162`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_icon_cwd.py#L162) | `def stop(self)` |
| `wait_prompt` | method | [`tools/test_gui_icon_cwd.py:99`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_icon_cwd.py#L99) | `def wait_prompt(self, timeout)` |
| `walk` | method | [`tools/test_gui_icon_cwd.py:213`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_icon_cwd.py#L213) | `def walk(g, tx, ty, fw, fh)` |
| `main` | function | [`tools/test_gui_menu.py:20`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_menu.py#L20) | `def main()` |
| `Guest` | class | [`tools/test_gui_wm.py:46`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_wm.py#L46) | `class Guest` |
| `__init__` | method | [`tools/test_gui_wm.py:47`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_wm.py#L47) | `def __init__(self)` |
| `_qmp` | method | [`tools/test_gui_wm.py:143`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_wm.py#L143) | `def _qmp(self, obj)` |
| `_reader` | method | [`tools/test_gui_wm.py:87`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_wm.py#L87) | `def _reader(self)` |
| `_ser` | method | [`tools/test_gui_wm.py:75`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_wm.py#L75) | `def _ser(self)` |
| `btn` | method | [`tools/test_gui_wm.py:170`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_wm.py#L170) | `def btn(self, down)` |
| `dump` | method | [`tools/test_gui_wm.py:176`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_wm.py#L176) | `def dump(self, name)` |
| `key` | method | [`tools/test_gui_wm.py:151`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_wm.py#L151) | `def key(self, qcode, down, up)` |
| `main` | method | [`tools/test_gui_wm.py:214`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_wm.py#L214) | `def main()` |
| `meandiff` | method | [`tools/test_gui_wm.py:204`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_wm.py#L204) | `def meandiff(a_path, b_path)` |
| `note` | function | [`tools/test_gui_wm.py:40`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_wm.py#L40) | `def note(ok, msg)` |
| `qmp_cmd` | method | [`tools/test_gui_wm.py:130`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_wm.py#L130) | `def qmp_cmd(self, obj)` |
| `rel` | method | [`tools/test_gui_wm.py:163`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_wm.py#L163) | `def rel(self, dx, dy)` |
| `send` | method | [`tools/test_gui_wm.py:115`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_wm.py#L115) | `def send(self, line, settle)` |
| `snapshot` | method | [`tools/test_gui_wm.py:103`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_wm.py#L103) | `def snapshot(self)` |
| `stop` | method | [`tools/test_gui_wm.py:183`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_wm.py#L183) | `def stop(self)` |
| `wait_prompt` | method | [`tools/test_gui_wm.py:107`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_wm.py#L107) | `def wait_prompt(self, timeout)` |
| `main` | function | [`tools/test_gui_zoom.py:22`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_gui_zoom.py#L22) | `def main()` |
| `Handler` | class | [`tools/test_http_server.py:21`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_http_server.py#L21) | `class Handler(BaseHTTPRequestHandler)` |
| `do_GET` | method | [`tools/test_http_server.py:24`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_http_server.py#L24) | `def do_GET(self)` |
| `log_message` | method | [`tools/test_http_server.py:114`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_http_server.py#L114) | `def log_message(self, fmt)` |
| `LispConfig` | class | [`tools/test_lisp.py:28`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_lisp.py#L28) | `class LispConfig` |
| `LispTest` | class | [`tools/test_lisp.py:37`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_lisp.py#L37) | `class LispTest` |
| `__init__` | method | [`tools/test_lisp.py:40`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_lisp.py#L40) | `def __init__(self, binary, suite)` |
| `build_binary` | method | [`tools/test_lisp.py:308`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_lisp.py#L308) | `def build_binary(source, output)` |
| `check` | method | [`tools/test_lisp.py:47`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_lisp.py#L47) | `def check(self, name, actual, expected)` |
| `check_cli` | method | [`tools/test_lisp.py:142`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_lisp.py#L142) | `def check_cli(self)` |
| `check_error` | method | [`tools/test_lisp.py:70`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_lisp.py#L70) | `def check_error(self, name, code, fragment)` |
| `check_eval` | method | [`tools/test_lisp.py:65`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_lisp.py#L65) | `def check_eval(self, name, code, stdout)` |
| `check_exit_code` | method | [`tools/test_lisp.py:135`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/tools/test_lisp.py#L135) | `def check_exit_code(self)` |

Next: [SYMBOLS_p25.md](Agent-SYMBOLS_p25)
