# API (page 17 of 19)
Previous: [API_p16.md](Agent-API_p16)

## progs/src/ftest.c
- `fprintf` (function) [`progs/src/ftest.c:4`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/ftest.c#L4) `extern int fprintf(void *stream, const char *fmt, ...);` -- Exercises the kernel libc surface used by loaded .o programs: fprintf to stdout/stderr, snprintf into a buffer...
- `snprintf` (function) [`progs/src/ftest.c:5`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/ftest.c#L5) `extern int snprintf(char *buf, unsigned long size, const char *fmt, ...);`
- `printf` (function) [`progs/src/ftest.c:6`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/ftest.c#L6) `extern int printf(const char *fmt, ...);`
- `exit` (function) [`progs/src/ftest.c:7`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/ftest.c#L7) `extern void exit(int code);`
- `fopen` (function) [`progs/src/ftest.c:11`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/ftest.c#L11) `extern void *fopen(const char *path, const char *mode);`
- `main` (function) [`progs/src/ftest.c:13`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/ftest.c#L13) `int main(int argc, char **argv)`

## progs/src/hello.c
- `printf` (function) [`progs/src/hello.c:2`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/hello.c#L2) `extern int printf(const char *fmt, ...);` -- /* MiniOS test program — compiled as relocatable .o, loaded by kernel ELF loader
- `main` (function) [`progs/src/hello.c:4`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/hello.c#L4) `int main(int argc, char **argv)`

## progs/src/http.c
- `kernel` (function) [`progs/src/http.c:3`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/http.c#L3) `* Hostnames are resolved by the kernel (net_dns_resolve syscall). */ int socket(int domain, int type, int proto);`
- `connect` (function) [`progs/src/http.c:6`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/http.c#L6) `int connect(int fd, void *addr, int addrlen);`
- `sendto` (function) [`progs/src/http.c:7`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/http.c#L7) `int sendto(int fd, char *buf, int len, int flags, void *to, int tolen);`
- `recvfrom` (function) [`progs/src/http.c:8`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/http.c#L8) `int recvfrom(int fd, char *buf, int len, int flags, void *from, int *fromlen);`
- `shutdown` (function) [`progs/src/http.c:9`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/http.c#L9) `int shutdown(int fd, int how);`
- `close` (function) [`progs/src/http.c:10`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/http.c#L10) `int close(int fd);`
- `net_dns_resolve` (function) [`progs/src/http.c:11`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/http.c#L11) `int net_dns_resolve(const char *host);`
- `puts` (function) [`progs/src/http.c:12`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/http.c#L12) `int puts(char *s);`
- `printf` (function) [`progs/src/http.c:13`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/http.c#L13) `int printf(char *fmt, ...);`
- `strlen` (function) [`progs/src/http.c:14`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/http.c#L14) `int strlen(char *s);`
- `putchar` (function) [`progs/src/http.c:15`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/http.c#L15) `int putchar(int c);`
- `atoi` (function) [`progs/src/http.c:18`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/http.c#L18) `int atoi(char *s)` -- int socket(int domain, int type, int proto); int connect(int fd, void *addr, int addrlen); int sendto(int fd, char...
- `main` (function) [`progs/src/http.c:29`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/http.c#L29) `int main(int argc, char **argv)`

## progs/src/json.c
- `js_str` (function) [`progs/src/json.c:5`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/json.c#L5) `* members keep their key in js_str (the member value node) and their value * in the node itself, and object members...`
- `free` (function) [`progs/src/json.c:14`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/json.c#L14) `void free();`
- `printf` (function) [`progs/src/json.c:15`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/json.c#L15) `int printf();`
- `putchar` (function) [`progs/src/json.c:16`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/json.c#L16) `int putchar();`
- `puts` (function) [`progs/src/json.c:17`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/json.c#L17) `int puts();`
- `strlen` (function) [`progs/src/json.c:18`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/json.c#L18) `int strlen();`
- `strcmp` (function) [`progs/src/json.c:19`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/json.c#L19) `int strcmp();`
- `fopen` (function) [`progs/src/json.c:20`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/json.c#L20) `void *fopen();`
- `fclose` (function) [`progs/src/json.c:21`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/json.c#L21) `int fclose();`
- `fread` (function) [`progs/src/json.c:22`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/json.c#L22) `int fread();`
- `fseek` (function) [`progs/src/json.c:23`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/json.c#L23) `int fseek();`
- `ftell` (function) [`progs/src/json.c:24`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/json.c#L24) `int ftell();`
- `rewind` (function) [`progs/src/json.c:25`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/json.c#L25) `void rewind();`
- `js_read_all` (function) [`progs/src/json.c:58`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/json.c#L58) `static char *js_read_all(const char *name, int *len)`
- `js_new` (function) [`progs/src/json.c:76`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/json.c#L76) `static int js_new(void)`
- `js_skip_ws` (function) [`progs/src/json.c:81`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/json.c#L81) `static void js_skip_ws(void)`
- `js_peek` (function) [`progs/src/json.c:89`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/json.c#L89) `static int js_peek(void)`
- `js_parse_string` (function) [`progs/src/json.c:97`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/json.c#L97) `static int js_parse_string(void)`
- `js_parse_number` (function) [`progs/src/json.c:133`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/json.c#L133) `static int js_parse_number(void)`
- `js_key_match` (function) [`progs/src/json.c:143`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/json.c#L143) `static int js_key_match(int child, const char *key)`
- `js_parse_object` (function) [`progs/src/json.c:147`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/json.c#L147) `static int js_parse_object(void)`
- `js_parse_array` (function) [`progs/src/json.c:182`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/json.c#L182) `static int js_parse_array(void)`
- `js_parse_value` (function) [`progs/src/json.c:211`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/json.c#L211) `static int js_parse_value(void)`
- `js_indent` (function) [`progs/src/json.c:281`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/json.c#L281) `static void js_indent(int n)`
- `js_print_str` (function) [`progs/src/json.c:286`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/json.c#L286) `static void js_print_str(const char *s)`
- `js_print_value` (function) [`progs/src/json.c:303`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/json.c#L303) `static void js_print_value(int node, int depth)`
- `js_find_member` (function) [`progs/src/json.c:347`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/json.c#L347) `static int js_find_member(int obj, const char *key)`
- `js_array_at` (function) [`progs/src/json.c:357`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/json.c#L357) `static int js_array_at(int arr, int idx)`
- `js_query` (function) [`progs/src/json.c:369`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/json.c#L369) `static int js_query(int root, const char *path)`
- `main` (function) [`progs/src/json.c:401`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/json.c#L401) `int main(int argc, char **argv)`

## progs/src/kmem.c
- `syscall3` (function) [`progs/src/kmem.c:7`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/kmem.c#L7) `static long syscall3(long n, long a1, long a2, long a3)` -- Kernel-pointer rejection probe.
- `exit_now` (function) [`progs/src/kmem.c:14`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/kmem.c#L14) `static void exit_now(long code)`

## progs/src/ldhello.c
- `main` (function) [`progs/src/ldhello.c:1`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/ldhello.c#L1) `int main(void)`

## progs/src/lxhello.c
- `lx_syscall3` (function) [`progs/src/lxhello.c:11`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/lxhello.c#L11) `static long lx_syscall3(long n, long a1, long a2, long a3)`
- `lx_strlen` (function) [`progs/src/lxhello.c:23`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/lxhello.c#L23) `static unsigned long lx_strlen(const char *s)`
- `lx_write` (function) [`progs/src/lxhello.c:29`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/lxhello.c#L29) `static void lx_write(const char *s)`
- `lx_write_int` (function) [`progs/src/lxhello.c:33`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/lxhello.c#L33) `static void lx_write_int(long v)`
- `lmain` (function) [`progs/src/lxhello.c:46`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/lxhello.c#L46) `int lmain(long argc, char **argv)` -- static void lx_write_int(long v) { char buf[24]; int i = (int)sizeof(buf); int neg = 0; buf[--i] = 0; if (v < 0) {...

## progs/src/lz4.c
- `kernel` (function) [`progs/src/lz4.c:6`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/lz4.c#L6) `* * The codec lives in the kernel (lz4_kernel.c, the same one MiniFS uses), so * these tools are thin front-ends...`
- `free` (function) [`progs/src/lz4.c:15`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/lz4.c#L15) `void free();`
- `printf` (function) [`progs/src/lz4.c:16`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/lz4.c#L16) `int printf();`
- `strcmp` (function) [`progs/src/lz4.c:17`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/lz4.c#L17) `int strcmp();`
- `strlen` (function) [`progs/src/lz4.c:18`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/lz4.c#L18) `int strlen();`
- `fopen` (function) [`progs/src/lz4.c:19`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/lz4.c#L19) `void *fopen();`
- `fclose` (function) [`progs/src/lz4.c:20`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/lz4.c#L20) `int fclose();`
- `fread` (function) [`progs/src/lz4.c:21`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/lz4.c#L21) `int fread();`
- `fwrite` (function) [`progs/src/lz4.c:22`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/lz4.c#L22) `int fwrite();`
- `fseek` (function) [`progs/src/lz4.c:23`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/lz4.c#L23) `int fseek();`
- `ftell` (function) [`progs/src/lz4.c:24`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/lz4.c#L24) `int ftell();`
- `rewind` (function) [`progs/src/lz4.c:25`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/lz4.c#L25) `void rewind();`
- `lz4_compress` (function) [`progs/src/lz4.c:27`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/lz4.c#L27) `int lz4_compress(char *src, int srclen, char *dst, int dstcap);`
- `lz4_decompress` (function) [`progs/src/lz4.c:28`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/lz4.c#L28) `int lz4_decompress(char *src, int srclen, char *dst, int dstcap);`
- `lz4_has` (function) [`progs/src/lz4.c:39`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/lz4.c#L39) `static int lz4_has(const char *s, const char *needle)`
- `lz4_read_all` (function) [`progs/src/lz4.c:53`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/lz4.c#L53) `static char *lz4_read_all(const char *name, int *len)`
- `lz4_write_all` (function) [`progs/src/lz4.c:70`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/lz4.c#L70) `static int lz4_write_all(const char *name, char *data, int len)`
- `lz4_compress_file` (function) [`progs/src/lz4.c:80`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/lz4.c#L80) `static int lz4_compress_file(const char *src, const char *dst)`
- `lz4_decompress_file` (function) [`progs/src/lz4.c:117`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/lz4.c#L117) `static int lz4_decompress_file(const char *src, const char *dst)`
- `main` (function) [`progs/src/lz4.c:164`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/lz4.c#L164) `int main(int argc, char **argv)`

## progs/src/lzss.c
- `malloc` (function) [`progs/src/lzss.c:13`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/lzss.c#L13) `void *malloc();`
- `free` (function) [`progs/src/lzss.c:14`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/lzss.c#L14) `void free();`
- `printf` (function) [`progs/src/lzss.c:15`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/lzss.c#L15) `int printf();`
- `strcmp` (function) [`progs/src/lzss.c:16`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/lzss.c#L16) `int strcmp();`
- `strlen` (function) [`progs/src/lzss.c:17`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/lzss.c#L17) `int strlen();`
- `fopen` (function) [`progs/src/lzss.c:18`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/lzss.c#L18) `void *fopen();`
- `fclose` (function) [`progs/src/lzss.c:19`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/lzss.c#L19) `int fclose();`
- `fread` (function) [`progs/src/lzss.c:20`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/lzss.c#L20) `int fread();`
- `fwrite` (function) [`progs/src/lzss.c:21`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/lzss.c#L21) `int fwrite();`
- `fseek` (function) [`progs/src/lzss.c:22`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/lzss.c#L22) `int fseek();`
- `ftell` (function) [`progs/src/lzss.c:23`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/lzss.c#L23) `int ftell();`
- `rewind` (function) [`progs/src/lzss.c:24`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/lzss.c#L24) `void rewind();`
- `lz_in_getc` (function) [`progs/src/lzss.c:64`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/lzss.c#L64) `static int lz_in_getc(void)`
- `lz_out_put` (function) [`progs/src/lzss.c:69`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/lzss.c#L69) `static void lz_out_put(int c)`
- `lz_putbit1` (function) [`progs/src/lzss.c:74`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/lzss.c#L74) `static void lz_putbit1(void)`
- `lz_putbit0` (function) [`progs/src/lzss.c:84`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/lzss.c#L84) `static void lz_putbit0(void)`
- `lz_flush_bits` (function) [`progs/src/lzss.c:93`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/lzss.c#L93) `static void lz_flush_bits(void)`
- `lz_out_literal` (function) [`progs/src/lzss.c:97`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/lzss.c#L97) `static void lz_out_literal(int c)`
- `lz_out_pair` (function) [`progs/src/lzss.c:105`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/lzss.c#L105) `static void lz_out_pair(int x, int y)`
- `lz_encode` (function) [`progs/src/lzss.c:118`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/lzss.c#L118) `static int lz_encode(void)`
- `lz_getbit` (function) [`progs/src/lzss.c:173`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/lzss.c#L173) `static int lz_getbit(int n)`
- `lz_decode` (function) [`progs/src/lzss.c:189`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/lzss.c#L189) `static int lz_decode(void)`
- `lz_hdr_put` (function) [`progs/src/lzss.c:218`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/lzss.c#L218) `static void lz_hdr_put(char *h, int size)`
- `lz_hdr_get` (function) [`progs/src/lzss.c:229`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/lzss.c#L229) `static int lz_hdr_get(char *h)`
- `lz_has` (function) [`progs/src/lzss.c:237`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/lzss.c#L237) `static int lz_has(const char *s, const char *needle)`
- `lz_read_all` (function) [`progs/src/lzss.c:251`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/lzss.c#L251) `static char *lz_read_all(const char *name, int *len)`
- `lz_write_all` (function) [`progs/src/lzss.c:268`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/lzss.c#L268) `static int lz_write_all(const char *name, char *data, int len)`
- `lz_compress` (function) [`progs/src/lzss.c:278`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/lzss.c#L278) `static int lz_compress(const char *src, const char *dst)`
- `lz_decompress` (function) [`progs/src/lzss.c:325`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/lzss.c#L325) `static int lz_decompress(const char *src, const char *dst)`
- `main` (function) [`progs/src/lzss.c:397`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/lzss.c#L397) `int main(int argc, char **argv)`

## progs/src/mmreuse.c
- `ENOMEM` (function) [`progs/src/mmreuse.c:3`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/mmreuse.c#L3) `* downward mmap cursor drains until a map fails with ENOMEM (-12);`
- `mmap_anon` (function) [`progs/src/mmreuse.c:7`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/mmreuse.c#L7) `static long mmap_anon(long len)` -- mmap/munmap reclaim stress test.
- `munmap` (function) [`progs/src/mmreuse.c:21`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/mmreuse.c#L21) `static long munmap(long addr, long len)`
- `exit_now` (function) [`progs/src/mmreuse.c:31`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/mmreuse.c#L31) `static void exit_now(long code)`

## progs/src/mprot.c
- `mmap_anon` (function) [`progs/src/mprot.c:11`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/mprot.c#L11) `static long mmap_anon(long len)`
- `mprotect_sys` (function) [`progs/src/mprot.c:25`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/mprot.c#L25) `static long mprotect_sys(long addr, long len, long prot)`
- `write_str` (function) [`progs/src/mprot.c:36`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/mprot.c#L36) `static long write_str(const char *s, long n)`
- `exit_now` (function) [`progs/src/mprot.c:44`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/mprot.c#L44) `static void exit_now(long code)`

## progs/src/mthreads.h
Depends on: [`progs/minios_abi.h`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/minios_abi.h)
Imported by: [`progs/src/fptest.c`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/fptest.c), [`progs/src/scfuzz.c`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/scfuzz.c), [`progs/src/thdemo.c`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/thdemo.c)
- `m_syscall6` (function) [`progs/src/mthreads.h:50`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/mthreads.h#L50) `static inline long m_syscall6(long n, long a, long b, long c)`
- `myield` (function) [`progs/src/mthreads.h:59`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/mthreads.h#L59) `static inline void myield(void)`
- `mfutex_wait` (function) [`progs/src/mthreads.h:63`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/mthreads.h#L63) `static inline long mfutex_wait(volatile int *addr, int val)`
- `mfutex_wake` (function) [`progs/src/mthreads.h:67`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/mthreads.h#L67) `static inline long mfutex_wake(volatile int *addr, int n)`
- `mmutex_init` (function) [`progs/src/mthreads.h:71`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/mthreads.h#L71) `static inline void mmutex_init(mmutex_t *m)`
- `mmutex_lock` (function) [`progs/src/mthreads.h:75`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/mthreads.h#L75) `static inline void mmutex_lock(mmutex_t *m)`
- `mmutex_unlock` (function) [`progs/src/mthreads.h:90`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/mthreads.h#L90) `static inline void mmutex_unlock(mmutex_t *m)`
- `mthread_entry` (function) [`progs/src/mthreads.h:98`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/mthreads.h#L98) `static void mthread_entry(void *p)` -- Thread entry trampoline: runs fn(arg), stores the return, exits 0. * The exit code is always 0; join reads retval...
- `mthread_create` (function) [`progs/src/mthreads.h:117`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/mthreads.h#L117) `static int mthread_create(mthread_t *t, void *(*fn)(void *), void *arg)`
- `mthread_join` (function) [`progs/src/mthreads.h:140`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/mthreads.h#L140) `static int mthread_join(mthread_t t, void **retval)`

## progs/src/mtop.c
- `syscall` (function) [`progs/src/mtop.c:12`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/mtop.c#L12) `* * All system figures come from the MINFO syscall (251): heap used / * free, ramdisk used / cap, MiniFS free /...`
- `putchar` (function) [`progs/src/mtop.c:35`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/mtop.c#L35) `int putchar();`
- `strlen` (function) [`progs/src/mtop.c:36`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/mtop.c#L36) `int strlen();`
- `strcmp` (function) [`progs/src/mtop.c:37`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/mtop.c#L37) `int strcmp();`
- `fopen` (function) [`progs/src/mtop.c:38`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/mtop.c#L38) `void *fopen();`
- `fclose` (function) [`progs/src/mtop.c:39`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/mtop.c#L39) `int fclose();`
- `fread` (function) [`progs/src/mtop.c:40`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/mtop.c#L40) `int fread();`
- `rewind` (function) [`progs/src/mtop.c:41`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/mtop.c#L41) `void rewind();`
- `socket` (function) [`progs/src/mtop.c:42`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/mtop.c#L42) `int socket();`
- `close` (function) [`progs/src/mtop.c:43`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/mtop.c#L43) `int close();`
- `net_dns_resolve` (function) [`progs/src/mtop.c:44`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/mtop.c#L44) `int net_dns_resolve();`
- `sc3` (function) [`progs/src/mtop.c:63`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/mtop.c#L63) `static long sc3(long n, long a1, long a2, long a3)`
- `mtop_time` (function) [`progs/src/mtop.c:72`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/mtop.c#L72) `static long mtop_time(void)`
- `mtop_rtc` (function) [`progs/src/mtop.c:76`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/mtop.c#L76) `static long mtop_rtc(int *h, int *m, int *s)`
- `mtop_key` (function) [`progs/src/mtop.c:80`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/mtop.c#L80) `static long mtop_key(void)`
- `mtop_minfo` (function) [`progs/src/mtop.c:84`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/mtop.c#L84) `static long mtop_minfo(long sel, long *o1, long *o2)`
- `emit` (function) [`progs/src/mtop.c:90`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/mtop.c#L90) `static void emit(char *s)`
- `mtop_quit_key` (function) [`progs/src/mtop.c:94`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/mtop.c#L94) `static int mtop_quit_key(long k)`
- `mtop_clear_ansi` (function) [`progs/src/mtop.c:103`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/mtop.c#L103) `static void mtop_clear_ansi(void)`
- `mtop_clear` (function) [`progs/src/mtop.c:113`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/mtop.c#L113) `static void mtop_clear(void)`
- `mtop_atoi` (function) [`progs/src/mtop.c:117`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/mtop.c#L117) `static int mtop_atoi(char *s)`
- `mtop_putu` (function) [`progs/src/mtop.c:136`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/mtop.c#L136) `static void mtop_putu(long v)`
- `mtop_put2` (function) [`progs/src/mtop.c:158`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/mtop.c#L158) `static void mtop_put2(int v)`
- `mtop_put_kb` (function) [`progs/src/mtop.c:163`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/mtop.c#L163) `static void mtop_put_kb(long kb)`
- `mtop_bar` (function) [`progs/src/mtop.c:179`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/mtop.c#L179) `static void mtop_bar(long v, long max, int w)`
- `mtop_hist_max` (function) [`progs/src/mtop.c:194`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/mtop.c#L194) `static long mtop_hist_max(long *h, int n)`
- `mtop_hist_push` (function) [`progs/src/mtop.c:204`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/mtop.c#L204) `static void mtop_hist_push(long *h, long v)`
- `mtop_spark` (function) [`progs/src/mtop.c:214`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/mtop.c#L214) `static void mtop_spark(long *h, int n)`
- `mtop_mem` (function) [`progs/src/mtop.c:242`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/mtop.c#L242) `static long mtop_mem(long *used, long *freeb, long *total)`
- `mtop_cpu` (function) [`progs/src/mtop.c:253`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/mtop.c#L253) `static long mtop_cpu(long *count, long *busy)`
- `mtop_disk_open` (function) [`progs/src/mtop.c:289`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/mtop.c#L289) `static void mtop_disk_open(void)`
- `mtop_disk_read` (function) [`progs/src/mtop.c:313`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/mtop.c#L313) `static long mtop_disk_read(long *bytes)`
- `mtop_net_probe` (function) [`progs/src/mtop.c:337`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/mtop.c#L337) `static long mtop_net_probe(long *dns_ms, long *sock_ok)`
- `mtop_frame` (function) [`progs/src/mtop.c:355`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/mtop.c#L355) `static void mtop_frame(int n)`
- `main` (function) [`progs/src/mtop.c:531`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/mtop.c#L531) `int main(int argc, char **argv)`

## progs/src/mvrn.c
- `mvrn_sc3` (function) [`progs/src/mvrn.c:9`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/mvrn.c#L9) `static long mvrn_sc3(long n, long a1, long a2, long a3)` -- mvrn -- rename(82) syscall probe.
- `mvrn_write` (function) [`progs/src/mvrn.c:16`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/mvrn.c#L16) `static void mvrn_write(const char *s, unsigned long len)`
- `mvrn_exit` (function) [`progs/src/mvrn.c:20`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/mvrn.c#L20) `static void mvrn_exit(long code)`
- `mvrn_fail` (function) [`progs/src/mvrn.c:24`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/mvrn.c#L24) `static void mvrn_fail(int step)`
- `lmain` (function) [`progs/src/mvrn.c:32`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/mvrn.c#L32) `int lmain(void)`

## progs/src/nx.c
- `write_str` (function) [`progs/src/nx.c:11`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/nx.c#L11) `static long write_str(const char *s, long n)`
- `exit_now` (function) [`progs/src/nx.c:19`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/nx.c#L19) `static void exit_now(long code)`

## progs/src/opl3.c
Depends on: [`kernel/string.c`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/kernel/string.c), [`progs/minios_abi.h`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/minios_abi.h)
Imported by: [`progs/piano/piano.c`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/piano/piano.c)
- `sys_time` (function) [`progs/src/opl3.c:36`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/opl3.c#L36) `static long sys_time(void)`
- `sys_open` (function) [`progs/src/opl3.c:39`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/opl3.c#L39) `static long sys_open(long on)`
- `sys_submit` (function) [`progs/src/opl3.c:42`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/opl3.c#L42) `static long sys_submit(const void *buf, long len)`
- `busy_ms` (function) [`progs/src/opl3.c:46`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/opl3.c#L46) `static void busy_ms(long ms)`
- `opl3_set_instrument` (function) [`progs/src/opl3.c:52`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/opl3.c#L52) `static void opl3_set_instrument(opl3_chip *chip)` -- } static long sys_open(long on) { long r; __asm__ volatile("syscall":"=a"(r):"a"(SYS_SB16_OPEN),"D"(on):"rcx","r11","...
- `opl3_note` (function) [`progs/src/opl3.c:69`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/opl3.c#L69) `static void opl3_note(opl3_chip *chip, unsigned block, unsigned fnum, int on)`
- `render` (function) [`progs/src/opl3.c:77`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/opl3.c#L77) `static void render(opl3_chip *chip, long ms, long *fail)` -- Render `ms` of the current note and stream it to the SB16.
- `main` (function) [`progs/src/opl3.c:107`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/opl3.c#L107) `int main(void)`

## progs/src/pcmap.c
- `sc_open` (function) [`progs/src/pcmap.c:12`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/pcmap.c#L12) `static long sc_open(const char *p)` -- pcmap probe: file-backed MAP_PRIVATE mmap shares text.
- `sc_mmap` (function) [`progs/src/pcmap.c:21`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/pcmap.c#L21) `static long sc_mmap(long len, long prot, long flags, long fd, long off)`
- `sc_write` (function) [`progs/src/pcmap.c:34`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/pcmap.c#L34) `static long sc_write(long fd, const char *s, long n)`
- `sc_exit` (function) [`progs/src/pcmap.c:42`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/pcmap.c#L42) `static void sc_exit(long code)`
- `sc_fnv` (function) [`progs/src/pcmap.c:46`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/pcmap.c#L46) `static unsigned long sc_fnv(const char *p, long n)`
- `sc_hex8` (function) [`progs/src/pcmap.c:56`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/pcmap.c#L56) `static void sc_hex8(unsigned long v, char *out)`
- `sc_munmap` (function) [`progs/src/pcmap.c:65`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/pcmap.c#L65) `static long sc_munmap(long addr, long len)`

## progs/src/pollready.c
- `p_write` (function) [`progs/src/pollready.c:26`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/pollready.c#L26) `static long p_write(long fd, const char *s, long n)`
- `p_strlen` (function) [`progs/src/pollready.c:30`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/pollready.c#L30) `static unsigned long p_strlen(const char *s)`
- `p_puts` (function) [`progs/src/pollready.c:36`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/pollready.c#L36) `static void p_puts(long fd, const char *s)`
- `p_atoi` (function) [`progs/src/pollready.c:40`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/pollready.c#L40) `static int p_atoi(const char *s)`
- `p_parse_ip` (function) [`progs/src/pollready.c:46`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/pollready.c#L46) `static int p_parse_ip(const char *s, unsigned char out[4])`
- `lmain` (function) [`progs/src/pollready.c:63`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/pollready.c#L63) `int lmain(long argc, char **argv)` -- int v = 0; int digits = 0; while (*s >= '0' && *s <= '9') { v = v * 10 + (*s - '0'); s++; digits++; } if (!digits ||...

## progs/src/sbtone.c
Depends on: [`progs/minios_abi.h`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/minios_abi.h)
- `buffers` (function) [`progs/src/sbtone.c:14`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/sbtone.c#L14) `*
 * Exit code is the number of submitted buffers (0 on failure to open).
 */

#include <stdio.h>...`
- `main` (function) [`progs/src/sbtone.c:36`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/sbtone.c#L36) `int main(void)`

## progs/src/scfuzz.c
Depends on: [`progs/src/mthreads.h`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/mthreads.h)
- `guest` (function) [`progs/src/scfuzz.c:7`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/scfuzz.c#L7) `* the guest (the BDD timeout then talks). All fuzz maps stay inside
 * one private 4 MB arena (pa...`
- `sc_mprotect` (function) [`progs/src/scfuzz.c:38`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/scfuzz.c#L38) `static long sc_mprotect(long addr, long len, long prot)`
- `sc_munmap` (function) [`progs/src/scfuzz.c:49`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/scfuzz.c#L49) `static long sc_munmap(long addr, long len)`
- `sc_write` (function) [`progs/src/scfuzz.c:53`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/scfuzz.c#L53) `static long sc_write(long fd, const char *s, long n)`
- `sc_exit` (function) [`progs/src/scfuzz.c:61`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/scfuzz.c#L61) `static void sc_exit(long code)`
- `sc_rng` (function) [`progs/src/scfuzz.c:67`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/scfuzz.c#L67) `static unsigned long sc_rng(unsigned long *s)`
- `sc_fold` (function) [`progs/src/scfuzz.c:76`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/scfuzz.c#L76) `static unsigned long sc_fold(unsigned long h, unsigned long v)`
- `sc_hex8` (function) [`progs/src/scfuzz.c:88`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/scfuzz.c#L88) `static void sc_hex8(unsigned long v, char *out)`
- `sc_worker` (function) [`progs/src/scfuzz.c:97`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/scfuzz.c#L97) `static unsigned long sc_worker(int me, unsigned long seed)`
- `sc_thread1` (function) [`progs/src/scfuzz.c:154`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/scfuzz.c#L154) `static void *sc_thread1(void *arg)`

## progs/src/shell.py
Depends on: [`progs/lua/minios.c`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/lua/minios.c)
- `run_capture` (function) [`progs/src/shell.py:20`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/shell.py#L20) `def run_capture(cmd, args)`
- `expand` (function) [`progs/src/shell.py:30`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/shell.py#L30) `def expand(line, env)`
- `main` (function) [`progs/src/shell.py:36`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/shell.py#L36) `def main()`

## progs/src/spin.c
- `lx_syscall3` (function) [`progs/src/spin.c:11`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/spin.c#L11) `static long lx_syscall3(long n, long a1, long a2, long a3)`
- `lx_strlen` (function) [`progs/src/spin.c:20`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/spin.c#L20) `static unsigned long lx_strlen(const char *s)`
- `lx_write` (function) [`progs/src/spin.c:26`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/spin.c#L26) `static void lx_write(const char *s)`
- `lx_write_int` (function) [`progs/src/spin.c:30`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/spin.c#L30) `static void lx_write_int(long v)`
- `lx_atoi` (function) [`progs/src/spin.c:42`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/spin.c#L42) `static long lx_atoi(const char *s)`
- `spin_u32` (function) [`progs/src/spin.c:66`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/spin.c#L66) `static void spin_u32(unsigned char *d, unsigned long v)`
- `spin_hdr` (function) [`progs/src/spin.c:73`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/spin.c#L73) `static void spin_hdr(unsigned char *d, unsigned long id, unsigned long op,
        unsigned long ...`
- `spin_box_ok` (function) [`progs/src/spin.c:82`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/spin.c#L82) `static int spin_box_ok(const char *box)`
- `spin_hex8` (function) [`progs/src/spin.c:95`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/spin.c#L95) `static void spin_hex8(unsigned int v, char *dst)`
- `spin_write_all` (function) [`progs/src/spin.c:104`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/spin.c#L104) `static long spin_write_all(long fd, const unsigned char *buf, long len)`
- `spin_emit` (function) [`progs/src/spin.c:114`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/spin.c#L114) `static int spin_emit(const char *box, unsigned int seq,
        const unsigned char *msg, long mlen)`
- `spin_raw_file` (function) [`progs/src/spin.c:145`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/spin.c#L145) `static int spin_raw_file(const char *box)`
- `spin_pixels` (function) [`progs/src/spin.c:169`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/spin.c#L169) `static void spin_pixels(long off)`
- `spin_wl` (function) [`progs/src/spin.c:181`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/spin.c#L181) `static int spin_wl(const char *box, const char *narg)`
- `lmain` (function) [`progs/src/spin.c:225`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/spin.c#L225) `int lmain(long argc, char **argv)`

## progs/src/thdemo.c
Depends on: [`progs/minios_abi.h`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/minios_abi.h), [`progs/src/mthreads.h`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/mthreads.h)
- `threads` (function) [`progs/src/thdemo.c:3`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/thdemo.c#L3) `* * Ten threads (1 main + 5 producers + 4 consumers) share one address * space through thread_spawn (MiniOS syscall...`
- `producer` (function) [`progs/src/thdemo.c:36`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/thdemo.c#L36) `static void *producer(void *p)`
- `consumer` (function) [`progs/src/thdemo.c:57`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/thdemo.c#L57) `static void *consumer(void *p)`
- `main` (function) [`progs/src/thdemo.c:82`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/thdemo.c#L82) `int main(void)`

## progs/src/w1.c
- `write` (function) [`progs/src/w1.c:1`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/w1.c#L1) `int write(int fd, char *buf, int n);`
- `main` (function) [`progs/src/w1.c:3`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/src/w1.c#L3) `int main(void)`

## progs/tls_u/tls_u_main.c
Depends on: [`headers/tls.h`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/tls.h), [`headers/tls_port.h`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/tls_port.h), [`kernel/string.c`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/kernel/string.c)
- `syscall` (function) [`progs/tls_u/tls_u_main.c:10`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/tls_u/tls_u_main.c#L10) `* the MiniOS DNS syscall (200, sig 0: error-check only, sends nothing).
 * The kernel keeps servi...`
- `parse_port` (function) [`progs/tls_u/tls_u_main.c:47`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/tls_u/tls_u_main.c#L47) `static int parse_port(const char *s)` -- Strict port parser (clang-tidy cert-err34-c: atoi reports no errors, so "abc" and overflow both become 0 and fail...
- `main` (function) [`progs/tls_u/tls_u_main.c:61`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/tls_u/tls_u_main.c#L61) `int main(int argc, char **argv)`

## progs/tls_u/tls_u_port.c
Depends on: [`kernel/string.c`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/kernel/string.c), [`kernel/time.c`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/kernel/time.c)
- `sockets` (function) [`progs/tls_u/tls_u_port.c:5`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/tls_u/tls_u_port.c#L5) `* sockets: on the host they are host sockets (used by the
 * openssl-s_server interop test), insi...`
- `tls_u_recv` (function) [`progs/tls_u/tls_u_port.c:39`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/tls_u/tls_u_port.c#L39) `int tls_u_recv(int fd, char *buf, int len)`
- `tls_u_recv_timeout` (function) [`progs/tls_u/tls_u_port.c:44`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/tls_u/tls_u_port.c#L44) `int tls_u_recv_timeout(int fd, char *buf, int len, unsigned long ms)`
- `tls_u_close` (function) [`progs/tls_u/tls_u_port.c:55`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/tls_u/tls_u_port.c#L55) `void tls_u_close(int fd)`
- `tls_free_fd` (function) [`progs/tls_u/tls_u_port.c:66`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/tls_u/tls_u_port.c#L66) `void tls_free_fd(int fd);` -- Session-aware close for multi-fetch processes (freedom follows redirects and linked stylesheets, reusing the lowest...
- `tls_close` (function) [`progs/tls_u/tls_u_port.c:67`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/tls_u/tls_u_port.c#L67) `void tls_close(int fd)` -- Session-aware close for multi-fetch processes (freedom follows redirects and linked stylesheets, reusing the lowest...
- `tls_now_days` (function) [`progs/tls_u/tls_u_port.c:72`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/tls_u/tls_u_port.c#L72) `long tls_now_days(void)`
- `tls_random` (function) [`progs/tls_u/tls_u_port.c:78`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/tls_u/tls_u_port.c#L78) `void tls_random(unsigned char *out, unsigned len)`
- `u_raw_syscall3` (function) [`progs/tls_u/tls_u_port.c:99`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/tls_u/tls_u_port.c#L99) `static long u_raw_syscall3(long n, long a1, long a2, long a3)`
- `parse_quad` (function) [`progs/tls_u/tls_u_port.c:122`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/tls_u/tls_u_port.c#L122) `static int parse_quad(const char *s, unsigned *ip_out)` -- Strict dotted-quad parser (clang-tidy cert-err34-c: sscanf %u has undefined overflow and accepts whitespace/sign, so...
- `tls_u_resolve` (function) [`progs/tls_u/tls_u_port.c:147`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/tls_u/tls_u_port.c#L147) `int tls_u_resolve(const char *host, unsigned *ip_out)`
- `answer` (function) [`progs/tls_u/tls_u_port.c:163`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/tls_u/tls_u_port.c#L163) `* answer (some resolvers go IPv6-only on the first query). */ memset(&hints, 0, sizeof(hints));`
- `net_dns_resolve` (function) [`progs/tls_u/tls_u_port.c:183`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/tls_u/tls_u_port.c#L183) `int net_dns_resolve(const char *host)` -- freedom's resolver name: kernel DNS value semantics (u32 host order, * -1 on failure).

## progs/topogpt3/topogpt3.c
Depends on: [`kernel/string.c`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/kernel/string.c)
- `printf` (function) [`progs/topogpt3/topogpt3.c:28`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L28) `extern int printf(const char *, ...);`
- `fprintf` (function) [`progs/topogpt3/topogpt3.c:29`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L29) `extern int fprintf(FILE *, const char *, ...);`
- `sprintf` (function) [`progs/topogpt3/topogpt3.c:30`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L30) `extern int sprintf(char *, const char *, ...);`
- `snprintf` (function) [`progs/topogpt3/topogpt3.c:31`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L31) `extern int snprintf(char *, unsigned long, const char *, ...);`
- `puts` (function) [`progs/topogpt3/topogpt3.c:32`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L32) `extern int puts(const char *);`
- `putchar` (function) [`progs/topogpt3/topogpt3.c:33`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L33) `extern int putchar(int);`
- `fputc` (function) [`progs/topogpt3/topogpt3.c:34`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L34) `extern int fputc(int, FILE *);`
- `fputs` (function) [`progs/topogpt3/topogpt3.c:35`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L35) `extern int fputs(const char *, FILE *);`
- `fopen` (function) [`progs/topogpt3/topogpt3.c:36`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L36) `extern FILE *fopen(const char *, const char *);`
- `fclose` (function) [`progs/topogpt3/topogpt3.c:37`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L37) `extern int fclose(FILE *);`
- `fread` (function) [`progs/topogpt3/topogpt3.c:38`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L38) `extern unsigned long fread(void *, unsigned long, unsigned long, FILE *);`
- `fwrite` (function) [`progs/topogpt3/topogpt3.c:39`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L39) `extern unsigned long fwrite(const void *, unsigned long, unsigned long, FILE *);`
- `fseek` (function) [`progs/topogpt3/topogpt3.c:40`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L40) `extern int fseek(FILE *, long, int);`
- `ftell` (function) [`progs/topogpt3/topogpt3.c:41`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L41) `extern long ftell(FILE *);`
- `fflush` (function) [`progs/topogpt3/topogpt3.c:42`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L42) `extern int fflush(FILE *);`
- `malloc` (function) [`progs/topogpt3/topogpt3.c:47`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L47) `extern void *malloc(unsigned long);` -- define NULL ((void*)0) define SEEK_SET 0 define SEEK_CUR 1 define SEEK_END 2
- `free` (function) [`progs/topogpt3/topogpt3.c:48`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L48) `extern void free(void *);`
- `memcpy` (function) [`progs/topogpt3/topogpt3.c:49`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L49) `extern void *memcpy(void *, const void *, unsigned long);`
- `memset` (function) [`progs/topogpt3/topogpt3.c:50`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L50) `extern void *memset(void *, int, unsigned long);`
- `strcmp` (function) [`progs/topogpt3/topogpt3.c:51`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L51) `extern int strcmp(const char *, const char *);`
- `strncmp` (function) [`progs/topogpt3/topogpt3.c:52`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L52) `extern int strncmp(const char *, const char *, unsigned long);`
- `strlen` (function) [`progs/topogpt3/topogpt3.c:53`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L53) `extern unsigned long strlen(const char *);`
- `strstr` (function) [`progs/topogpt3/topogpt3.c:54`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L54) `extern char *strstr(const char *, const char *);`
- `tg_exp` (function) [`progs/topogpt3/topogpt3.c:114`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L114) `static float tg_exp(float x)`
- `tg_tanh` (function) [`progs/topogpt3/topogpt3.c:128`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L128) `static float tg_tanh(float x)`
- `tg_sin` (function) [`progs/topogpt3/topogpt3.c:135`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L135) `static float tg_sin(float x)`
- `tg_cos` (function) [`progs/topogpt3/topogpt3.c:144`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L144) `static float tg_cos(float x)`
- `tg_fabs` (function) [`progs/topogpt3/topogpt3.c:148`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L148) `static float tg_fabs(float x)`
- `tg_log` (function) [`progs/topogpt3/topogpt3.c:152`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L152) `static float tg_log(float x)`
- `tg_fmax` (function) [`progs/topogpt3/topogpt3.c:164`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L164) `static float tg_fmax(float a, float b)`
- `tg_fmin` (function) [`progs/topogpt3/topogpt3.c:168`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L168) `static float tg_fmin(float a, float b)`
- `load_vocab` (function) [`progs/topogpt3/topogpt3.c:255`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L255) `static void load_vocab(const char *path)`
- `build_torus_graph` (function) [`progs/topogpt3/topogpt3.c:296`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L296) `static void build_torus_graph(void)`
- `precompute_rope` (function) [`progs/topogpt3/topogpt3.c:327`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L327) `static void precompute_rope(void)`
- `matvec` (function) [`progs/topogpt3/topogpt3.c:359`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L359) `static void matvec(const float *W, const float *x, float *y, int rows, int cols)`
- `matvec_bias` (function) [`progs/topogpt3/topogpt3.c:370`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L370) `static void matvec_bias(const float *W, const float *b, const float *x, float *y,
               ...`
- `rmsnorm` (function) [`progs/topogpt3/topogpt3.c:382`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L382) `static void rmsnorm(const float *x, const float *w, float *y, int d)`
- `softmax` (function) [`progs/topogpt3/topogpt3.c:391`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L391) `static void softmax(float *x, int n)`
- `gelu` (function) [`progs/topogpt3/topogpt3.c:400`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L400) `static void gelu(float *x, int n)`
- `silu` (function) [`progs/topogpt3/topogpt3.c:410`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L410) `static void silu(float *x, int n)`
- `swiglu` (function) [`progs/topogpt3/topogpt3.c:418`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L418) `static void swiglu(const float *gate_w, const float *up_w, const float *down_w,
                 ...`
- `quat_normalize` (function) [`progs/topogpt3/topogpt3.c:435`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L435) `static void quat_normalize(float *q)`
- `quat_hamilton` (function) [`progs/topogpt3/topogpt3.c:440`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L440) `static void quat_hamilton(const float *a, const float *b, float *c)`
- `quat_linear` (function) [`progs/topogpt3/topogpt3.c:448`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L448) `static void quat_linear(const float *Ww, const float *Wx, const float *Wy, const float *Wz,
     ...` -- static void quat_normalize(float *q) { float n = tg_sqrt(q[0]*q[0] + q[1]*q[1] + q[2]*q[2] + q[3]*q[3]); if (n >...
- `ifft_radix2` (function) [`progs/topogpt3/topogpt3.c:505`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L505) `static void ifft_radix2(float *real, float *imag, int n)`
- `rfft` (function) [`progs/topogpt3/topogpt3.c:513`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L513) `static void rfft(const float *x, float *Xr, float *Xi, int n)` -- cur_r = nr; } } } } static void ifft_radix2(float *real, float *imag, int n) { int i; for (i = 0; i < n; i++)...
- `irfft` (function) [`progs/topogpt3/topogpt3.c:522`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L522) `static void irfft(const float *Xr, const float *Xi, float *x, int n)` -- fft_radix2(real, imag, n); for (i = 0; i < n; i++) { real[i] /= (float)n; imag[i] = -imag[i] / (float)n; } } /* Real...
- `filter1d` (function) [`progs/topogpt3/topogpt3.c:537`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L537) `static void filter1d(const float *x, const float *kr, const float *ki,
                      floa...`
- `ifft2d` (function) [`progs/topogpt3/topogpt3.c:580`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L580) `static void ifft2d(float *data_r, float *data_i, int h, int w)`
- `rfft2d_real` (function) [`progs/topogpt3/topogpt3.c:602`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L602) `static void rfft2d_real(const float *data, float *out_r, float *out_i,
                         i...` -- ifft_radix2(row_re, row_im, w); for (c = 0; c < w; c++) { re[r*w+c] = row_re[c]; im[r*w+c] = row_im[c]; } } /* IFFT...
- `irfft2d` (function) [`progs/topogpt3/topogpt3.c:629`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L629) `static void irfft2d(const float *in_r, const float *in_i, float *out,
                     int h,...` -- for (r = 0; r < h; r++) { col_re[r] = re[r*w+c]; col_im[r] = im[r*w+c]; } fft_radix2(col_re, col_im, h); for (r = 0...
- `cmul` (function) [`progs/topogpt3/topogpt3.c:664`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L664) `static void cmul(float ar, float ai, float cr, float di, float *rr, float *ri)`
- `spectral_contract` (function) [`progs/topogpt3/topogpt3.c:670`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L670) `static void spectral_contract(const float *Wr, const float *Wi,
                               co...`
- `quat_spectral_layer_2d` (function) [`progs/topogpt3/topogpt3.c:695`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L695) `static void quat_spectral_layer_2d(
    const float *x, float *y,
    const float *kr_w, const fl...`
- `spectral_ae_encode` (function) [`progs/topogpt3/topogpt3.c:785`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L785) `static void spectral_ae_encode(const float *x, float *z, const LayerWeights *lw)`
- `spectral_ae_decode` (function) [`progs/topogpt3/topogpt3.c:793`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L793) `static void spectral_ae_decode(const float *z, float *x, const LayerWeights *lw)`
- `process_torus_grid` (function) [`progs/topogpt3/topogpt3.c:800`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L800) `static void process_torus_grid(const float *grid, float *out, const LayerWeights *lw)`
- `torus_soft_assign` (function) [`progs/topogpt3/topogpt3.c:821`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L821) `static void torus_soft_assign(const float *phi1, const float *phi2,
                             ...`
- `message_passing` (function) [`progs/topogpt3/topogpt3.c:843`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L843) `static void message_passing(const float *node_feat, float *out,
                             cons...`
- `torus_brain_forward` (function) [`progs/topogpt3/topogpt3.c:888`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L888) `static void torus_brain_forward(const float *x, float *out, float *recon_loss,
                  ...`
- `attention_forward` (function) [`progs/topogpt3/topogpt3.c:978`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L978) `static void attention_forward(const float *x, float *out, int layer_idx, int pos, int total_kv_co...`
- `moe_forward` (function) [`progs/topogpt3/topogpt3.c:1078`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L1078) `static void moe_forward(const float *x, float *out, const LayerWeights *lw)`
- `forward` (function) [`progs/topogpt3/topogpt3.c:1128`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L1128) `static void forward(const int *token_ids, int seq_len, float *logits_out)`
- `tokenize_string` (function) [`progs/topogpt3/topogpt3.c:1195`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L1195) `static int tokenize_string(const char *text, int *tokens, int max_tokens)`
- `apply_temperature` (function) [`progs/topogpt3/topogpt3.c:1210`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L1210) `static void apply_temperature(float *logits, int n, float temp)`
- `apply_repetition_penalty` (function) [`progs/topogpt3/topogpt3.c:1216`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L1216) `static void apply_repetition_penalty(float *logits, int n, const int *tokens,
                   ...`
- `apply_top_k` (function) [`progs/topogpt3/topogpt3.c:1229`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L1229) `static void apply_top_k(float *logits, int n, int k)`
- `sample` (function) [`progs/topogpt3/topogpt3.c:1248`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L1248) `static int sample(const float *logits, int n)`
- `load_weights` (function) [`progs/topogpt3/topogpt3.c:1282`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L1282) `static int load_weights(const char *path)`
- `load_weights_fp16` (function) [`progs/topogpt3/topogpt3.c:1452`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L1452) `static int load_weights_fp16(const char *path)`
- `load_weights_auto` (function) [`progs/topogpt3/topogpt3.c:1583`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L1583) `static int load_weights_auto(const char *path)` -- printf("  Layer %d loaded\n", i); } READ_TENSOR16(W.final_norm, D_MODEL); #undef SKIP_TENSOR16 #undef READ_TENSOR16...
- `time_now_ms` (function) [`progs/topogpt3/topogpt3.c:1600`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L1600) `static double time_now_ms(void)`
- `decode_token` (function) [`progs/topogpt3/topogpt3.c:1614`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L1614) `static void decode_token(int tid)`
- `load_token_file` (function) [`progs/topogpt3/topogpt3.c:1629`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L1629) `static int load_token_file(const char *path, int *out_ids, int max_ids)` -- if (tid < 256) { /* Map GPT-2 byte-level encoding back to original byte int n = tid; if (n < 94) n += 33; else if (n...
- `decode_token_tiktoken` (function) [`progs/topogpt3/topogpt3.c:1652`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L1652) `static void decode_token_tiktoken(int tid)` -- if (fread(&n, 4, 1, f) != 1) { fclose(f); return 0; } if (n > (unsigned)max_ids) n = max_ids; int count = (int)n...
- `generate_tokens` (function) [`progs/topogpt3/topogpt3.c:1661`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L1661) `static void generate_tokens(int *prompt_tokens, int n_prompt, int max_new_tokens,
               ...`
- `generate` (function) [`progs/topogpt3/topogpt3.c:1725`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L1725) `static void generate(const char *prompt, int max_new_tokens, float temperature,
                 ...`
- `interactive_mode` (function) [`progs/topogpt3/topogpt3.c:1736`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L1736) `static void interactive_mode(void)`
- `print_help` (function) [`progs/topogpt3/topogpt3.c:1850`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L1850) `static void print_help(void)`
- `main` (function) [`progs/topogpt3/topogpt3.c:1885`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/progs/topogpt3/topogpt3.c#L1885) `int main(int argc, char **argv)`


Next: [API_p18.md](Agent-API_p18)
