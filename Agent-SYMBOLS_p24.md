# Symbols (page 24 of 29)
Previous: [SYMBOLS_p23.md](Agent-SYMBOLS_p23)

| Symbol | Kind | File:Line | Signature |
|--------|------|-----------|-----------|
| `audio_get_volume` | function | [`progs/src/audio.c:56`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/audio.c#L56) | `unsigned audio_get_volume(void)` |
| `audio_init` | function | [`progs/src/audio.c:27`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/audio.c#L27) | `int audio_init(void)` |
| `audio_pcm_close` | function | [`progs/src/audio.c:48`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/audio.c#L48) | `void audio_pcm_close(void)` |
| `audio_pcm_open` | function | [`progs/src/audio.c:35`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/audio.c#L35) | `int audio_pcm_open(unsigned rate, unsigned channels, unsigned format)` |
| `audio_pcm_pump` | function | [`progs/src/audio.c:44`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/audio.c#L44) | `void audio_pcm_pump(void)` |
| `audio_pcm_submit` | function | [`progs/src/audio.c:40`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/audio.c#L40) | `int audio_pcm_submit(const void *buf, unsigned len)` |
| `audio_sb16_present` | function | [`progs/src/audio.c:60`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/audio.c#L60) | `int audio_sb16_present(void)` |
| `audio_set_volume` | function | [`progs/src/audio.c:52`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/audio.c#L52) | `void audio_set_volume(unsigned volume)` |
| `audio_stream_close` | function | [`progs/src/audio.c:68`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/audio.c#L68) | `void audio_stream_close(int id)` |
| `audio_stream_open` | function | [`progs/src/audio.c:64`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/audio.c#L64) | `int audio_stream_open(void)` |
| `audio_stream_submit` | function | [`progs/src/audio.c:72`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/audio.c#L72) | `int audio_stream_submit(int id, const void *buf, unsigned len)` |
| `audio_stream_volume` | function | [`progs/src/audio.c:76`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/audio.c#L76) | `void audio_stream_volume(int id, unsigned char vol)` |
| `audio_tone` | function | [`progs/src/audio.c:31`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/audio.c#L31) | `void audio_tone(unsigned freq)` |
| `syscall0` | function | [`progs/src/audio.c:21`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/audio.c#L21) | `static long syscall0(long n)` |
| `syscall1` | function | [`progs/src/audio.c:3`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/audio.c#L3) | `static long syscall1(long n, long a1)` |
| `syscall2` | function | [`progs/src/audio.c:9`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/audio.c#L9) | `static long syscall2(long n, long a1, long a2)` |
| `syscall3` | function | [`progs/src/audio.c:15`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/audio.c#L15) | `static long syscall3(long n, long a1, long a2, long a3)` |
| `bn_exit` | function | [`progs/src/burn.c:31`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/burn.c#L31) | `static void bn_exit(long code)` |
| `bn_fail` | function | [`progs/src/burn.c:48`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/burn.c#L48) | `static void bn_fail(void)` |
| `bn_mmap` | function | [`progs/src/burn.c:14`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/burn.c#L14) | `static long bn_mmap(unsigned long len)` |
| `bn_putu` | function | [`progs/src/burn.c:36`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/burn.c#L36) | `static void bn_putu(unsigned long v)` |
| `bn_sc` | function | [`progs/src/burn.c:6`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/burn.c#L6) | `static long bn_sc(long n, long a1, long a2, long a3)` |
| `bn_write` | function | [`progs/src/burn.c:27`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/burn.c#L27) | `static void bn_write(const char *s, unsigned long len)` |
| `lmain` | function | [`progs/src/burn.c:53`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/burn.c#L53) | `int lmain(void)` |
| `CP_BUF_SIZE` | macro | [`progs/src/cp.c:7`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/cp.c#L7) | `#define CP_BUF_SIZE` |
| `CP_EXIT_FAIL` | macro | [`progs/src/cp.c:8`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/cp.c#L8) | `#define CP_EXIT_FAIL` |
| `fclose` | function | [`progs/src/cp.c:3`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/cp.c#L3) | `int fclose();` |
| `fopen` | function | [`progs/src/cp.c:2`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/cp.c#L2) | `void *fopen();` |
| `fread` | function | [`progs/src/cp.c:4`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/cp.c#L4) | `int fread();` |
| `fwrite` | function | [`progs/src/cp.c:5`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/cp.c#L5) | `int fwrite();` |
| `main` | function | [`progs/src/cp.c:10`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/cp.c#L10) | `int main(int argc, char **argv)` |
| `printf` | function | [`progs/src/cp.c:1`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/cp.c#L1) | `int printf();` |
| `_start` | function | [`progs/src/cpl.c:16`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/cpl.c#L16) | `void _start(void)` |
| `exit_now` | function | [`progs/src/cpl.c:12`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/cpl.c#L12) | `static void exit_now(long code)` |
| `read_cpl` | function | [`progs/src/cpl.c:6`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/cpl.c#L6) | `static long read_cpl(void)` |
| `main` | function | [`progs/src/cvmfmt.c:19`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/cvmfmt.c#L19) | `int main(void)` |
| `ex_exit` | function | [`progs/src/execho.c:24`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/execho.c#L24) | `static void ex_exit(long code)` |
| `ex_fail` | function | [`progs/src/execho.c:29`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/execho.c#L29) | `static void ex_fail(int step)` |
| `ex_write` | function | [`progs/src/execho.c:20`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/execho.c#L20) | `static void ex_write(const char *s, unsigned long len)` |
| `lmain` | function | [`progs/src/execho.c:37`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/execho.c#L37) | `int lmain(void)` |
| `path` | function | [`progs/src/execho.c:7`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/execho.c#L7) | `* execs a ghost path (must fail -2, exits 42). The parent checks  * both wait4 results with Linux...` |
| `program` | function | [`progs/src/execho.c:5`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/execho.c#L5) | `* * Proves the UNIX process composition the kernel lacked: a child * produced by fork replaces its image with execve...` |
| `et_exit` | function | [`progs/src/execthr.c:19`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/execthr.c#L19) | `static void et_exit(long code)` |
| `et_sc` | function | [`progs/src/execthr.c:11`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/execthr.c#L11) | `static long et_sc(long n, long a1, long a2, long a3)` |
| `et_thread` | function | [`progs/src/execthr.c:27`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/execthr.c#L27) | `static void et_thread(void)` |
| `lmain` | function | [`progs/src/execthr.c:33`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/execthr.c#L33) | `int lmain(void)` |
| `fib` | function | [`progs/src/fib.c:1`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/fib.c#L1) | `int fib(int n)` |
| `main` | function | [`progs/src/fib.c:6`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/fib.c#L6) | `int main(void)` |
| `SYS_close` | macro | [`progs/src/forktest.c:32`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/forktest.c#L32) | `#define SYS_close` |
| `SYS_exit` | macro | [`progs/src/forktest.c:36`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/forktest.c#L36) | `#define SYS_exit` |
| `SYS_fork` | macro | [`progs/src/forktest.c:35`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/forktest.c#L35) | `#define SYS_fork` |
| `SYS_pipe` | macro | [`progs/src/forktest.c:33`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/forktest.c#L33) | `#define SYS_pipe` |
| `SYS_read` | macro | [`progs/src/forktest.c:30`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/forktest.c#L30) | `#define SYS_read` |
| `SYS_wait4` | macro | [`progs/src/forktest.c:37`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/forktest.c#L37) | `#define SYS_wait4` |
| `SYS_write` | macro | [`progs/src/forktest.c:31`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/forktest.c#L31) | `#define SYS_write` |
| `SYS_yield` | macro | [`progs/src/forktest.c:34`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/forktest.c#L34) | `#define SYS_yield` |
| `_start` | function | [`progs/src/forktest.c:56`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/forktest.c#L56) | `void _start(void)` |
| `fx_exit` | function | [`progs/src/forktest.c:51`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/forktest.c#L51) | `static void fx_exit(long code)` |
| `fx_strlen` | function | [`progs/src/forktest.c:41`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/forktest.c#L41) | `static unsigned long fx_strlen(const char *s)` |
| `fx_syscall6` | function | [`progs/src/forktest.c:17`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/forktest.c#L17) | `static long fx_syscall6(long n, long a1, long a2, long a3, long a4, long a5, long a6)` |
| `fx_write` | function | [`progs/src/forktest.c:47`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/forktest.c#L47) | `static void fx_write(const char *s)` |
| `this` | function | [`progs/src/forktest.c:115`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/forktest.c#L115) | `* this (and the child's closes must survive below). */ fx_syscall6(SYS_close, pfd[1], 0, 0, 0, 0, 0);` |
| `FP_ITERS` | macro | [`progs/src/fptest.c:38`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/fptest.c#L38) | `#define FP_ITERS` |
| `fp_slot_t` | struct | [`progs/src/fptest.c:56`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/fptest.c#L56) | `` |
| `gettid` | function | [`progs/src/fptest.c:21`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/fptest.c#L21) | `* * The same run smokes gettid (Phase 0.4: the two workers must observe * distinct tids, never the constant 1) and...` |
| `main` | function | [`progs/src/fptest.c:148`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/fptest.c#L148) | `int main(void)` |
| `raw_getrandom` | function | [`progs/src/fptest.c:52`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/fptest.c#L52) | `static long raw_getrandom(void *buf, unsigned long n)` |
| `raw_gettid` | function | [`progs/src/fptest.c:48`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/fptest.c#L48) | `static long raw_gettid(void)` |
| `read_mxcsr` | function | [`progs/src/fptest.c:42`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/fptest.c#L42) | `static unsigned int read_mxcsr(void)` |
| `stack_align_canary` | function | [`progs/src/fptest.c:78`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/fptest.c#L78) | `static void stack_align_canary(void)` |
| `worker` | function | [`progs/src/fptest.c:84`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/fptest.c#L84) | `static void *worker(void *p)` |
| `FREEDOM_ATTR_MAX` | macro | [`progs/src/freedom.c:81`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L81) | `#define FREEDOM_ATTR_MAX` |
| `FREEDOM_BUF` | macro | [`progs/src/freedom.c:76`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L76) | `#define FREEDOM_BUF` |
| `FREEDOM_CHUNK_MAX` | macro | [`progs/src/freedom.c:77`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L77) | `#define FREEDOM_CHUNK_MAX` |
| `FREEDOM_CSS_BUF` | macro | [`progs/src/freedom.c:79`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L79) | `#define FREEDOM_CSS_BUF` |
| `FREEDOM_CSS_MAX` | macro | [`progs/src/freedom.c:78`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L78) | `#define FREEDOM_CSS_MAX` |
| `FREEDOM_DOM_BUF` | macro | [`progs/src/freedom.c:80`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L80) | `#define FREEDOM_DOM_BUF` |
| `FREEDOM_HDR_MAX` | macro | [`progs/src/freedom.c:75`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L75) | `#define FREEDOM_HDR_MAX` |
| `FREEDOM_HOPS_MAX` | macro | [`progs/src/freedom.c:74`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L74) | `#define FREEDOM_HOPS_MAX` |
| `FREEDOM_LINE_MAX` | macro | [`progs/src/freedom.c:82`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L82) | `#define FREEDOM_LINE_MAX` |
| `append` | function | [`progs/src/freedom.c:166`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L166) | `static int append(char *dst, int pos, char *src, int cap)` |
| `atoi` | function | [`progs/src/freedom.c:151`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L151) | `static int atoi(char *s)` |
| `body_byte` | function | [`progs/src/freedom.c:631`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L631) | `static void body_byte(int c)` |
| `ci_eq` | function | [`progs/src/freedom.c:193`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L193) | `static int ci_eq(char *a, char *b)` |
| `ci_index` | function | [`progs/src/freedom.c:203`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L203) | `static int ci_index(char *s, char *needle)` |
| `ci_lower` | function | [`progs/src/freedom.c:176`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L176) | `static int ci_lower(int c)` |
| `ci_starts` | function | [`progs/src/freedom.c:182`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L182) | `static int ci_starts(char *s, char *pre)` |
| `classify_tag` | function | [`progs/src/freedom.c:546`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L546) | `static void classify_tag(void)` |
| `close` | function | [`progs/src/freedom.c:56`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L56) | `int close(int fd);` |
| `connect` | function | [`progs/src/freedom.c:53`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L53) | `int connect(int fd, void *addr, int addrlen);` |
| `css_append` | function | [`progs/src/freedom.c:483`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L483) | `static void css_append(char *s, int n)` |
| `css_line` | function | [`progs/src/freedom.c:489`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L489) | `static void css_line(char *s)` |
| `curlfree` | function | [`progs/src/freedom.c:4`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L4) | `* spirit of curlfree (http.c + htmlfilter.c): a bounded header phase, * Content-Length or EOF body reading...` |
| `dom_append` | function | [`progs/src/freedom.c:494`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L494) | `static void dom_append(char *s, int n)` |
| `dom_nl` | function | [`progs/src/freedom.c:504`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L504) | `static void dom_nl(void)` |
| `dom_space` | function | [`progs/src/freedom.c:500`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L500) | `static void dom_space(void)` |
| `fetch` | function | [`progs/src/freedom.c:860`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L860) | `static int fetch(char *host, char *path, int port)` |
| `fetch_css` | function | [`progs/src/freedom.c:1031`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L1031) | `static void fetch_css(char *host, char *path)` |
| `has_scheme` | function | [`progs/src/freedom.c:226`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L226) | `static int has_scheme(char *s)` |
| `head_line` | function | [`progs/src/freedom.c:796`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L796) | `static void head_line(char *line)` |
| `is_void_tag` | function | [`progs/src/freedom.c:534`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L534) | `static int is_void_tag(void)` |
| `looks_like_url` | function | [`progs/src/freedom.c:212`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L212) | `static int looks_like_url(char *s)` |
| `main` | function | [`progs/src/freedom.c:1129`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L1129) | `int main(int argc, char **argv)` |
| `make_search` | function | [`progs/src/freedom.c:242`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L242) | `static void make_search(char *out, char *query, int cap)` |
| `memcpy` | function | [`progs/src/freedom.c:69`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L69) | `int memcpy(char *dst, char *src, int n);` |
| `memset` | function | [`progs/src/freedom.c:70`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L70) | `int memset(char *dst, int c, int n);` |
| `net_dns_resolve` | function | [`progs/src/freedom.c:41`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L41) | `int net_dns_resolve(const char *host);` |
| `parse_head` | function | [`progs/src/freedom.c:821`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L821) | `static void parse_head(void)` |
| `print_css_dump` | function | [`progs/src/freedom.c:1113`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L1113) | `static void print_css_dump(void)` |
| `print_dom_dump` | function | [`progs/src/freedom.c:1122`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L1122) | `static void print_dom_dump(void)` |
| `printf` | function | [`progs/src/freedom.c:63`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L63) | `int printf(char *fmt, ...);` |
| `put_text` | function | [`progs/src/freedom.c:427`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L427) | `static void put_text(int c)` |
| `put_utf` | function | [`progs/src/freedom.c:377`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L377) | `static void put_utf(int c)` |
| `put_ws` | function | [`progs/src/freedom.c:366`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L366) | `static void put_ws(void)` |
| `putchar` | function | [`progs/src/freedom.c:71`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L71) | `int putchar(int c);` |
| `puts` | function | [`progs/src/freedom.c:64`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L64) | `int puts(char *s);` |
| `record_attr` | function | [`progs/src/freedom.c:509`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L509) | `static void record_attr(void)` |
| `recv_body` | function | [`progs/src/freedom.c:843`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L843) | `static int recv_body(int fd, char *buf, int len)` |
| `recvfrom` | function | [`progs/src/freedom.c:55`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L55) | `int recvfrom(int fd, char *buf, int len, int flags, void *from, int *fromlen);` |
| `resolve_redirect` | function | [`progs/src/freedom.c:313`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L313) | `static int resolve_redirect(void)` |
| `send_all` | function | [`progs/src/freedom.c:849`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L849) | `static int send_all(int fd, char *buf, int len)` |
| `sendto` | function | [`progs/src/freedom.c:54`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L54) | `int sendto(int fd, char *buf, int len, int flags, void *to, int tolen);` |
| `socket` | function | [`progs/src/freedom.c:52`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L52) | `int socket(int domain, int type, int proto);` |
| `split_url` | function | [`progs/src/freedom.c:266`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L266) | `static int split_url(char *url)` |
| `strchr` | function | [`progs/src/freedom.c:66`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L66) | `char *strchr(char *s, int c);` |
| `strcmp` | function | [`progs/src/freedom.c:67`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L67) | `int strcmp(char *a, char *b);` |
| `strlen` | function | [`progs/src/freedom.c:65`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L65) | `int strlen(char *s);` |
| `strncmp` | function | [`progs/src/freedom.c:68`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L68) | `int strncmp(char *a, char *b, int n);` |
| `tls_close` | function | [`progs/src/freedom.c:58`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L58) | `static int tls_close(int fd)` |
| `tls_handshake` | function | [`progs/src/freedom.c:42`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L42) | `int tls_handshake(int fd, char *host);` |
| `tls_recv` | function | [`progs/src/freedom.c:44`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L44) | `int tls_recv(int fd, char *buf, int len);` |
| `tls_send` | function | [`progs/src/freedom.c:43`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom.c#L43) | `int tls_send(int fd, char *buf, int len);` |
| `FreedomWlConfig` | struct | [`progs/src/freedom_wl.c:76`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L76) | `` |
| `WL_BODY_CAP` | macro | [`progs/src/freedom_wl.c:54`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L54) | `#define WL_BODY_CAP` |
| `WL_COLS` | macro | [`progs/src/freedom_wl.c:49`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L49) | `#define WL_COLS` |
| `WL_ENT_MAX` | macro | [`progs/src/freedom_wl.c:65`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L65) | `#define WL_ENT_MAX` |
| `WL_FONT_H` | macro | [`progs/src/freedom_wl.c:63`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L63) | `#define WL_FONT_H` |
| `WL_FONT_W` | macro | [`progs/src/freedom_wl.c:62`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L62) | `#define WL_FONT_W` |
| `WL_HDR_MAX` | macro | [`progs/src/freedom_wl.c:55`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L55) | `#define WL_HDR_MAX` |
| `WL_HOPS_MAX` | macro | [`progs/src/freedom_wl.c:61`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L61) | `#define WL_HOPS_MAX` |
| `WL_HOST_MAX` | macro | [`progs/src/freedom_wl.c:58`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L58) | `#define WL_HOST_MAX` |
| `WL_LINES_MAX` | macro | [`progs/src/freedom_wl.c:52`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L52) | `#define WL_LINES_MAX` |
| `WL_LINE_LEN` | macro | [`progs/src/freedom_wl.c:53`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L53) | `#define WL_LINE_LEN` |
| `WL_NET_BUF` | macro | [`progs/src/freedom_wl.c:56`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L56) | `#define WL_NET_BUF` |
| `WL_PATH_MAX` | macro | [`progs/src/freedom_wl.c:59`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L59) | `#define WL_PATH_MAX` |
| `WL_REQ_MAX` | macro | [`progs/src/freedom_wl.c:57`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L57) | `#define WL_REQ_MAX` |
| `WL_ROWS` | macro | [`progs/src/freedom_wl.c:50`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L50) | `#define WL_ROWS` |
| `WL_TAG_MAX` | macro | [`progs/src/freedom_wl.c:64`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L64) | `#define WL_TAG_MAX` |
| `WL_TEXT_ROWS` | macro | [`progs/src/freedom_wl.c:51`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L51) | `#define WL_TEXT_ROWS` |
| `WL_URL_MAX` | macro | [`progs/src/freedom_wl.c:60`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L60) | `#define WL_URL_MAX` |
| `freedom_wl_build_palette` | function | [`progs/src/freedom_wl.c:1039`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L1039) | `static long freedom_wl_build_palette(unsigned char *pal, long cap)` |
| `freedom_wl_clip_rect` | function | [`progs/src/freedom_wl.c:196`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L196) | `static long freedom_wl_clip_rect(FreedomWlConfig *c, long *x, long *y, long *w, long *h)` |
| `freedom_wl_default` | function | [`progs/src/freedom_wl.c:158`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L158) | `static FreedomWlConfig freedom_wl_default(void)` |
| `freedom_wl_frame_bytes` | function | [`progs/src/freedom_wl.c:227`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L227) | `static long freedom_wl_frame_bytes(FreedomWlConfig *c, long w, long h)` |
| `freedom_wl_host_probe` | function | [`progs/src/freedom_wl.c:1696`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L1696) | `int freedom_wl_host_probe(FreedomWlConfig *c)` |
| `freedom_wl_keysym` | function | [`progs/src/freedom_wl.c:246`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L246) | `static long freedom_wl_keysym(FreedomWlConfig *c, long sc)` |
| `freedom_wl_sanitize_utf8` | function | [`progs/src/freedom_wl.c:286`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L286) | `static long freedom_wl_sanitize_utf8(char *s, long cap)` |
| `freedom_wl_selftest` | function | [`progs/src/freedom_wl.c:1613`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L1613) | `static long freedom_wl_selftest(void)` |
| `freedom_wl_surface_attach` | function | [`progs/src/freedom_wl.c:129`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L129) | `static long freedom_wl_surface_attach(FreedomWlConfig *c)` |
| `freedom_wl_surface_id` | function | [`progs/src/freedom_wl.c:114`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L114) | `static long freedom_wl_surface_id(void)` |
| `freedom_wl_sys_kbd` | function | [`progs/src/freedom_wl.c:1090`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L1090) | `static long freedom_wl_sys_kbd(void)` |
| `freedom_wl_sys_kbd_raw` | function | [`progs/src/freedom_wl.c:1104`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L1104) | `static long freedom_wl_sys_kbd_raw(long on)` |
| `freedom_wl_sys_mouse` | function | [`progs/src/freedom_wl.c:1083`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L1083) | `static long freedom_wl_sys_mouse(long *m)` |
| `freedom_wl_sys_palette` | function | [`progs/src/freedom_wl.c:1076`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L1076) | `static long freedom_wl_sys_palette(unsigned char *pal)` |
| `freedom_wl_sys_present` | function | [`progs/src/freedom_wl.c:1062`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L1062) | `static long freedom_wl_sys_present(long buf, long origin)` |
| `freedom_wl_sys_title` | function | [`progs/src/freedom_wl.c:1069`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L1069) | `static long freedom_wl_sys_title(char *t)` |
| `freedom_wl_sys_vga_mode` | function | [`progs/src/freedom_wl.c:1097`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L1097) | `static long freedom_wl_sys_vga_mode(long on)` |
| `freedom_wl_sys_yield` | function | [`progs/src/freedom_wl.c:1111`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L1111) | `static long freedom_wl_sys_yield(void)` |
| `freedom_wl_title_ok` | function | [`progs/src/freedom_wl.c:359`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L359) | `static long freedom_wl_title_ok(FreedomWlConfig *c, char *t, long n)` |
| `main` | function | [`progs/src/freedom_wl.c:1731`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L1731) | `int main(int argc, char **argv)` |
| `net_dns_resolve` | function | [`progs/src/freedom_wl.c:42`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L42) | `int net_dns_resolve(const char *host);` |
| `present_buf` | type_alias | [`progs/src/freedom_wl.c:76`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L76) | `typedef struct FreedomWlConfig { long present_buf;` |
| `tls_close` | function | [`progs/src/freedom_wl.c:46`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L46) | `void tls_close(int fd);` |
| `tls_handshake` | function | [`progs/src/freedom_wl.c:43`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L43) | `int tls_handshake(int fd, char *host);` |
| `tls_recv` | function | [`progs/src/freedom_wl.c:45`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L45) | `int tls_recv(int fd, char *buf, int len);` |
| `tls_send` | function | [`progs/src/freedom_wl.c:44`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L44) | `int tls_send(int fd, char *buf, int len);` |
| `wl_append` | function | [`progs/src/freedom_wl.c:404`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L404) | `static long wl_append(char *dst, long pos, char *src, long cap)` |
| `wl_browse` | function | [`progs/src/freedom_wl.c:1532`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L1532) | `static long wl_browse(FreedomWlConfig *c)` |
| `wl_ci_contains` | function | [`progs/src/freedom_wl.c:453`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L453) | `static long wl_ci_contains(char *s, char *needle)` |
| `wl_ci_lower` | function | [`progs/src/freedom_wl.c:427`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L427) | `static long wl_ci_lower(long ch)` |
| `wl_ci_starts` | function | [`progs/src/freedom_wl.c:435`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L435) | `static long wl_ci_starts(char *s, char *pre)` |
| `wl_copy` | function | [`progs/src/freedom_wl.c:370`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L370) | `static long wl_copy(char *dst, char *src, long cap)` |
| `wl_fetch_raw` | function | [`progs/src/freedom_wl.c:1210`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L1210) | `static long wl_fetch_raw(FreedomWlConfig *c, char *host, char *path, long port, long secure)` |
| `wl_filter_wrap` | function | [`progs/src/freedom_wl.c:708`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L708) | `static long wl_filter_wrap(FreedomWlConfig *c, char *body, long n, char *lines, long maxlines, lo...` |
| `wl_has_scheme` | function | [`progs/src/freedom_wl.c:467`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L467) | `static long wl_has_scheme(char *s)` |
| `wl_looks_like_url` | function | [`progs/src/freedom_wl.c:493`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L493) | `static long wl_looks_like_url(char *s)` |
| `wl_make_search` | function | [`progs/src/freedom_wl.c:512`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L512) | `static long wl_make_search(char *out, char *query, long cap)` |
| `wl_parse_headers` | function | [`progs/src/freedom_wl.c:1118`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L1118) | `static long wl_parse_headers(FreedomWlConfig *c, char *hdr, long *status, long *clen, long *hascl...` |
| `wl_render` | function | [`progs/src/freedom_wl.c:1445`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L1445) | `static long wl_render(FreedomWlConfig *c, long off)` |
| `wl_resolve_redirect` | function | [`progs/src/freedom_wl.c:609`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L609) | `static long wl_resolve_redirect(FreedomWlConfig *c, char *loc, long secure, char *host, char *pat...` |
| `wl_scroll_clamp` | function | [`progs/src/freedom_wl.c:689`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L689) | `static long wl_scroll_clamp(FreedomWlConfig *c, long off, long nlines)` |
| `wl_split_url` | function | [`progs/src/freedom_wl.c:544`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L544) | `static long wl_split_url(FreedomWlConfig *c, char *url, char *host, char *path, long *port, long ...` |
| `wl_status_text` | function | [`progs/src/freedom_wl.c:951`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L951) | `static long wl_status_text(FreedomWlConfig *c, char *host, long nbytes, long off, long nlines, ch...` |
| `wl_strlen` | function | [`progs/src/freedom_wl.c:388`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c#L388) | `static long wl_strlen(char *s, long cap)` |
| `errno` | variable | [`progs/src/ftest.c:10`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/ftest.c#L10) | `extern int errno;` |
| `exit` | function | [`progs/src/ftest.c:7`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/ftest.c#L7) | `extern void exit(int code);` |
| `fopen` | function | [`progs/src/ftest.c:11`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/ftest.c#L11) | `extern void *fopen(const char *path, const char *mode);` |
| `fprintf` | function | [`progs/src/ftest.c:4`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/ftest.c#L4) | `extern int fprintf(void *stream, const char *fmt, ...);` |
| `main` | function | [`progs/src/ftest.c:13`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/ftest.c#L13) | `int main(int argc, char **argv)` |
| `printf` | function | [`progs/src/ftest.c:6`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/ftest.c#L6) | `extern int printf(const char *fmt, ...);` |
| `snprintf` | function | [`progs/src/ftest.c:5`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/ftest.c#L5) | `extern int snprintf(char *buf, unsigned long size, const char *fmt, ...);` |
| `stderr` | variable | [`progs/src/ftest.c:9`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/ftest.c#L9) | `extern void *stderr;` |
| `stdout` | variable | [`progs/src/ftest.c:8`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/ftest.c#L8) | `extern void *stdout;` |
| `GT_SYS_execve` | macro | [`progs/src/getty.c:44`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/getty.c#L44) | `#define GT_SYS_execve` |
| `GT_SYS_exit` | macro | [`progs/src/getty.c:46`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/getty.c#L46) | `#define GT_SYS_exit` |
| `GT_SYS_ioctl` | macro | [`progs/src/getty.c:41`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/getty.c#L41) | `#define GT_SYS_ioctl` |
| `GT_SYS_nanosleep` | macro | [`progs/src/getty.c:45`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/getty.c#L45) | `#define GT_SYS_nanosleep` |
| `GT_SYS_read` | macro | [`progs/src/getty.c:42`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/getty.c#L42) | `#define GT_SYS_read` |
| `GT_SYS_write` | macro | [`progs/src/getty.c:43`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/getty.c#L43) | `#define GT_SYS_write` |
| `gt_entry` | function | [`progs/src/getty.c:91`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/getty.c#L91) | `void gt_entry(long argc, char **argv)` |
| `gt_line_mode` | function | [`progs/src/getty.c:60`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/getty.c#L60) | `static void gt_line_mode(void)` |
| `gt_note` | struct | [`progs/src/getty.c:15`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/getty.c#L15) | `` |
| `gt_read_line` | function | [`progs/src/getty.c:74`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/getty.c#L74) | `static void gt_read_line(char *buf, unsigned cap)` |
| `gt_strlen` | function | [`progs/src/getty.c:48`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/getty.c#L48) | `static unsigned long gt_strlen(const char *s)` |
| `gt_syscall6` | function | [`progs/src/getty.c:28`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/getty.c#L28) | `static long gt_syscall6(long n, long a1, long a2, long a3, long a4, long a5, long a6)` |
| `gt_write` | function | [`progs/src/getty.c:54`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/getty.c#L54) | `static void gt_write(const char *s)` |
| `root` | function | [`progs/src/getty.c:4`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/getty.c#L4) | `* * The serial console starts as root (docs/spec/users.md);` |
| `main` | function | [`progs/src/hello.c:4`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/hello.c#L4) | `int main(int argc, char **argv)` |
| `printf` | function | [`progs/src/hello.c:2`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/hello.c#L2) | `extern int printf(const char *fmt, ...);` |
| `atoi` | function | [`progs/src/http.c:18`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/http.c#L18) | `int atoi(char *s)` |
| `close` | function | [`progs/src/http.c:10`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/http.c#L10) | `int close(int fd);` |
| `connect` | function | [`progs/src/http.c:6`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/http.c#L6) | `int connect(int fd, void *addr, int addrlen);` |
| `kernel` | function | [`progs/src/http.c:3`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/http.c#L3) | `* Hostnames are resolved by the kernel (net_dns_resolve syscall). */ int socket(int domain, int type, int proto);` |
| `main` | function | [`progs/src/http.c:29`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/http.c#L29) | `int main(int argc, char **argv)` |
| `net_dns_resolve` | function | [`progs/src/http.c:11`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/http.c#L11) | `int net_dns_resolve(const char *host);` |
| `printf` | function | [`progs/src/http.c:13`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/http.c#L13) | `int printf(char *fmt, ...);` |
| `putchar` | function | [`progs/src/http.c:15`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/http.c#L15) | `int putchar(int c);` |
| `puts` | function | [`progs/src/http.c:12`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/http.c#L12) | `int puts(char *s);` |
| `recvfrom` | function | [`progs/src/http.c:8`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/http.c#L8) | `int recvfrom(int fd, char *buf, int len, int flags, void *from, int *fromlen);` |
| `sendto` | function | [`progs/src/http.c:7`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/http.c#L7) | `int sendto(int fd, char *buf, int len, int flags, void *to, int tolen);` |
| `shutdown` | function | [`progs/src/http.c:9`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/http.c#L9) | `int shutdown(int fd, int how);` |
| `strlen` | function | [`progs/src/http.c:14`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/http.c#L14) | `int strlen(char *s);` |
| `ID_SYS_chmod` | macro | [`progs/src/idtest.c:30`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/idtest.c#L30) | `#define ID_SYS_chmod` |
| `ID_SYS_chown` | macro | [`progs/src/idtest.c:31`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/idtest.c#L31) | `#define ID_SYS_chown` |
| `ID_SYS_execve` | macro | [`progs/src/idtest.c:27`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/idtest.c#L27) | `#define ID_SYS_execve` |
| `ID_SYS_exit` | macro | [`progs/src/idtest.c:28`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/idtest.c#L28) | `#define ID_SYS_exit` |
| `ID_SYS_fork` | macro | [`progs/src/idtest.c:26`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/idtest.c#L26) | `#define ID_SYS_fork` |
| `ID_SYS_getegid` | macro | [`progs/src/idtest.c:36`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/idtest.c#L36) | `#define ID_SYS_getegid` |
| `ID_SYS_geteuid` | macro | [`progs/src/idtest.c:35`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/idtest.c#L35) | `#define ID_SYS_geteuid` |
| `ID_SYS_getgid` | macro | [`progs/src/idtest.c:33`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/idtest.c#L33) | `#define ID_SYS_getgid` |
| `ID_SYS_getpid` | macro | [`progs/src/idtest.c:25`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/idtest.c#L25) | `#define ID_SYS_getpid` |
| `ID_SYS_getuid` | macro | [`progs/src/idtest.c:32`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/idtest.c#L32) | `#define ID_SYS_getuid` |
| `ID_SYS_setresuid` | macro | [`progs/src/idtest.c:37`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/idtest.c#L37) | `#define ID_SYS_setresuid` |
| `ID_SYS_setuid` | macro | [`progs/src/idtest.c:34`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/idtest.c#L34) | `#define ID_SYS_setuid` |
| `ID_SYS_wait4` | macro | [`progs/src/idtest.c:29`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/idtest.c#L29) | `#define ID_SYS_wait4` |
| `ID_SYS_write` | macro | [`progs/src/idtest.c:24`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/idtest.c#L24) | `#define ID_SYS_write` |
| `ID_TEST_ID` | macro | [`progs/src/idtest.c:39`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/idtest.c#L39) | `#define ID_TEST_ID` |
| `__attribute__` | function | [`progs/src/idtest.c:141`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/idtest.c#L141) | `__attribute__((naked)) void _start(void)` |
| `id_base` | function | [`progs/src/idtest.c:111`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/idtest.c#L111) | `static const char *id_base(const char *p)` |
| `id_entry` | function | [`progs/src/idtest.c:134`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/idtest.c#L134) | `void id_entry(long argc, char **argv)` |
| `id_fail` | function | [`progs/src/idtest.c:76`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/idtest.c#L76) | `static void id_fail(const char *msg, long rc)` |
| `id_kv` | function | [`progs/src/idtest.c:65`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/idtest.c#L65) | `static void id_kv(const char *k, long v)` |
| `id_prep` | function | [`progs/src/idtest.c:120`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/idtest.c#L120) | `static void id_prep(const char *self)` |
| `id_putnum` | function | [`progs/src/idtest.c:51`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/idtest.c#L51) | `static void id_putnum(unsigned long v)` |
| `id_show` | function | [`progs/src/idtest.c:84`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/idtest.c#L84) | `static void id_show(void)` |
| `id_strlen` | function | [`progs/src/idtest.c:41`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/idtest.c#L41) | `static unsigned long id_strlen(const char *s)` |
| `id_syscall6` | function | [`progs/src/idtest.c:11`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/idtest.c#L11) | `static long id_syscall6(long n, long a1, long a2, long a3, long a4, long a5, long a6)` |
| `id_write` | function | [`progs/src/idtest.c:47`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/idtest.c#L47) | `static void id_write(const char *s)` |
| `JS_ARR` | macro | [`progs/src/json.c:35`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L35) | `#define JS_ARR` |
| `JS_BOOL` | macro | [`progs/src/json.c:31`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L31) | `#define JS_BOOL` |
| `JS_EXIT_FAIL` | macro | [`progs/src/json.c:39`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L39) | `#define JS_EXIT_FAIL` |
| `JS_EXIT_OK` | macro | [`progs/src/json.c:38`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L38) | `#define JS_EXIT_OK` |
| `JS_MAX_NODES` | macro | [`progs/src/json.c:27`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L27) | `#define JS_MAX_NODES` |
| `JS_NULL` | macro | [`progs/src/json.c:30`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L30) | `#define JS_NULL` |
| `JS_NUM` | macro | [`progs/src/json.c:32`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L32) | `#define JS_NUM` |
| `JS_OBJ` | macro | [`progs/src/json.c:34`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L34) | `#define JS_OBJ` |
| `JS_POOL` | macro | [`progs/src/json.c:28`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L28) | `#define JS_POOL` |
| `JS_SEEK_END` | macro | [`progs/src/json.c:37`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L37) | `#define JS_SEEK_END` |
| `JS_STR` | macro | [`progs/src/json.c:33`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L33) | `#define JS_STR` |
| `fclose` | function | [`progs/src/json.c:21`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L21) | `int fclose();` |
| `fopen` | function | [`progs/src/json.c:20`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L20) | `void *fopen();` |
| `fread` | function | [`progs/src/json.c:22`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L22) | `int fread();` |
| `free` | function | [`progs/src/json.c:14`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L14) | `void free();` |
| `fseek` | function | [`progs/src/json.c:23`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L23) | `int fseek();` |
| `ftell` | function | [`progs/src/json.c:24`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L24) | `int ftell();` |
| `js_array_at` | function | [`progs/src/json.c:357`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L357) | `static int js_array_at(int arr, int idx)` |
| `js_find_member` | function | [`progs/src/json.c:347`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L347) | `static int js_find_member(int obj, const char *key)` |
| `js_indent` | function | [`progs/src/json.c:281`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L281) | `static void js_indent(int n)` |
| `js_key_match` | function | [`progs/src/json.c:143`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L143) | `static int js_key_match(int child, const char *key)` |
| `js_new` | function | [`progs/src/json.c:76`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L76) | `static int js_new(void)` |
| `js_parse_array` | function | [`progs/src/json.c:182`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L182) | `static int js_parse_array(void)` |
| `js_parse_number` | function | [`progs/src/json.c:133`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L133) | `static int js_parse_number(void)` |
| `js_parse_object` | function | [`progs/src/json.c:147`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L147) | `static int js_parse_object(void)` |
| `js_parse_string` | function | [`progs/src/json.c:97`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L97) | `static int js_parse_string(void)` |
| `js_parse_value` | function | [`progs/src/json.c:211`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L211) | `static int js_parse_value(void)` |
| `js_peek` | function | [`progs/src/json.c:89`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L89) | `static int js_peek(void)` |
| `js_print_str` | function | [`progs/src/json.c:286`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L286) | `static void js_print_str(const char *s)` |
| `js_print_value` | function | [`progs/src/json.c:303`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L303) | `static void js_print_value(int node, int depth)` |
| `js_query` | function | [`progs/src/json.c:369`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L369) | `static int js_query(int root, const char *path)` |
| `js_read_all` | function | [`progs/src/json.c:58`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L58) | `static char *js_read_all(const char *name, int *len)` |
| `js_skip_ws` | function | [`progs/src/json.c:81`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L81) | `static void js_skip_ws(void)` |
| `js_str` | function | [`progs/src/json.c:5`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L5) | `* members keep their key in js_str (the member value node) and their value * in the node itself, and object members...` |
| `main` | function | [`progs/src/json.c:401`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L401) | `int main(int argc, char **argv)` |
| `printf` | function | [`progs/src/json.c:15`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L15) | `int printf();` |
| `putchar` | function | [`progs/src/json.c:16`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L16) | `int putchar();` |
| `puts` | function | [`progs/src/json.c:17`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L17) | `int puts();` |
| `rewind` | function | [`progs/src/json.c:25`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L25) | `void rewind();` |
| `strcmp` | function | [`progs/src/json.c:19`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L19) | `int strcmp();` |
| `strlen` | function | [`progs/src/json.c:18`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/json.c#L18) | `int strlen();` |
| `_start` | function | [`progs/src/kmem.c:18`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/kmem.c#L18) | `void _start(void)` |
| `exit_now` | function | [`progs/src/kmem.c:14`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/kmem.c#L14) | `static void exit_now(long code)` |
| `syscall3` | function | [`progs/src/kmem.c:7`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/kmem.c#L7) | `static long syscall3(long n, long a1, long a2, long a3)` |
| `main` | function | [`progs/src/ldhello.c:1`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/ldhello.c#L1) | `int main(void)` |
| `LG_ECHO` | macro | [`progs/src/login.c:238`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L238) | `#define LG_ECHO` |
| `LG_ECHOCTL` | macro | [`progs/src/login.c:241`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L241) | `#define LG_ECHOCTL` |
| `LG_ECHOE` | macro | [`progs/src/login.c:239`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L239) | `#define LG_ECHOE` |
| `LG_ECHOK` | macro | [`progs/src/login.c:240`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L240) | `#define LG_ECHOK` |
| `LG_ICANON` | macro | [`progs/src/login.c:237`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L237) | `#define LG_ICANON` |
| `LG_ISIG` | macro | [`progs/src/login.c:236`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L236) | `#define LG_ISIG` |
| `LG_NGROUPS` | macro | [`progs/src/login.c:57`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L57) | `#define LG_NGROUPS` |
| `LG_SYS_close` | macro | [`progs/src/login.c:48`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L48) | `#define LG_SYS_close` |
| `LG_SYS_execve` | macro | [`progs/src/login.c:49`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L49) | `#define LG_SYS_execve` |
| `LG_SYS_exit` | macro | [`progs/src/login.c:51`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L51) | `#define LG_SYS_exit` |
| `LG_SYS_geteuid` | macro | [`progs/src/login.c:52`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L52) | `#define LG_SYS_geteuid` |
| `LG_SYS_ioctl` | macro | [`progs/src/login.c:44`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L44) | `#define LG_SYS_ioctl` |
| `LG_SYS_login` | macro | [`progs/src/login.c:43`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L43) | `#define LG_SYS_login` |
| `LG_SYS_nanosleep` | macro | [`progs/src/login.c:50`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L50) | `#define LG_SYS_nanosleep` |
| `LG_SYS_open` | macro | [`progs/src/login.c:47`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L47) | `#define LG_SYS_open` |
| `LG_SYS_read` | macro | [`progs/src/login.c:45`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L45) | `#define LG_SYS_read` |
| `LG_SYS_setgid` | macro | [`progs/src/login.c:54`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L54) | `#define LG_SYS_setgid` |
| `LG_SYS_setgroups` | macro | [`progs/src/login.c:55`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L55) | `#define LG_SYS_setgroups` |
| `LG_SYS_setuid` | macro | [`progs/src/login.c:53`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L53) | `#define LG_SYS_setuid` |
| `LG_SYS_write` | macro | [`progs/src/login.c:46`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L46) | `#define LG_SYS_write` |
| `lg_collect_groups` | function | [`progs/src/login.c:372`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L372) | `static int lg_collect_groups(const char *user, unsigned primary,                              uns...` |
| `lg_entry` | function | [`progs/src/login.c:437`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L437) | `void lg_entry(long argc, char **argv)` |
| `lg_field` | function | [`progs/src/login.c:292`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L292) | `static const char *lg_field(const char *line, int idx, char *out, unsigned cap)` |
| `lg_find_user` | function | [`progs/src/login.c:320`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L320) | `static int lg_find_user(const char *user, unsigned *uid, unsigned *gid,                         c...` |
| `lg_get_tio` | function | [`progs/src/login.c:255`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L255) | `static int lg_get_tio(unsigned char *tio)` |
| `lg_hex2` | function | [`progs/src/login.c:204`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L204) | `static int lg_hex2(const char *s, unsigned char *out, unsigned cap, unsigned *len)` |
| `lg_hexval` | function | [`progs/src/login.c:198`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L198) | `static int lg_hexval(int c)` |
| `lg_hmac` | function | [`progs/src/login.c:143`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L143) | `static void lg_hmac(const unsigned char *key, unsigned klen,                     const unsigned c...` |
| `lg_lflag` | function | [`progs/src/login.c:243`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L243) | `static unsigned lg_lflag(const unsigned char *tio)` |
| `lg_member` | function | [`progs/src/login.c:357`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L357) | `static int lg_member(const char *list, const char *user)` |
| `lg_note` | struct | [`progs/src/login.c:17`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L17) | `` |
| `lg_parse_uint` | function | [`progs/src/login.c:308`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L308) | `static int lg_parse_uint(const char *s, unsigned *out)` |
| `lg_pbkdf2` | function | [`progs/src/login.c:167`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L167) | `static void lg_pbkdf2(const char *pass, unsigned plen,                       const unsigned char ...` |
| `lg_read_file` | function | [`progs/src/login.c:216`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L216) | `static int lg_read_file(const char *path, char *buf, unsigned cap)` |
| `lg_read_line` | function | [`progs/src/login.c:263`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L263) | `static int lg_read_line(char *buf, unsigned cap, int secret)` |
| `lg_ror` | function | [`progs/src/login.c:80`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L80) | `static unsigned lg_ror(unsigned x, unsigned n)` |
| `lg_set_lflag` | function | [`progs/src/login.c:248`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L248) | `static void lg_set_lflag(unsigned char *tio, unsigned v)` |
| `lg_set_tio` | function | [`progs/src/login.c:259`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L259) | `static void lg_set_tio(unsigned char *tio)` |
| `lg_sha` | struct | [`progs/src/login.c:59`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L59) | `` |
| `lg_sha_block` | function | [`progs/src/login.c:82`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L82) | `static void lg_sha_block(struct lg_sha *c, const unsigned char *p)` |
| `lg_sha_final` | function | [`progs/src/login.c:125`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L125) | `static void lg_sha_final(struct lg_sha *c, unsigned char out[32])` |
| `lg_sha_init` | function | [`progs/src/login.c:106`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L106) | `static void lg_sha_init(struct lg_sha *c)` |
| `lg_sha_update` | function | [`progs/src/login.c:113`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L113) | `static void lg_sha_update(struct lg_sha *c, const void *data, unsigned long len)` |
| `lg_shadow_hash` | function | [`progs/src/login.c:340`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L340) | `static int lg_shadow_hash(const char *user, char *hash, unsigned cap)` |
| `lg_streq` | function | [`progs/src/login.c:193`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L193) | `static int lg_streq(const char *a, const char *b)` |
| `lg_strlen` | function | [`progs/src/login.c:183`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L183) | `static unsigned long lg_strlen(const char *s)` |
| `lg_syscall6` | function | [`progs/src/login.c:30`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L30) | `static long lg_syscall6(long n, long a1, long a2, long a3, long a4, long a5, long a6)` |
| `lg_verify` | function | [`progs/src/login.c:395`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L395) | `static int lg_verify(const char *user, const char *pass)` |
| `lg_write` | function | [`progs/src/login.c:189`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/login.c#L189) | `static void lg_write(const char *s)` |
| `LXABI_A6_MAGIC` | macro | [`progs/src/lxabi.c:55`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L55) | `#define LXABI_A6_MAGIC` |
| `LXABI_CHILD_BAD` | macro | [`progs/src/lxabi.c:56`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L56) | `#define LXABI_CHILD_BAD` |
| `LXABI_CHILD_DELAY_MS` | macro | [`progs/src/lxabi.c:41`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L41) | `#define LXABI_CHILD_DELAY_MS` |
| `LXABI_CLOCK_SKEW_S` | macro | [`progs/src/lxabi.c:51`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L51) | `#define LXABI_CLOCK_SKEW_S` |
| `LXABI_CLONE_NR` | macro | [`progs/src/lxabi.c:53`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L53) | `#define LXABI_CLONE_NR` |
| `LXABI_CLOSE_RANGE_NR` | macro | [`progs/src/lxabi.c:59`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L59) | `#define LXABI_CLOSE_RANGE_NR` |
| `LXABI_COW_WORD` | macro | [`progs/src/lxabi.c:61`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L61) | `#define LXABI_COW_WORD` |
| `LXABI_DETACHED` | macro | [`progs/src/lxabi.c:44`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L44) | `#define LXABI_DETACHED` |
| `LXABI_EPOCH_2023` | macro | [`progs/src/lxabi.c:50`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L50) | `#define LXABI_EPOCH_2023` |
| `LXABI_GROUP_EXIT_CODE` | macro | [`progs/src/lxabi.c:46`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L46) | `#define LXABI_GROUP_EXIT_CODE` |
| `LXABI_MAX_SANE_CPUS` | macro | [`progs/src/lxabi.c:48`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L48) | `#define LXABI_MAX_SANE_CPUS` |
| `LXABI_MKDIR_FILE` | macro | [`progs/src/lxabi.c:58`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L58) | `#define LXABI_MKDIR_FILE` |
| `LXABI_MKDIR_PATH` | macro | [`progs/src/lxabi.c:57`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L57) | `#define LXABI_MKDIR_PATH` |
| `LXABI_PAGE` | macro | [`progs/src/lxabi.c:60`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L60) | `#define LXABI_PAGE` |
| `LXABI_REG_PROBE_WORDS` | macro | [`progs/src/lxabi.c:52`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L52) | `#define LXABI_REG_PROBE_WORDS` |
| `LXABI_SIGCHLD` | macro | [`progs/src/lxabi.c:54`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L54) | `#define LXABI_SIGCHLD` |
| `LXABI_SLEEP_MS` | macro | [`progs/src/lxabi.c:47`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L47) | `#define LXABI_SLEEP_MS` |
| `LXABI_THREADS` | macro | [`progs/src/lxabi.c:42`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L42) | `#define LXABI_THREADS` |
| `LXABI_THREAD_ITERS` | macro | [`progs/src/lxabi.c:43`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L43) | `#define LXABI_THREAD_ITERS` |
| `LXABI_TIMEDWAIT_MS` | macro | [`progs/src/lxabi.c:49`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L49) | `#define LXABI_TIMEDWAIT_MS` |
| `LXABI_WAIT_SPINS` | macro | [`progs/src/lxabi.c:45`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L45) | `#define LXABI_WAIT_SPINS` |
| `_GNU_SOURCE` | macro | [`progs/src/lxabi.c:17`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L17) | `#define _GNU_SOURCE` |
| `abort_from_worker_body` | function | [`progs/src/lxabi.c:555`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L555) | `static void abort_from_worker_body(void)` |
| `busy_wait_ms` | function | [`progs/src/lxabi.c:81`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L81) | `static void busy_wait_ms(long ms)` |
| `check_close_range` | function | [`progs/src/lxabi.c:443`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L443) | `static void check_close_range(void)` |
| `check_condvar` | function | [`progs/src/lxabi.c:285`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L285) | `static void check_condvar(void)` |
| `check_detached_reaped` | function | [`progs/src/lxabi.c:251`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L251) | `static void check_detached_reaped(void)` |
| `check_eventfd` | function | [`progs/src/lxabi.c:418`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L418) | `static void check_eventfd(void)` |
| `check_fork_cow_kernel_write` | function | [`progs/src/lxabi.c:160`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L160) | `static void check_fork_cow_kernel_write(void)` |
| `check_fork_registers` | function | [`progs/src/lxabi.c:138`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L138) | `static void check_fork_registers(void)` |
| `check_getdents64` | function | [`progs/src/lxabi.c:722`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L722) | `static void check_getdents64(void)` |
| `check_limits` | function | [`progs/src/lxabi.c:478`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L478) | `static void check_limits(void)` |
| `check_mkdir` | function | [`progs/src/lxabi.c:464`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L464) | `static void check_mkdir(void)` |
| `check_pipe2_flags` | function | [`progs/src/lxabi.c:307`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L307) | `static void check_pipe2_flags(void)` |
| `check_pipe_blocking` | function | [`progs/src/lxabi.c:334`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L334) | `static void check_pipe_blocking(void)` |
| `check_pipe_epipe` | function | [`progs/src/lxabi.c:356`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L356) | `static void check_pipe_epipe(void)` |
| `check_poll` | function | [`progs/src/lxabi.c:394`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L394) | `static void check_poll(void)` |
| `check_rename_dir` | function | [`progs/src/lxabi.c:649`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L649) | `static void check_rename_dir(void)` |
| `check_sleep` | function | [`progs/src/lxabi.c:500`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L500) | `static void check_sleep(void)` |
| `check_threads` | function | [`progs/src/lxabi.c:215`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L215) | `static void check_threads(void)` |
| `check_time` | function | [`progs/src/lxabi.c:455`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L455) | `static void check_time(void)` |
| `check_uid_gid` | function | [`progs/src/lxabi.c:642`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L642) | `static void check_uid_gid(void)` |
| `check_writev_pipe` | function | [`progs/src/lxabi.c:382`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L382) | `static void check_writev_pipe(void)` |
| `child_status` | function | [`progs/src/lxabi.c:535`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L535) | `static int child_status(void (*body)(void))` |
| `copy_dentry_name` | function | [`progs/src/lxabi.c:715`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L715) | `static void copy_dentry_name(char *dst, size_t cap, const char *src)` |
| `detached_worker` | function | [`progs/src/lxabi.c:245`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L245) | `static void *detached_worker(void *arg)` |
| `exit_group_from_worker_body` | function | [`progs/src/lxabi.c:567`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L567) | `static void exit_group_from_worker_body(void)` |
| `fork_probe` | function | [`progs/src/lxabi.c:95`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L95) | `static void fork_probe(uint64_t *out)` |
| `lxabi_exit_group_worker` | function | [`progs/src/lxabi.c:561`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L561) | `static void *lxabi_exit_group_worker(void *arg)` |
| `lxabi_sleeper` | function | [`progs/src/lxabi.c:527`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L527) | `static void *lxabi_sleeper(void *arg)` |
| `main` | function | [`progs/src/lxabi.c:789`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L789) | `int main(void)` |
| `mono_us` | function | [`progs/src/lxabi.c:491`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L491) | `static long mono_us(void)` |
| `now_ms` | function | [`progs/src/lxabi.c:75`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L75) | `static long now_ms(void)` |
| `process` | function | [`progs/src/lxabi.c:581`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L581) | `* process (never a kernel panic), and kill(pid, 0) or a harmless signal  * leaves the target aliv...` |
| `regs_match` | function | [`progs/src/lxabi.c:132`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L132) | `static int regs_match(const uint64_t *r)` |
| `report` | function | [`progs/src/lxabi.c:65`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L65) | `static void report(const char *name, int ok, const char *detail)` |
| `signaller` | function | [`progs/src/lxabi.c:275`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L275) | `static void *signaller(void *arg)` |
| `thread_result` | struct | [`progs/src/lxabi.c:195`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L195) | `` |
| `tls_seen` | type_alias | [`progs/src/lxabi.c:194`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L194) | `typedef struct thread_result { long tls_seen;` |
| `wild_jump_body` | function | [`progs/src/lxabi.c:573`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L573) | `static void wild_jump_body(void)` |
| `worker` | function | [`progs/src/lxabi.c:201`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c#L201) | `static void *worker(void *arg)` |
| `SYS_exit` | macro | [`progs/src/lxhello.c:21`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxhello.c#L21) | `#define SYS_exit` |
| `SYS_write` | macro | [`progs/src/lxhello.c:20`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxhello.c#L20) | `#define SYS_write` |
| `lmain` | function | [`progs/src/lxhello.c:46`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxhello.c#L46) | `int lmain(long argc, char **argv)` |
| `lx_strlen` | function | [`progs/src/lxhello.c:23`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxhello.c#L23) | `static unsigned long lx_strlen(const char *s)` |
| `lx_syscall3` | function | [`progs/src/lxhello.c:11`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxhello.c#L11) | `static long lx_syscall3(long n, long a1, long a2, long a3)` |
| `lx_write` | function | [`progs/src/lxhello.c:29`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxhello.c#L29) | `static void lx_write(const char *s)` |
| `lx_write_int` | function | [`progs/src/lxhello.c:33`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxhello.c#L33) | `static void lx_write_int(long v)` |
| `LXNET_BUF` | macro | [`progs/src/lxnet.c:41`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxnet.c#L41) | `#define LXNET_BUF` |
| `LXNET_IP_UNKNOWN` | macro | [`progs/src/lxnet.c:45`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxnet.c#L45) | `#define LXNET_IP_UNKNOWN` |
| `LXNET_LOOPBACK` | macro | [`progs/src/lxnet.c:44`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxnet.c#L44) | `#define LXNET_LOOPBACK` |
| `LXNET_TCP_MSG` | macro | [`progs/src/lxnet.c:43`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxnet.c#L43) | `#define LXNET_TCP_MSG` |
| `LXNET_UDP_MSG` | macro | [`progs/src/lxnet.c:42`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxnet.c#L42) | `#define LXNET_UDP_MSG` |
| `LXNET_WAIT_MS` | macro | [`progs/src/lxnet.c:40`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxnet.c#L40) | `#define LXNET_WAIT_MS` |
| `_GNU_SOURCE` | macro | [`progs/src/lxnet.c:24`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxnet.c#L24) | `#define _GNU_SOURCE` |
| `check_misc` | function | [`progs/src/lxnet.c:217`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxnet.c#L217) | `static void check_misc(void)` |
| `check_refused` | function | [`progs/src/lxnet.c:150`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxnet.c#L150) | `static void check_refused(const struct sockaddr_in *peer)` |
| `check_tcp` | function | [`progs/src/lxnet.c:174`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxnet.c#L174) | `static void check_tcp(const struct sockaddr_in *peer)` |
| `check_udp` | function | [`progs/src/lxnet.c:73`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxnet.c#L73) | `static void check_udp(const struct sockaddr_in *peer)` |
| `dial` | function | [`progs/src/lxnet.c:236`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxnet.c#L236) | `static int dial(const char *host, const char *port)` |
| `main` | function | [`progs/src/lxnet.c:280`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxnet.c#L280) | `int main(int argc, char **argv)` |
| `read_all` | function | [`progs/src/lxnet.c:62`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxnet.c#L62) | `static int read_all(int fd, char *buf, size_t len)` |
| `report` | function | [`progs/src/lxnet.c:49`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxnet.c#L49) | `static void report(const char *name, int ok, const char *detail)` |
| `wait_for` | function | [`progs/src/lxnet.c:55`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxnet.c#L55) | `static int wait_for(int fd, short events)` |
| `LXPROC_BAD` | macro | [`progs/src/lxproc.c:31`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxproc.c#L31) | `#define LXPROC_BAD` |
| `LXPROC_CHILD_CODE` | macro | [`progs/src/lxproc.c:29`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxproc.c#L29) | `#define LXPROC_CHILD_CODE` |
| `LXPROC_EXE_MAX` | macro | [`progs/src/lxproc.c:27`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxproc.c#L27) | `#define LXPROC_EXE_MAX` |
| `LXPROC_OK` | macro | [`progs/src/lxproc.c:30`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxproc.c#L30) | `#define LXPROC_OK` |
| `_GNU_SOURCE` | macro | [`progs/src/lxproc.c:17`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxproc.c#L17) | `#define _GNU_SOURCE` |
| `lxproc_note` | struct | [`progs/src/lxproc.c:35`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxproc.c#L35) | `` |
| `main` | function | [`progs/src/lxproc.c:91`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxproc.c#L91) | `int main(void)` |
| `report_exe` | function | [`progs/src/lxproc.c:50`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxproc.c#L50) | `static int report_exe(void)` |
| `report_fork` | function | [`progs/src/lxproc.c:64`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxproc.c#L64) | `static int report_fork(void)` |
| `LXSECC_BAD_CODE` | macro | [`progs/src/lxsecc.c:31`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxsecc.c#L31) | `#define LXSECC_BAD_CODE` |
| `LXSECC_ERRNO_A` | macro | [`progs/src/lxsecc.c:35`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxsecc.c#L35) | `#define LXSECC_ERRNO_A` |
| `LXSECC_ERRNO_B` | macro | [`progs/src/lxsecc.c:36`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxsecc.c#L36) | `#define LXSECC_ERRNO_B` |
| `LXSECC_EXEC_CODE` | macro | [`progs/src/lxsecc.c:29`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxsecc.c#L29) | `#define LXSECC_EXEC_CODE` |
| `LXSECC_EXEC_FLAG` | macro | [`progs/src/lxsecc.c:28`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxsecc.c#L28) | `#define LXSECC_EXEC_FLAG` |
| `LXSECC_EXE_MAX` | macro | [`progs/src/lxsecc.c:32`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxsecc.c#L32) | `#define LXSECC_EXE_MAX` |
| `LXSECC_NAME` | macro | [`progs/src/lxsecc.c:33`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxsecc.c#L33) | `#define LXSECC_NAME` |
| `LXSECC_NAME_MAX` | macro | [`progs/src/lxsecc.c:34`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxsecc.c#L34) | `#define LXSECC_NAME_MAX` |
| `LXSECC_OK_CODE` | macro | [`progs/src/lxsecc.c:30`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxsecc.c#L30) | `#define LXSECC_OK_CODE` |
| `LXSECC_PAGE` | macro | [`progs/src/lxsecc.c:37`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxsecc.c#L37) | `#define LXSECC_PAGE` |
| `LXSECC_STATUS_BYTE` | macro | [`progs/src/lxsecc.c:40`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxsecc.c#L40) | `#define LXSECC_STATUS_BYTE` |
| `LXSECC_STATUS_MASK` | macro | [`progs/src/lxsecc.c:38`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxsecc.c#L38) | `#define LXSECC_STATUS_MASK` |
| `LXSECC_STATUS_SHIFT` | macro | [`progs/src/lxsecc.c:39`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxsecc.c#L39) | `#define LXSECC_STATUS_SHIFT` |
| `_GNU_SOURCE` | macro | [`progs/src/lxsecc.c:13`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxsecc.c#L13) | `#define _GNU_SOURCE` |
| `check_prctl_flags` | function | [`progs/src/lxsecc.c:177`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxsecc.c#L177) | `static void check_prctl_flags(void)` |
| `check_proc_self_exe` | function | [`progs/src/lxsecc.c:197`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxsecc.c#L197) | `static void check_proc_self_exe(const char *argv0)` |
| `child_bad_program` | function | [`progs/src/lxsecc.c:165`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxsecc.c#L165) | `static void child_bad_program(void)` |
| `child_errno_action` | function | [`progs/src/lxsecc.c:100`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxsecc.c#L100) | `static void child_errno_action(void)` |
| `child_inherit` | function | [`progs/src/lxsecc.c:133`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxsecc.c#L133) | `static void child_inherit(void)` |
| `child_kill_action` | function | [`progs/src/lxsecc.c:107`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxsecc.c#L107) | `static void child_kill_action(void)` |
| `child_no_nnp` | function | [`progs/src/lxsecc.c:157`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxsecc.c#L157) | `static void child_no_nnp(void)` |
| `child_stacked` | function | [`progs/src/lxsecc.c:142`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxsecc.c#L142) | `static void child_stacked(void)` |
| `child_strict` | function | [`progs/src/lxsecc.c:150`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxsecc.c#L150) | `static void child_strict(void)` |
| `child_wx` | function | [`progs/src/lxsecc.c:116`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxsecc.c#L116) | `static void child_wx(void)` |
| `exit_code_of` | function | [`progs/src/lxsecc.c:53`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxsecc.c#L53) | `static int exit_code_of(int st)` |
| `grandchild_inherits` | function | [`progs/src/lxsecc.c:127`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxsecc.c#L127) | `static void grandchild_inherits(void)` |
| `install_filter` | function | [`progs/src/lxsecc.c:72`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxsecc.c#L72) | `static int install_filter(unsigned getpid_action)` |
| `main` | function | [`progs/src/lxsecc.c:215`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxsecc.c#L215) | `int main(int argc, char **argv)` |
| `report` | function | [`progs/src/lxsecc.c:44`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxsecc.c#L44) | `static void report(const char *name, int ok, const char *detail)` |
| `run_child` | function | [`progs/src/lxsecc.c:58`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxsecc.c#L58) | `static int run_child(void (*body)(void))` |
| `LXSEL_BAD_FD` | macro | [`progs/src/lxsel.c:29`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxsel.c#L29) | `#define LXSEL_BAD_FD` |
| `LXSEL_NFDS_OUT_OF_RANGE` | macro | [`progs/src/lxsel.c:28`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxsel.c#L28) | `#define LXSEL_NFDS_OUT_OF_RANGE` |
| `LXSEL_PSELECT_TIMEOUT_NS` | macro | [`progs/src/lxsel.c:32`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxsel.c#L32) | `#define LXSEL_PSELECT_TIMEOUT_NS` |
| `LXSEL_TIMEOUT_MS_MIN` | macro | [`progs/src/lxsel.c:31`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxsel.c#L31) | `#define LXSEL_TIMEOUT_MS_MIN` |
| `LXSEL_TIMEOUT_US` | macro | [`progs/src/lxsel.c:30`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxsel.c#L30) | `#define LXSEL_TIMEOUT_US` |
| `_GNU_SOURCE` | macro | [`progs/src/lxsel.c:17`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxsel.c#L17) | `#define _GNU_SOURCE` |
| `elapsed_ms` | function | [`progs/src/lxsel.c:55`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxsel.c#L55) | `static long elapsed_ms(struct timespec *a, struct timespec *b)` |
| `main` | function | [`progs/src/lxsel.c:60`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxsel.c#L60) | `int main(void)` |
| `raw_pselect6` | function | [`progs/src/lxsel.c:50`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxsel.c#L50) | `static long raw_pselect6(long nfds, fd_set *r, fd_set *w, fd_set *e,                          str...` |
| `raw_select` | function | [`progs/src/lxsel.c:45`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxsel.c#L45) | `static long raw_select(long nfds, fd_set *r, fd_set *w, fd_set *e,                        struct ...` |
| `report` | function | [`progs/src/lxsel.c:36`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxsel.c#L36) | `static void report(const char *name, int ok)` |
| `LXTLS_CA_BUNDLE` | macro | [`progs/src/lxtls.c:34`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxtls.c#L34) | `#define LXTLS_CA_BUNDLE` |
| `LXTLS_CONNECT_S` | macro | [`progs/src/lxtls.c:32`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxtls.c#L32) | `#define LXTLS_CONNECT_S` |
| `LXTLS_MAX_REDIRECTS` | macro | [`progs/src/lxtls.c:33`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxtls.c#L33) | `#define LXTLS_MAX_REDIRECTS` |
| `LXTLS_RAND_BYTES` | macro | [`progs/src/lxtls.c:35`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxtls.c#L35) | `#define LXTLS_RAND_BYTES` |
| `LXTLS_TIMEOUT_S` | macro | [`progs/src/lxtls.c:31`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxtls.c#L31) | `#define LXTLS_TIMEOUT_S` |
| `lxtls_debug` | function | [`progs/src/lxtls.c:46`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxtls.c#L46) | `static int lxtls_debug(CURL *h, curl_infotype type, char *data, size_t size, void *user)` |
| `lxtls_rand` | function | [`progs/src/lxtls.c:73`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxtls.c#L73) | `static int lxtls_rand(void)` |

Next: [SYMBOLS_p25.md](Agent-SYMBOLS_p25)
