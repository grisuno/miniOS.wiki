# Symbols (page 23 of 26)
Previous: [SYMBOLS_p22.md](Agent-SYMBOLS_p22)

| Symbol | Kind | File:Line | Signature |
|--------|------|-----------|-----------|
| `lxtls_step` | function | [`progs/src/lxtls.c:65`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lxtls.c#L65) | `static int lxtls_step(const char *name, int ok)` |
| `main` | function | [`progs/src/lxtls.c:87`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lxtls.c#L87) | `int main(int argc, char **argv)` |
| `LZ4_BOUND_DEN` | macro | [`progs/src/lz4.c:31`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lz4.c#L31) | `#define LZ4_BOUND_DEN` |
| `LZ4_BOUND_SLACK` | macro | [`progs/src/lz4.c:32`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lz4.c#L32) | `#define LZ4_BOUND_SLACK` |
| `LZ4_EXIT_FAIL` | macro | [`progs/src/lz4.c:37`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lz4.c#L37) | `#define LZ4_EXIT_FAIL` |
| `LZ4_HDR_SIZE` | macro | [`progs/src/lz4.c:30`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lz4.c#L30) | `#define LZ4_HDR_SIZE` |
| `LZ4_MAX_BLOCK` | macro | [`progs/src/lz4.c:33`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lz4.c#L33) | `#define LZ4_MAX_BLOCK` |
| `LZ4_SEEK_END` | macro | [`progs/src/lz4.c:35`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lz4.c#L35) | `#define LZ4_SEEK_END` |
| `fclose` | function | [`progs/src/lz4.c:20`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lz4.c#L20) | `int fclose();` |
| `fopen` | function | [`progs/src/lz4.c:19`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lz4.c#L19) | `void *fopen();` |
| `fread` | function | [`progs/src/lz4.c:21`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lz4.c#L21) | `int fread();` |
| `free` | function | [`progs/src/lz4.c:15`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lz4.c#L15) | `void free();` |
| `fseek` | function | [`progs/src/lz4.c:23`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lz4.c#L23) | `int fseek();` |
| `ftell` | function | [`progs/src/lz4.c:24`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lz4.c#L24) | `int ftell();` |
| `fwrite` | function | [`progs/src/lz4.c:22`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lz4.c#L22) | `int fwrite();` |
| `kernel` | function | [`progs/src/lz4.c:6`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lz4.c#L6) | `* * The codec lives in the kernel (lz4_kernel.c, the same one MiniFS uses), so * these tools are thin front-ends...` |
| `lz4_compress` | function | [`progs/src/lz4.c:27`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lz4.c#L27) | `int lz4_compress(char *src, int srclen, char *dst, int dstcap);` |
| `lz4_compress_file` | function | [`progs/src/lz4.c:80`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lz4.c#L80) | `static int lz4_compress_file(const char *src, const char *dst)` |
| `lz4_decompress` | function | [`progs/src/lz4.c:28`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lz4.c#L28) | `int lz4_decompress(char *src, int srclen, char *dst, int dstcap);` |
| `lz4_decompress_file` | function | [`progs/src/lz4.c:117`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lz4.c#L117) | `static int lz4_decompress_file(const char *src, const char *dst)` |
| `lz4_has` | function | [`progs/src/lz4.c:39`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lz4.c#L39) | `static int lz4_has(const char *s, const char *needle)` |
| `lz4_read_all` | function | [`progs/src/lz4.c:53`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lz4.c#L53) | `static char *lz4_read_all(const char *name, int *len)` |
| `lz4_write_all` | function | [`progs/src/lz4.c:70`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lz4.c#L70) | `static int lz4_write_all(const char *name, char *data, int len)` |
| `main` | function | [`progs/src/lz4.c:164`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lz4.c#L164) | `int main(int argc, char **argv)` |
| `printf` | function | [`progs/src/lz4.c:16`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lz4.c#L16) | `int printf();` |
| `rewind` | function | [`progs/src/lz4.c:25`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lz4.c#L25) | `void rewind();` |
| `strcmp` | function | [`progs/src/lz4.c:17`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lz4.c#L17) | `int strcmp();` |
| `strlen` | function | [`progs/src/lz4.c:18`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lz4.c#L18) | `int strlen();` |
| `LZSS_EI` | macro | [`progs/src/lzss.c:26`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lzss.c#L26) | `#define LZSS_EI` |
| `LZSS_EJ` | macro | [`progs/src/lzss.c:27`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lzss.c#L27) | `#define LZSS_EJ` |
| `LZSS_ENC_SLACK` | macro | [`progs/src/lzss.c:39`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lzss.c#L39) | `#define LZSS_ENC_SLACK` |
| `LZSS_ERR_NONE` | macro | [`progs/src/lzss.c:45`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lzss.c#L45) | `#define LZSS_ERR_NONE` |
| `LZSS_ERR_OVERFLOW` | macro | [`progs/src/lzss.c:46`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lzss.c#L46) | `#define LZSS_ERR_OVERFLOW` |
| `LZSS_EXIT_FAIL` | macro | [`progs/src/lzss.c:48`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lzss.c#L48) | `#define LZSS_EXIT_FAIL` |
| `LZSS_EXPAND_DEN` | macro | [`progs/src/lzss.c:41`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lzss.c#L41) | `#define LZSS_EXPAND_DEN` |
| `LZSS_EXPAND_NUM` | macro | [`progs/src/lzss.c:40`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lzss.c#L40) | `#define LZSS_EXPAND_NUM` |
| `LZSS_F` | macro | [`progs/src/lzss.c:30`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lzss.c#L30) | `#define LZSS_F` |
| `LZSS_HDR_SIZE` | macro | [`progs/src/lzss.c:37`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lzss.c#L37) | `#define LZSS_HDR_SIZE` |
| `LZSS_MAGIC0` | macro | [`progs/src/lzss.c:33`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lzss.c#L33) | `#define LZSS_MAGIC0` |
| `LZSS_MAGIC1` | macro | [`progs/src/lzss.c:34`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lzss.c#L34) | `#define LZSS_MAGIC1` |
| `LZSS_MAGIC2` | macro | [`progs/src/lzss.c:35`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lzss.c#L35) | `#define LZSS_MAGIC2` |
| `LZSS_MAGIC3` | macro | [`progs/src/lzss.c:36`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lzss.c#L36) | `#define LZSS_MAGIC3` |
| `LZSS_N` | macro | [`progs/src/lzss.c:29`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lzss.c#L29) | `#define LZSS_N` |
| `LZSS_P` | macro | [`progs/src/lzss.c:28`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lzss.c#L28) | `#define LZSS_P` |
| `LZSS_SEEK_END` | macro | [`progs/src/lzss.c:43`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lzss.c#L43) | `#define LZSS_SEEK_END` |
| `LZSS_WIN` | macro | [`progs/src/lzss.c:31`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lzss.c#L31) | `#define LZSS_WIN` |
| `fclose` | function | [`progs/src/lzss.c:19`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lzss.c#L19) | `int fclose();` |
| `fopen` | function | [`progs/src/lzss.c:18`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lzss.c#L18) | `void *fopen();` |
| `fread` | function | [`progs/src/lzss.c:20`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lzss.c#L20) | `int fread();` |
| `free` | function | [`progs/src/lzss.c:14`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lzss.c#L14) | `void free();` |
| `fseek` | function | [`progs/src/lzss.c:22`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lzss.c#L22) | `int fseek();` |
| `ftell` | function | [`progs/src/lzss.c:23`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lzss.c#L23) | `int ftell();` |
| `fwrite` | function | [`progs/src/lzss.c:21`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lzss.c#L21) | `int fwrite();` |
| `lz_compress` | function | [`progs/src/lzss.c:278`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lzss.c#L278) | `static int lz_compress(const char *src, const char *dst)` |
| `lz_decode` | function | [`progs/src/lzss.c:189`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lzss.c#L189) | `static int lz_decode(void)` |
| `lz_decompress` | function | [`progs/src/lzss.c:325`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lzss.c#L325) | `static int lz_decompress(const char *src, const char *dst)` |
| `lz_encode` | function | [`progs/src/lzss.c:118`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lzss.c#L118) | `static int lz_encode(void)` |
| `lz_flush_bits` | function | [`progs/src/lzss.c:93`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lzss.c#L93) | `static void lz_flush_bits(void)` |
| `lz_getbit` | function | [`progs/src/lzss.c:173`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lzss.c#L173) | `static int lz_getbit(int n)` |
| `lz_has` | function | [`progs/src/lzss.c:237`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lzss.c#L237) | `static int lz_has(const char *s, const char *needle)` |
| `lz_hdr_get` | function | [`progs/src/lzss.c:229`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lzss.c#L229) | `static int lz_hdr_get(char *h)` |
| `lz_hdr_put` | function | [`progs/src/lzss.c:218`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lzss.c#L218) | `static void lz_hdr_put(char *h, int size)` |
| `lz_in_getc` | function | [`progs/src/lzss.c:64`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lzss.c#L64) | `static int lz_in_getc(void)` |
| `lz_out_literal` | function | [`progs/src/lzss.c:97`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lzss.c#L97) | `static void lz_out_literal(int c)` |
| `lz_out_pair` | function | [`progs/src/lzss.c:105`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lzss.c#L105) | `static void lz_out_pair(int x, int y)` |
| `lz_out_put` | function | [`progs/src/lzss.c:69`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lzss.c#L69) | `static void lz_out_put(int c)` |
| `lz_putbit0` | function | [`progs/src/lzss.c:84`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lzss.c#L84) | `static void lz_putbit0(void)` |
| `lz_putbit1` | function | [`progs/src/lzss.c:74`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lzss.c#L74) | `static void lz_putbit1(void)` |
| `lz_read_all` | function | [`progs/src/lzss.c:251`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lzss.c#L251) | `static char *lz_read_all(const char *name, int *len)` |
| `lz_write_all` | function | [`progs/src/lzss.c:268`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lzss.c#L268) | `static int lz_write_all(const char *name, char *data, int len)` |
| `main` | function | [`progs/src/lzss.c:397`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lzss.c#L397) | `int main(int argc, char **argv)` |
| `malloc` | function | [`progs/src/lzss.c:13`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lzss.c#L13) | `void *malloc();` |
| `printf` | function | [`progs/src/lzss.c:15`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lzss.c#L15) | `int printf();` |
| `rewind` | function | [`progs/src/lzss.c:24`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lzss.c#L24) | `void rewind();` |
| `strcmp` | function | [`progs/src/lzss.c:16`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lzss.c#L16) | `int strcmp();` |
| `strlen` | function | [`progs/src/lzss.c:17`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/lzss.c#L17) | `int strlen();` |
| `ENOMEM` | function | [`progs/src/mmreuse.c:3`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mmreuse.c#L3) | `* downward mmap cursor drains until a map fails with ENOMEM (-12);` |
| `_start` | function | [`progs/src/mmreuse.c:35`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mmreuse.c#L35) | `void _start(void)` |
| `exit_now` | function | [`progs/src/mmreuse.c:31`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mmreuse.c#L31) | `static void exit_now(long code)` |
| `mmap_anon` | function | [`progs/src/mmreuse.c:7`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mmreuse.c#L7) | `static long mmap_anon(long len)` |
| `munmap` | function | [`progs/src/mmreuse.c:21`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mmreuse.c#L21) | `static long munmap(long addr, long len)` |
| `_start` | function | [`progs/src/mprot.c:48`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mprot.c#L48) | `void _start(void)` |
| `exit_now` | function | [`progs/src/mprot.c:44`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mprot.c#L44) | `static void exit_now(long code)` |
| `mmap_anon` | function | [`progs/src/mprot.c:11`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mprot.c#L11) | `static long mmap_anon(long len)` |
| `mprotect_sys` | function | [`progs/src/mprot.c:25`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mprot.c#L25) | `static long mprotect_sys(long addr, long len, long prot)` |
| `write_str` | function | [`progs/src/mprot.c:36`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mprot.c#L36) | `static long write_str(const char *s, long n)` |
| `MMUTEX_CONTENDED` | macro | [`progs/src/mthreads.h:33`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mthreads.h#L33) | `#define MMUTEX_CONTENDED` |
| `MMUTEX_FREE` | macro | [`progs/src/mthreads.h:31`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mthreads.h#L31) | `#define MMUTEX_FREE` |
| `MMUTEX_HELD` | macro | [`progs/src/mthreads.h:32`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mthreads.h#L32) | `#define MMUTEX_HELD` |
| `MMUTEX_SPINS` | macro | [`progs/src/mthreads.h:34`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mthreads.h#L34) | `#define MMUTEX_SPINS` |
| `MTHREADS_H` | macro | [`progs/src/mthreads.h:24`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mthreads.h#L24) | `#define MTHREADS_H` |
| `MTHREAD_MAX` | macro | [`progs/src/mthreads.h:29`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mthreads.h#L29) | `#define MTHREAD_MAX` |
| `MTHREAD_STACK_SZ` | macro | [`progs/src/mthreads.h:28`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mthreads.h#L28) | `#define MTHREAD_STACK_SZ` |
| `m_syscall6` | function | [`progs/src/mthreads.h:50`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mthreads.h#L50) | `static inline long m_syscall6(long n, long a, long b, long c)` |
| `mfutex_wait` | function | [`progs/src/mthreads.h:63`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mthreads.h#L63) | `static inline long mfutex_wait(volatile int *addr, int val)` |
| `mfutex_wake` | function | [`progs/src/mthreads.h:67`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mthreads.h#L67) | `static inline long mfutex_wake(volatile int *addr, int n)` |
| `mmutex_init` | function | [`progs/src/mthreads.h:71`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mthreads.h#L71) | `static inline void mmutex_init(mmutex_t *m)` |
| `mmutex_lock` | function | [`progs/src/mthreads.h:75`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mthreads.h#L75) | `static inline void mmutex_lock(mmutex_t *m)` |
| `mmutex_t` | struct | [`progs/src/mthreads.h:38`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mthreads.h#L38) | `` |
| `mmutex_unlock` | function | [`progs/src/mthreads.h:90`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mthreads.h#L90) | `static inline void mmutex_unlock(mmutex_t *m)` |
| `mthread_create` | function | [`progs/src/mthreads.h:117`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mthreads.h#L117) | `static int mthread_create(mthread_t *t, void *(*fn)(void *), void *arg)` |
| `mthread_entry` | function | [`progs/src/mthreads.h:98`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mthreads.h#L98) | `static void mthread_entry(void *p)` |
| `mthread_join` | function | [`progs/src/mthreads.h:144`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mthreads.h#L144) | `static int mthread_join(mthread_t t, void **retval)` |
| `mthread_slot_t` | struct | [`progs/src/mthreads.h:42`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mthreads.h#L42) | `` |
| `mthread_t` | type_alias | [`progs/src/mthreads.h:35`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mthreads.h#L35) | `typedef int mthread_t;` |
| `myield` | function | [`progs/src/mthreads.h:59`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mthreads.h#L59) | `static inline void myield(void)` |
| `MTOP_DISK_BUF` | macro | [`progs/src/mtop.c:47`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mtop.c#L47) | `#define MTOP_DISK_BUF` |
| `MTOP_DISK_MAX` | macro | [`progs/src/mtop.c:48`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mtop.c#L48) | `#define MTOP_DISK_MAX` |
| `MTOP_HIST` | macro | [`progs/src/mtop.c:46`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mtop.c#L46) | `#define MTOP_HIST` |
| `MTOP_MINFO` | macro | [`progs/src/mtop.c:49`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mtop.c#L49) | `#define MTOP_MINFO` |
| `close` | function | [`progs/src/mtop.c:43`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mtop.c#L43) | `int close();` |
| `emit` | function | [`progs/src/mtop.c:90`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mtop.c#L90) | `static void emit(char *s)` |
| `fclose` | function | [`progs/src/mtop.c:39`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mtop.c#L39) | `int fclose();` |
| `fopen` | function | [`progs/src/mtop.c:38`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mtop.c#L38) | `void *fopen();` |
| `fread` | function | [`progs/src/mtop.c:40`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mtop.c#L40) | `int fread();` |
| `main` | function | [`progs/src/mtop.c:531`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mtop.c#L531) | `int main(int argc, char **argv)` |
| `mtop_atoi` | function | [`progs/src/mtop.c:117`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mtop.c#L117) | `static int mtop_atoi(char *s)` |
| `mtop_bar` | function | [`progs/src/mtop.c:179`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mtop.c#L179) | `static void mtop_bar(long v, long max, int w)` |
| `mtop_clear` | function | [`progs/src/mtop.c:113`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mtop.c#L113) | `static void mtop_clear(void)` |
| `mtop_clear_ansi` | function | [`progs/src/mtop.c:103`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mtop.c#L103) | `static void mtop_clear_ansi(void)` |
| `mtop_cpu` | function | [`progs/src/mtop.c:253`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mtop.c#L253) | `static long mtop_cpu(long *count, long *busy)` |
| `mtop_disk_open` | function | [`progs/src/mtop.c:289`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mtop.c#L289) | `static void mtop_disk_open(void)` |
| `mtop_disk_read` | function | [`progs/src/mtop.c:313`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mtop.c#L313) | `static long mtop_disk_read(long *bytes)` |
| `mtop_frame` | function | [`progs/src/mtop.c:355`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mtop.c#L355) | `static void mtop_frame(int n)` |
| `mtop_hist_max` | function | [`progs/src/mtop.c:194`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mtop.c#L194) | `static long mtop_hist_max(long *h, int n)` |
| `mtop_hist_push` | function | [`progs/src/mtop.c:204`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mtop.c#L204) | `static void mtop_hist_push(long *h, long v)` |
| `mtop_key` | function | [`progs/src/mtop.c:80`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mtop.c#L80) | `static long mtop_key(void)` |
| `mtop_mem` | function | [`progs/src/mtop.c:242`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mtop.c#L242) | `static long mtop_mem(long *used, long *freeb, long *total)` |
| `mtop_minfo` | function | [`progs/src/mtop.c:84`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mtop.c#L84) | `static long mtop_minfo(long sel, long *o1, long *o2)` |
| `mtop_net_probe` | function | [`progs/src/mtop.c:337`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mtop.c#L337) | `static long mtop_net_probe(long *dns_ms, long *sock_ok)` |
| `mtop_put2` | function | [`progs/src/mtop.c:158`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mtop.c#L158) | `static void mtop_put2(int v)` |
| `mtop_put_kb` | function | [`progs/src/mtop.c:163`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mtop.c#L163) | `static void mtop_put_kb(long kb)` |
| `mtop_putu` | function | [`progs/src/mtop.c:136`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mtop.c#L136) | `static void mtop_putu(long v)` |
| `mtop_quit_key` | function | [`progs/src/mtop.c:94`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mtop.c#L94) | `static int mtop_quit_key(long k)` |
| `mtop_rtc` | function | [`progs/src/mtop.c:76`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mtop.c#L76) | `static long mtop_rtc(int *h, int *m, int *s)` |
| `mtop_spark` | function | [`progs/src/mtop.c:214`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mtop.c#L214) | `static void mtop_spark(long *h, int n)` |
| `mtop_time` | function | [`progs/src/mtop.c:72`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mtop.c#L72) | `static long mtop_time(void)` |
| `net_dns_resolve` | function | [`progs/src/mtop.c:44`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mtop.c#L44) | `int net_dns_resolve();` |
| `putchar` | function | [`progs/src/mtop.c:35`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mtop.c#L35) | `int putchar();` |
| `rewind` | function | [`progs/src/mtop.c:41`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mtop.c#L41) | `void rewind();` |
| `sc3` | function | [`progs/src/mtop.c:63`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mtop.c#L63) | `static long sc3(long n, long a1, long a2, long a3)` |
| `socket` | function | [`progs/src/mtop.c:42`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mtop.c#L42) | `int socket();` |
| `strcmp` | function | [`progs/src/mtop.c:37`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mtop.c#L37) | `int strcmp();` |
| `strlen` | function | [`progs/src/mtop.c:36`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mtop.c#L36) | `int strlen();` |
| `syscall` | function | [`progs/src/mtop.c:12`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mtop.c#L12) | `* * All system figures come from the MINFO syscall (251): heap used / * free, ramdisk used / cap, MiniFS free /...` |
| `lmain` | function | [`progs/src/mvrn.c:32`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mvrn.c#L32) | `int lmain(void)` |
| `mvrn_exit` | function | [`progs/src/mvrn.c:20`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mvrn.c#L20) | `static void mvrn_exit(long code)` |
| `mvrn_fail` | function | [`progs/src/mvrn.c:24`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mvrn.c#L24) | `static void mvrn_fail(int step)` |
| `mvrn_sc3` | function | [`progs/src/mvrn.c:9`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mvrn.c#L9) | `static long mvrn_sc3(long n, long a1, long a2, long a3)` |
| `mvrn_write` | function | [`progs/src/mvrn.c:16`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/mvrn.c#L16) | `static void mvrn_write(const char *s, unsigned long len)` |
| `_start` | function | [`progs/src/nx.c:23`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/nx.c#L23) | `void _start(void)` |
| `exit_now` | function | [`progs/src/nx.c:19`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/nx.c#L19) | `static void exit_now(long code)` |
| `write_str` | function | [`progs/src/nx.c:11`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/nx.c#L11) | `static long write_str(const char *s, long n)` |
| `BUF_MS` | macro | [`progs/src/opl3.c:32`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/opl3.c#L32) | `#define BUF_MS` |
| `F_NUM_FACTOR` | macro | [`progs/src/opl3.c:34`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/opl3.c#L34) | `#define F_NUM_FACTOR` |
| `MONO_BYTES` | macro | [`progs/src/opl3.c:30`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/opl3.c#L30) | `#define MONO_BYTES` |
| `SAMPLE_RATE` | macro | [`progs/src/opl3.c:28`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/opl3.c#L28) | `#define SAMPLE_RATE` |
| `STEREO_FRAMES` | macro | [`progs/src/opl3.c:29`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/opl3.c#L29) | `#define STEREO_FRAMES` |
| `SYS_SB16_OPEN` | macro | [`progs/src/opl3.c:22`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/opl3.c#L22) | `#define SYS_SB16_OPEN` |
| `SYS_SB16_SUBMIT` | macro | [`progs/src/opl3.c:23`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/opl3.c#L23) | `#define SYS_SB16_SUBMIT` |
| `SYS_TIME` | macro | [`progs/src/opl3.c:21`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/opl3.c#L21) | `#define SYS_TIME` |
| `SYS_WRITE` | macro | [`progs/src/opl3.c:24`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/opl3.c#L24) | `#define SYS_WRITE` |
| `busy_ms` | function | [`progs/src/opl3.c:46`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/opl3.c#L46) | `static void busy_ms(long ms)` |
| `main` | function | [`progs/src/opl3.c:107`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/opl3.c#L107) | `int main(void)` |
| `note_t` | struct | [`progs/src/opl3.c:102`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/opl3.c#L102) | `` |
| `opl3_note` | function | [`progs/src/opl3.c:69`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/opl3.c#L69) | `static void opl3_note(opl3_chip *chip, unsigned block, unsigned fnum, int on)` |
| `opl3_set_instrument` | function | [`progs/src/opl3.c:52`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/opl3.c#L52) | `static void opl3_set_instrument(opl3_chip *chip)` |
| `render` | function | [`progs/src/opl3.c:77`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/opl3.c#L77) | `static void render(opl3_chip *chip, long ms, long *fail)` |
| `sys_open` | function | [`progs/src/opl3.c:39`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/opl3.c#L39) | `static long sys_open(long on)` |
| `sys_submit` | function | [`progs/src/opl3.c:42`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/opl3.c#L42) | `static long sys_submit(const void *buf, long len)` |
| `sys_time` | function | [`progs/src/opl3.c:36`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/opl3.c#L36) | `static long sys_time(void)` |
| `_start` | function | [`progs/src/pcmap.c:75`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/pcmap.c#L75) | `void _start(void)` |
| `sc_exit` | function | [`progs/src/pcmap.c:42`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/pcmap.c#L42) | `static void sc_exit(long code)` |
| `sc_fnv` | function | [`progs/src/pcmap.c:46`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/pcmap.c#L46) | `static unsigned long sc_fnv(const char *p, long n)` |
| `sc_hex8` | function | [`progs/src/pcmap.c:56`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/pcmap.c#L56) | `static void sc_hex8(unsigned long v, char *out)` |
| `sc_mmap` | function | [`progs/src/pcmap.c:21`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/pcmap.c#L21) | `static long sc_mmap(long len, long prot, long flags, long fd, long off)` |
| `sc_munmap` | function | [`progs/src/pcmap.c:65`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/pcmap.c#L65) | `static long sc_munmap(long addr, long len)` |
| `sc_open` | function | [`progs/src/pcmap.c:12`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/pcmap.c#L12) | `static long sc_open(const char *p)` |
| `sc_write` | function | [`progs/src/pcmap.c:34`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/pcmap.c#L34) | `static long sc_write(long fd, const char *s, long n)` |
| `lmain` | function | [`progs/src/pollready.c:63`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/pollready.c#L63) | `int lmain(long argc, char **argv)` |
| `p_atoi` | function | [`progs/src/pollready.c:40`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/pollready.c#L40) | `static int p_atoi(const char *s)` |
| `p_parse_ip` | function | [`progs/src/pollready.c:46`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/pollready.c#L46) | `static int p_parse_ip(const char *s, unsigned char out[4])` |
| `p_puts` | function | [`progs/src/pollready.c:36`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/pollready.c#L36) | `static void p_puts(long fd, const char *s)` |
| `p_strlen` | function | [`progs/src/pollready.c:30`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/pollready.c#L30) | `static unsigned long p_strlen(const char *s)` |
| `p_write` | function | [`progs/src/pollready.c:26`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/pollready.c#L26) | `static long p_write(long fd, const char *s, long n)` |
| `BUF` | macro | [`progs/src/sbtone.c:26`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sbtone.c#L26) | `#define BUF` |
| `RATE` | macro | [`progs/src/sbtone.c:25`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sbtone.c#L25) | `#define RATE` |
| `SYS_SB16_OPEN` | macro | [`progs/src/sbtone.c:21`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sbtone.c#L21) | `#define SYS_SB16_OPEN` |
| `SYS_SB16_SUBMIT` | macro | [`progs/src/sbtone.c:22`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sbtone.c#L22) | `#define SYS_SB16_SUBMIT` |
| `SYS_TIME` | macro | [`progs/src/sbtone.c:23`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sbtone.c#L23) | `#define SYS_TIME` |
| `WINDOW_MS` | macro | [`progs/src/sbtone.c:27`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sbtone.c#L27) | `#define WINDOW_MS` |
| `buffers` | function | [`progs/src/sbtone.c:14`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sbtone.c#L14) | `*  * Exit code is the number of submitted buffers (0 on failure to open).  */  #include <stdio.h>...` |
| `main` | function | [`progs/src/sbtone.c:36`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sbtone.c#L36) | `int main(void)` |
| `SC_ARENA` | macro | [`progs/src/scfuzz.c:16`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/scfuzz.c#L16) | `#define SC_ARENA` |
| `SC_OPS` | macro | [`progs/src/scfuzz.c:15`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/scfuzz.c#L15) | `#define SC_OPS` |
| `SC_PAGE` | macro | [`progs/src/scfuzz.c:17`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/scfuzz.c#L17) | `#define SC_PAGE` |
| `SC_PAGES` | macro | [`progs/src/scfuzz.c:18`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/scfuzz.c#L18) | `#define SC_PAGES` |
| `SC_T0_BASE` | macro | [`progs/src/scfuzz.c:19`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/scfuzz.c#L19) | `#define SC_T0_BASE` |
| `SC_T0_N` | macro | [`progs/src/scfuzz.c:20`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/scfuzz.c#L20) | `#define SC_T0_N` |
| `SC_T1_BASE` | macro | [`progs/src/scfuzz.c:21`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/scfuzz.c#L21) | `#define SC_T1_BASE` |
| `SC_T1_N` | macro | [`progs/src/scfuzz.c:22`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/scfuzz.c#L22) | `#define SC_T1_N` |
| `_start` | function | [`progs/src/scfuzz.c:160`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/scfuzz.c#L160) | `void _start(void)` |
| `guest` | function | [`progs/src/scfuzz.c:7`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/scfuzz.c#L7) | `* the guest (the BDD timeout then talks). All fuzz maps stay inside  * one private 4 MB arena (pa...` |
| `sc_exit` | function | [`progs/src/scfuzz.c:61`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/scfuzz.c#L61) | `static void sc_exit(long code)` |
| `sc_fold` | function | [`progs/src/scfuzz.c:76`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/scfuzz.c#L76) | `static unsigned long sc_fold(unsigned long h, unsigned long v)` |
| `sc_hex8` | function | [`progs/src/scfuzz.c:88`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/scfuzz.c#L88) | `static void sc_hex8(unsigned long v, char *out)` |
| `sc_mprotect` | function | [`progs/src/scfuzz.c:38`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/scfuzz.c#L38) | `static long sc_mprotect(long addr, long len, long prot)` |
| `sc_munmap` | function | [`progs/src/scfuzz.c:49`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/scfuzz.c#L49) | `static long sc_munmap(long addr, long len)` |
| `sc_rng` | function | [`progs/src/scfuzz.c:67`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/scfuzz.c#L67) | `static unsigned long sc_rng(unsigned long *s)` |
| `sc_thread1` | function | [`progs/src/scfuzz.c:154`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/scfuzz.c#L154) | `static void *sc_thread1(void *arg)` |
| `sc_worker` | function | [`progs/src/scfuzz.c:97`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/scfuzz.c#L97) | `static unsigned long sc_worker(int me, unsigned long seed)` |
| `sc_write` | function | [`progs/src/scfuzz.c:53`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/scfuzz.c#L53) | `static long sc_write(long fd, const char *s, long n)` |
| `expand` | function | [`progs/src/shell.py:30`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/shell.py#L30) | `def expand(line, env)` |
| `main` | function | [`progs/src/shell.py:36`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/shell.py#L36) | `def main()` |
| `run_capture` | function | [`progs/src/shell.py:20`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/shell.py#L20) | `def run_capture(cmd, args)` |
| `SIGN_DESC_BYTES` | macro | [`progs/src/sign.c:52`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L52) | `#define SIGN_DESC_BYTES` |
| `SIGN_EHDR_SIZE` | macro | [`progs/src/sign.c:48`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L48) | `#define SIGN_EHDR_SIZE` |
| `SIGN_EM_X86_64` | macro | [`progs/src/sign.c:44`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L44) | `#define SIGN_EM_X86_64` |
| `SIGN_ET_DYN` | macro | [`progs/src/sign.c:43`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L43) | `#define SIGN_ET_DYN` |
| `SIGN_ET_EXEC` | macro | [`progs/src/sign.c:42`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L42) | `#define SIGN_ET_EXEC` |
| `SIGN_EXIT_FAIL` | macro | [`progs/src/sign.c:40`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L40) | `#define SIGN_EXIT_FAIL` |
| `SIGN_KEY_ID` | macro | [`progs/src/sign.c:39`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L39) | `#define SIGN_KEY_ID` |
| `SIGN_MAX_FILE` | macro | [`progs/src/sign.c:56`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L56) | `#define SIGN_MAX_FILE` |
| `SIGN_NOTE_HDR` | macro | [`progs/src/sign.c:51`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L51) | `#define SIGN_NOTE_HDR` |
| `SIGN_NOTE_TOTAL` | macro | [`progs/src/sign.c:54`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L54) | `#define SIGN_NOTE_TOTAL` |
| `SIGN_NOTE_TYPE` | macro | [`progs/src/sign.c:55`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L55) | `#define SIGN_NOTE_TYPE` |
| `SIGN_PHDR_SIZE` | macro | [`progs/src/sign.c:49`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L49) | `#define SIGN_PHDR_SIZE` |
| `SIGN_PT_LOAD` | macro | [`progs/src/sign.c:45`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L45) | `#define SIGN_PT_LOAD` |
| `SIGN_PT_NOTE` | macro | [`progs/src/sign.c:46`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L46) | `#define SIGN_PT_NOTE` |
| `SIGN_SEEK_END` | macro | [`progs/src/sign.c:57`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L57) | `#define SIGN_SEEK_END` |
| `SIGN_SHDR_SIZE` | macro | [`progs/src/sign.c:50`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L50) | `#define SIGN_SHDR_SIZE` |
| `SIGN_SHT_NOTE` | macro | [`progs/src/sign.c:47`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L47) | `#define SIGN_SHT_NOTE` |
| `SIGN_SIG_BYTES` | macro | [`progs/src/sign.c:53`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L53) | `#define SIGN_SIG_BYTES` |
| `below` | function | [`progs/src/sign.c:195`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L195) | `* every other op below (`\|`, `<<`) is low-32 exact. */ static void sign_rotr(unsigned int *lo, un...` |
| `bits` | function | [`progs/src/sign.c:672`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L672) | `* values here always fit 32 bits (limbs below 2^16, carries and  * products below 2^32), so the s...` |
| `fclose` | function | [`progs/src/sign.c:31`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L31) | `int fclose();` |
| `fe_add` | function | [`progs/src/sign.c:617`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L617) | `static void fe_add(unsigned int *r, unsigned int *a, unsigned int *b)` |
| `fe_cmov` | function | [`progs/src/sign.c:573`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L573) | `static void fe_cmov(unsigned int *r, unsigned int *b, unsigned int flag)` |
| `fe_copy` | function | [`progs/src/sign.c:549`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L549) | `static void fe_copy(unsigned int *r, unsigned int *a)` |
| `fe_curved` | function | [`progs/src/sign.c:812`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L812) | `static void fe_curved(unsigned int *d, unsigned int *d2)` |
| `fe_foldadd` | function | [`progs/src/sign.c:690`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L690) | `static void fe_foldadd(unsigned int *row, int at, unsigned int x)` |
| `fe_frombytes` | function | [`progs/src/sign.c:790`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L790) | `static void fe_frombytes(unsigned int *r, char *b)` |
| `fe_ge` | function | [`progs/src/sign.c:586`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L586) | `static unsigned int fe_ge(unsigned int *a, unsigned int *b)` |
| `fe_inv` | function | [`progs/src/sign.c:771`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L771) | `static void fe_inv(unsigned int *r, unsigned int *a)` |
| `fe_mul` | function | [`progs/src/sign.c:696`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L696) | `static void fe_mul(unsigned int *r, unsigned int *a, unsigned int *b)` |
| `fe_off` | function | [`progs/src/sign.c:845`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L845) | `static unsigned int *fe_off(unsigned int *p, int n)` |
| `fe_one` | function | [`progs/src/sign.c:567`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L567) | `static void fe_one(unsigned int *r)` |
| `fe_rawsub` | function | [`progs/src/sign.c:601`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L601) | `static void fe_rawsub(unsigned int *r, unsigned int *a, unsigned int *b)` |
| `fe_sq` | function | [`progs/src/sign.c:766`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L766) | `static void fe_sq(unsigned int *r, unsigned int *a)` |
| `fe_sub` | function | [`progs/src/sign.c:636`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L636) | `static void fe_sub(unsigned int *r, unsigned int *a, unsigned int *b)` |
| `fe_tobytes` | function | [`progs/src/sign.c:800`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L800) | `static void fe_tobytes(char *b, unsigned int *a)` |
| `fe_zero` | function | [`progs/src/sign.c:558`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L558) | `static void fe_zero(unsigned int *r)` |
| `fopen` | function | [`progs/src/sign.c:30`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L30) | `void *fopen();` |
| `fread` | function | [`progs/src/sign.c:32`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L32) | `int fread();` |
| `free` | function | [`progs/src/sign.c:37`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L37) | `void free();` |
| `fseek` | function | [`progs/src/sign.c:34`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L34) | `int fseek();` |
| `ftell` | function | [`progs/src/sign.c:35`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L35) | `int ftell();` |
| `fwrite` | function | [`progs/src/sign.c:33`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L33) | `int fwrite();` |
| `ge_add` | function | [`progs/src/sign.c:860`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L860) | `static void ge_add(unsigned int *r, unsigned int *p, unsigned int *q, unsigned int *d2)` |
| `ge_cmov` | function | [`progs/src/sign.c:850`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L850) | `static void ge_cmov(unsigned int *r, unsigned int *b, unsigned int flag)` |
| `ge_copy` | function | [`progs/src/sign.c:829`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L829) | `static void ge_copy(unsigned int *r, unsigned int *a)` |
| `ge_double` | function | [`progs/src/sign.c:892`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L892) | `static void ge_double(unsigned int *r, unsigned int *p)` |
| `ge_scalarmult` | function | [`progs/src/sign.c:926`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L926) | `static void ge_scalarmult(unsigned int *r, unsigned int *p, char *s, unsigned int *d2)` |
| `main` | function | [`progs/src/sign.c:1657`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L1657) | `int main(int argc, char **argv)` |
| `malloc` | function | [`progs/src/sign.c:36`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L36) | `void *malloc();` |
| `printf` | function | [`progs/src/sign.c:28`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L28) | `int printf();` |
| `sc_mod_l` | function | [`progs/src/sign.c:951`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L951) | `static void sc_mod_l(unsigned int *r, unsigned int *t16)` |
| `sc_mul_add` | function | [`progs/src/sign.c:1013`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L1013) | `static void sc_mul_add(unsigned int *r, unsigned int *a, unsigned int *b, unsigned int *c)` |
| `sign_add3` | function | [`progs/src/sign.c:237`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L237) | `static unsigned int sign_add3(unsigned int *s, unsigned int a, unsigned int b, unsigned int c)` |
| `sign_append` | function | [`progs/src/sign.c:1393`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L1393) | `static int sign_append(char *name, char *img, int size, int shoff, int shnum, int shentsize,     ...` |
| `sign_be32` | function | [`progs/src/sign.c:247`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L247) | `static unsigned int sign_be32(char *p, int off)` |
| `sign_block` | function | [`progs/src/sign.c:253`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L253) | `static void sign_block(void)` |
| `sign_borrow2` | function | [`progs/src/sign.c:230`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L230) | `static unsigned int sign_borrow2(unsigned int x, unsigned int y, unsigned int s)` |
| `sign_byte` | function | [`progs/src/sign.c:111`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L111) | `static unsigned int sign_byte(char *p, int i)` |
| `sign_copy` | function | [`progs/src/sign.c:119`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L119) | `static void sign_copy(char *dst, char *src, int n)` |
| `sign_digest` | function | [`progs/src/sign.c:1112`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L1112) | `static void sign_digest(char *sig, char *digest)` |
| `sign_digest_of` | function | [`progs/src/sign.c:1307`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L1307) | `static int sign_digest_of(char *img, int size, int entry, char *ph, int phnum, char *digest)` |
| `sign_feed32` | function | [`progs/src/sign.c:490`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L490) | `static void sign_feed32(unsigned int v)` |
| `sign_file` | function | [`progs/src/sign.c:1529`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L1529) | `static int sign_file(char *name)` |
| `sign_hexval` | function | [`progs/src/sign.c:89`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L89) | `static unsigned int sign_hexval(char c)` |
| `sign_key_init` | function | [`progs/src/sign.c:500`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L500) | `static void sign_key_init(void)` |
| `sign_le16` | function | [`progs/src/sign.c:136`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L136) | `static unsigned int sign_le16(char *p, int off)` |
| `sign_le32` | function | [`progs/src/sign.c:141`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L141) | `static unsigned int sign_le32(char *p, int off)` |
| `sign_note_span` | function | [`progs/src/sign.c:1273`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L1273) | `static int sign_note_span(char *img, int off, int len, int *desc)` |
| `sign_offok` | function | [`progs/src/sign.c:180`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L180) | `static int sign_offok(char *p, int off, int *lo)` |
| `sign_patch_notes` | function | [`progs/src/sign.c:1356`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L1356) | `static int sign_patch_notes(char *img, int size, char *ph, int phnum, char *desc)` |
| `sign_points_init` | function | [`progs/src/sign.c:1081`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L1081) | `static void sign_points_init(void)` |
| `sign_put32` | function | [`progs/src/sign.c:147`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L147) | `static void sign_put32(char *p, int off, unsigned int v)` |
| `sign_read` | function | [`progs/src/sign.c:1232`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L1232) | `static char *sign_read(char *name, int *len)` |
| `sign_rev32` | function | [`progs/src/sign.c:1070`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L1070) | `static void sign_rev32(char *b)` |
| `sign_selftest` | function | [`progs/src/sign.c:1637`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L1637) | `static int sign_selftest(void)` |
| `sign_sha_final` | function | [`progs/src/sign.c:442`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L442) | `static void sign_sha_final(char *out)` |
| `sign_sha_init` | function | [`progs/src/sign.c:387`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L387) | `static void sign_sha_init(void)` |
| `sign_sha_update` | function | [`progs/src/sign.c:410`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L410) | `static void sign_sha_update(char *data, int len)` |
| `sign_strlen` | function | [`progs/src/sign.c:128`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L128) | `static int sign_strlen(char *s)` |
| `sign_unhex` | function | [`progs/src/sign.c:100`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L100) | `static void sign_unhex(char *out, char *in, int n)` |
| `sign_write` | function | [`progs/src/sign.c:1260`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L1260) | `static int sign_write(char *name, char *data, int len)` |
| `strcmp` | function | [`progs/src/sign.c:29`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/sign.c#L29) | `int strcmp();` |
| `SPIN_WLA` | macro | [`progs/src/spin.c:58`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/spin.c#L58) | `#define SPIN_WLA` |
| `SPIN_WLB` | macro | [`progs/src/spin.c:59`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/spin.c#L59) | `#define SPIN_WLB` |
| `SPIN_WLH` | macro | [`progs/src/spin.c:57`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/spin.c#L57) | `#define SPIN_WLH` |
| `SPIN_WLW` | macro | [`progs/src/spin.c:56`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/spin.c#L56) | `#define SPIN_WLW` |
| `lmain` | function | [`progs/src/spin.c:225`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/spin.c#L225) | `int lmain(long argc, char **argv)` |
| `lx_atoi` | function | [`progs/src/spin.c:42`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/spin.c#L42) | `static long lx_atoi(const char *s)` |
| `lx_strlen` | function | [`progs/src/spin.c:20`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/spin.c#L20) | `static unsigned long lx_strlen(const char *s)` |
| `lx_syscall3` | function | [`progs/src/spin.c:11`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/spin.c#L11) | `static long lx_syscall3(long n, long a1, long a2, long a3)` |
| `lx_write` | function | [`progs/src/spin.c:26`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/spin.c#L26) | `static void lx_write(const char *s)` |
| `lx_write_int` | function | [`progs/src/spin.c:30`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/spin.c#L30) | `static void lx_write_int(long v)` |
| `spin_box_ok` | function | [`progs/src/spin.c:82`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/spin.c#L82) | `static int spin_box_ok(const char *box)` |
| `spin_emit` | function | [`progs/src/spin.c:114`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/spin.c#L114) | `static int spin_emit(const char *box, unsigned int seq,         const unsigned char *msg, long mlen)` |
| `spin_hdr` | function | [`progs/src/spin.c:73`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/spin.c#L73) | `static void spin_hdr(unsigned char *d, unsigned long id, unsigned long op,         unsigned long ...` |
| `spin_hex8` | function | [`progs/src/spin.c:95`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/spin.c#L95) | `static void spin_hex8(unsigned int v, char *dst)` |
| `spin_pixels` | function | [`progs/src/spin.c:169`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/spin.c#L169) | `static void spin_pixels(long off)` |
| `spin_raw_file` | function | [`progs/src/spin.c:145`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/spin.c#L145) | `static int spin_raw_file(const char *box)` |
| `spin_u32` | function | [`progs/src/spin.c:66`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/spin.c#L66) | `static void spin_u32(unsigned char *d, unsigned long v)` |
| `spin_wl` | function | [`progs/src/spin.c:181`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/spin.c#L181) | `static int spin_wl(const char *box, const char *narg)` |
| `spin_write_all` | function | [`progs/src/spin.c:104`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/spin.c#L104) | `static long spin_write_all(long fd, const unsigned char *buf, long len)` |
| `add` | function | [`progs/src/test.c:1`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/test.c#L1) | `int add(int a, int b)` |
| `main` | function | [`progs/src/test.c:2`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/test.c#L2) | `int main(void)` |
| `check` | function | [`progs/src/test.lua:12`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/test.lua#L12) | `` |
| `read_file` | function | [`progs/src/test.lua:30`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/test.lua#L30) | `` |
| `test_bin_aes` | function | [`progs/src/test.lua:175`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/test.lua#L175) | `` |
| `test_bin_cp` | function | [`progs/src/test.lua:135`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/test.lua#L135) | `` |
| `test_bin_freedom` | function | [`progs/src/test.lua:205`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/test.lua#L205) | `` |
| `test_bin_json` | function | [`progs/src/test.lua:194`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/test.lua#L194) | `` |
| `test_bin_lz4` | function | [`progs/src/test.lua:141`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/test.lua#L141) | `` |
| `test_bin_lzss` | function | [`progs/src/test.lua:158`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/test.lua#L158) | `` |
| `test_dlmalloc` | function | [`progs/src/test.lua:80`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/test.lua#L80) | `` |
| `test_filesystem` | function | [`progs/src/test.lua:53`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/test.lua#L53) | `` |
| `test_ftest` | function | [`progs/src/test.lua:90`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/test.lua#L90) | `` |
| `test_hello` | function | [`progs/src/test.lua:85`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/test.lua#L85) | `` |
| `test_ld` | function | [`progs/src/test.lua:100`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/test.lua#L100) | `` |
| `test_minigcc` | function | [`progs/src/test.lua:95`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/test.lua#L95) | `` |
| `test_module_bindings` | function | [`progs/src/test.lua:40`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/test.lua#L40) | `` |
| `test_spawn_preserves_interpreter` | function | [`progs/src/test.lua:122`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/test.lua#L122) | `` |
| `test_stb` | function | [`progs/src/test.lua:75`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/test.lua#L75) | `` |
| `test_toolchain_roundtrip` | function | [`progs/src/test.lua:112`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/test.lua#L112) | `` |
| `test_xxhash` | function | [`progs/src/test.lua:70`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/test.lua#L70) | `` |
| `write_file` | function | [`progs/src/test.lua:22`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/test.lua#L22) | `` |
| `check` | function | [`progs/src/test.py:15`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/test.py#L15) | `def check(name, cond, detail)` |
| `main` | function | [`progs/src/test.py:261`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/test.py#L261) | `def main()` |
| `safe_run` | function | [`progs/src/test.py:25`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/test.py#L25) | `def safe_run()` |
| `test_bin_aes` | function | [`progs/src/test.py:209`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/test.py#L209) | `def test_bin_aes()` |
| `test_bin_cp` | function | [`progs/src/test.py:148`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/test.py#L148) | `def test_bin_cp()` |
| `test_bin_freedom` | function | [`progs/src/test.py:253`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/test.py#L253) | `def test_bin_freedom()` |
| `test_bin_json` | function | [`progs/src/test.py:239`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/test.py#L239) | `def test_bin_json()` |
| `test_bin_lz4` | function | [`progs/src/test.py:153`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/test.py#L153) | `def test_bin_lz4()` |
| `test_bin_lzss` | function | [`progs/src/test.py:181`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/test.py#L181) | `def test_bin_lzss()` |
| `test_dlmalloc` | function | [`progs/src/test.py:82`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/test.py#L82) | `def test_dlmalloc()` |
| `test_filesystem` | function | [`progs/src/test.py:56`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/test.py#L56) | `def test_filesystem()` |
| `test_ftest` | function | [`progs/src/test.py:92`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/test.py#L92) | `def test_ftest()` |
| `test_hello` | function | [`progs/src/test.py:87`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/test.py#L87) | `def test_hello()` |
| `test_ld` | function | [`progs/src/test.py:102`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/test.py#L102) | `def test_ld()` |
| `test_minigcc` | function | [`progs/src/test.py:97`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/test.py#L97) | `def test_minigcc()` |
| `test_module_bindings` | function | [`progs/src/test.py:38`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/test.py#L38) | `def test_module_bindings()` |
| `test_spawn_preserves_interpreter` | function | [`progs/src/test.py:134`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/test.py#L134) | `def test_spawn_preserves_interpreter()` |
| `test_stb` | function | [`progs/src/test.py:77`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/test.py#L77) | `def test_stb()` |
| `test_toolchain_roundtrip` | function | [`progs/src/test.py:119`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/test.py#L119) | `def test_toolchain_roundtrip()` |
| `test_xxhash` | function | [`progs/src/test.py:72`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/test.py#L72) | `def test_xxhash()` |
| `BUFSZ` | macro | [`progs/src/thdemo.c:24`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/thdemo.c#L24) | `#define BUFSZ` |
| `EXPECTED_N` | macro | [`progs/src/thdemo.c:26`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/thdemo.c#L26) | `#define EXPECTED_N` |
| `EXPECTED_SUM` | macro | [`progs/src/thdemo.c:27`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/thdemo.c#L27) | `#define EXPECTED_SUM` |
| `NCONS` | macro | [`progs/src/thdemo.c:22`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/thdemo.c#L22) | `#define NCONS` |
| `NPROD` | macro | [`progs/src/thdemo.c:21`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/thdemo.c#L21) | `#define NPROD` |
| `PER_PROD` | macro | [`progs/src/thdemo.c:23`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/thdemo.c#L23) | `#define PER_PROD` |
| `consumer` | function | [`progs/src/thdemo.c:57`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/thdemo.c#L57) | `static void *consumer(void *p)` |
| `main` | function | [`progs/src/thdemo.c:82`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/thdemo.c#L82) | `int main(void)` |
| `producer` | function | [`progs/src/thdemo.c:36`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/thdemo.c#L36) | `static void *producer(void *p)` |
| `threads` | function | [`progs/src/thdemo.c:3`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/thdemo.c#L3) | `* * Ten threads (1 main + 5 producers + 4 consumers) share one address * space through thread_spawn (MiniOS syscall...` |
| `main` | function | [`progs/src/w1.c:3`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/w1.c#L3) | `int main(void)` |
| `write` | function | [`progs/src/w1.c:1`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/src/w1.c#L1) | `int write(int fd, char *buf, int n);` |
| `_DEFAULT_SOURCE` | macro | [`progs/tls_u/tls_u_main.c:15`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/tls_u/tls_u_main.c#L15) | `#define _DEFAULT_SOURCE` |
| `_POSIX_C_SOURCE` | macro | [`progs/tls_u/tls_u_main.c:14`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/tls_u/tls_u_main.c#L14) | `#define _POSIX_C_SOURCE` |
| `main` | function | [`progs/tls_u/tls_u_main.c:61`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/tls_u/tls_u_main.c#L61) | `int main(int argc, char **argv)` |
| `parse_port` | function | [`progs/tls_u/tls_u_main.c:47`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/tls_u/tls_u_main.c#L47) | `static int parse_port(const char *s)` |
| `syscall` | function | [`progs/tls_u/tls_u_main.c:10`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/tls_u/tls_u_main.c#L10) | `* the MiniOS DNS syscall (200, sig 0: error-check only, sends nothing).  * The kernel keeps servi...` |
| `_DEFAULT_SOURCE` | macro | [`progs/tls_u/tls_u_port.c:13`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/tls_u/tls_u_port.c#L13) | `#define _DEFAULT_SOURCE` |
| `_POSIX_C_SOURCE` | macro | [`progs/tls_u/tls_u_port.c:12`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/tls_u/tls_u_port.c#L12) | `#define _POSIX_C_SOURCE` |
| `answer` | function | [`progs/tls_u/tls_u_port.c:163`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/tls_u/tls_u_port.c#L163) | `* answer (some resolvers go IPv6-only on the first query). */ memset(&hints, 0, sizeof(hints));` |
| `net_dns_resolve` | function | [`progs/tls_u/tls_u_port.c:183`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/tls_u/tls_u_port.c#L183) | `int net_dns_resolve(const char *host)` |
| `parse_quad` | function | [`progs/tls_u/tls_u_port.c:122`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/tls_u/tls_u_port.c#L122) | `static int parse_quad(const char *s, unsigned *ip_out)` |
| `sockets` | function | [`progs/tls_u/tls_u_port.c:5`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/tls_u/tls_u_port.c#L5) | `* sockets: on the host they are host sockets (used by the  * openssl-s_server interop test), insi...` |
| `tls_close` | function | [`progs/tls_u/tls_u_port.c:67`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/tls_u/tls_u_port.c#L67) | `void tls_close(int fd)` |
| `tls_free_fd` | function | [`progs/tls_u/tls_u_port.c:66`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/tls_u/tls_u_port.c#L66) | `void tls_free_fd(int fd);` |
| `tls_now_days` | function | [`progs/tls_u/tls_u_port.c:72`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/tls_u/tls_u_port.c#L72) | `long tls_now_days(void)` |
| `tls_random` | function | [`progs/tls_u/tls_u_port.c:78`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/tls_u/tls_u_port.c#L78) | `void tls_random(unsigned char *out, unsigned len)` |
| `tls_u_close` | function | [`progs/tls_u/tls_u_port.c:55`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/tls_u/tls_u_port.c#L55) | `void tls_u_close(int fd)` |
| `tls_u_recv` | function | [`progs/tls_u/tls_u_port.c:39`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/tls_u/tls_u_port.c#L39) | `int tls_u_recv(int fd, char *buf, int len)` |
| `tls_u_recv_timeout` | function | [`progs/tls_u/tls_u_port.c:44`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/tls_u/tls_u_port.c#L44) | `int tls_u_recv_timeout(int fd, char *buf, int len, unsigned long ms)` |
| `tls_u_resolve` | function | [`progs/tls_u/tls_u_port.c:147`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/tls_u/tls_u_port.c#L147) | `int tls_u_resolve(const char *host, unsigned *ip_out)` |
| `u_raw_syscall3` | function | [`progs/tls_u/tls_u_port.c:99`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/tls_u/tls_u_port.c#L99) | `static long u_raw_syscall3(long n, long a1, long a2, long a3)` |
| `D_HEAD` | macro | [`progs/topogpt3/topogpt3.c:70`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L70) | `#define D_HEAD` |
| `D_LAT_Q` | macro | [`progs/topogpt3/topogpt3.c:82`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L82) | `#define D_LAT_Q` |
| `D_MODEL` | macro | [`progs/topogpt3/topogpt3.c:66`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L66) | `#define D_MODEL` |
| `D_QUAT` | macro | [`progs/topogpt3/topogpt3.c:71`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L71) | `#define D_QUAT` |
| `EMBED_INNER` | macro | [`progs/topogpt3/topogpt3.c:90`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L90) | `#define EMBED_INNER` |
| `EOS_TOKEN` | macro | [`progs/topogpt3/topogpt3.c:89`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L89) | `#define EOS_TOKEN` |
| `EPS_RMS` | macro | [`progs/topogpt3/topogpt3.c:92`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L92) | `#define EPS_RMS` |
| `EXPERT_INNER` | macro | [`progs/topogpt3/topogpt3.c:87`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L87) | `#define EXPERT_INNER` |
| `FILE` | struct | [`progs/topogpt3/topogpt3.c:24`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L24) | `` |
| `FREQ_W` | macro | [`progs/topogpt3/topogpt3.c:85`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L85) | `#define FREQ_W` |
| `GQA_GROUPS` | macro | [`progs/topogpt3/topogpt3.c:69`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L69) | `#define GQA_GROUPS` |
| `LayerWeights` | struct | [`progs/topogpt3/topogpt3.c:176`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L176) | `` |
| `MAX_LINE` | macro | [`progs/topogpt3/topogpt3.c:96`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L96) | `#define MAX_LINE` |
| `MAX_PROMPT_LEN` | macro | [`progs/topogpt3/topogpt3.c:95`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L95) | `#define MAX_PROMPT_LEN` |
| `MAX_SEQ_LEN` | macro | [`progs/topogpt3/topogpt3.c:73`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L73) | `#define MAX_SEQ_LEN` |
| `MAX_TOKENS` | macro | [`progs/topogpt3/topogpt3.c:94`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L94) | `#define MAX_TOKENS` |
| `MOE_TOP_K` | macro | [`progs/topogpt3/topogpt3.c:75`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L75) | `#define MOE_TOP_K` |
| `ModelWeights` | struct | [`progs/topogpt3/topogpt3.c:224`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L224) | `` |
| `NULL` | macro | [`progs/topogpt3/topogpt3.c:43`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L43) | `#define NULL` |
| `N_ANGULAR` | macro | [`progs/topogpt3/topogpt3.c:78`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L78) | `#define N_ANGULAR` |
| `N_EDGES` | macro | [`progs/topogpt3/topogpt3.c:80`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L80) | `#define N_EDGES` |
| `N_EDGE_TYPES` | macro | [`progs/topogpt3/topogpt3.c:79`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L79) | `#define N_EDGE_TYPES` |
| `N_EXPERTS` | macro | [`progs/topogpt3/topogpt3.c:74`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L74) | `#define N_EXPERTS` |
| `N_HEADS` | macro | [`progs/topogpt3/topogpt3.c:67`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L67) | `#define N_HEADS` |
| `N_KV_HEADS` | macro | [`progs/topogpt3/topogpt3.c:68`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L68) | `#define N_KV_HEADS` |
| `N_LAYERS` | macro | [`progs/topogpt3/topogpt3.c:72`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L72) | `#define N_LAYERS` |
| `N_NODES` | macro | [`progs/topogpt3/topogpt3.c:76`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L76) | `#define N_NODES` |
| `N_RADIAL` | macro | [`progs/topogpt3/topogpt3.c:77`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L77) | `#define N_RADIAL` |
| `N_SPECTRAL_LAYERS` | macro | [`progs/topogpt3/topogpt3.c:86`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L86) | `#define N_SPECTRAL_LAYERS` |
| `PI` | macro | [`progs/topogpt3/topogpt3.c:91`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L91) | `#define PI` |
| `READOUT_INNER` | macro | [`progs/topogpt3/topogpt3.c:88`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L88) | `#define READOUT_INNER` |
| `READ_TENSOR` | macro | [`progs/topogpt3/topogpt3.c:1310`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L1310) | `#define READ_TENSOR(dest, count)` |
| `READ_TENSOR16` | macro | [`progs/topogpt3/topogpt3.c:1480`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L1480) | `#define READ_TENSOR16(dest, count)` |
| `SEEK_CUR` | macro | [`progs/topogpt3/topogpt3.c:45`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L45) | `#define SEEK_CUR` |
| `SEEK_END` | macro | [`progs/topogpt3/topogpt3.c:46`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L46) | `#define SEEK_END` |
| `SEEK_SET` | macro | [`progs/topogpt3/topogpt3.c:44`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L44) | `#define SEEK_SET` |
| `SKIP_TENSOR` | macro | [`progs/topogpt3/topogpt3.c:1300`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L1300) | `#define SKIP_TENSOR()` |
| `SKIP_TENSOR16` | macro | [`progs/topogpt3/topogpt3.c:1470`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L1470) | `#define SKIP_TENSOR16()` |
| `SPECTRAL_LATENT_DIM` | macro | [`progs/topogpt3/topogpt3.c:81`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L81) | `#define SPECTRAL_LATENT_DIM` |
| `TOK_TAB_SIZE` | macro | [`progs/topogpt3/topogpt3.c:97`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L97) | `#define TOK_TAB_SIZE` |
| `TOK_VOCAB_SIZE` | macro | [`progs/topogpt3/topogpt3.c:98`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L98) | `#define TOK_VOCAB_SIZE` |
| `TORUS_GRID_H` | macro | [`progs/topogpt3/topogpt3.c:83`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L83) | `#define TORUS_GRID_H` |
| `TORUS_GRID_W` | macro | [`progs/topogpt3/topogpt3.c:84`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L84) | `#define TORUS_GRID_W` |
| `TORUS_TEMP` | macro | [`progs/topogpt3/topogpt3.c:93`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L93) | `#define TORUS_TEMP` |
| `VOCAB_SIZE` | macro | [`progs/topogpt3/topogpt3.c:65`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L65) | `#define VOCAB_SIZE` |
| `apply_repetition_penalty` | function | [`progs/topogpt3/topogpt3.c:1216`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L1216) | `static void apply_repetition_penalty(float *logits, int n, const int *tokens,                    ...` |
| `apply_temperature` | function | [`progs/topogpt3/topogpt3.c:1210`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L1210) | `static void apply_temperature(float *logits, int n, float temp)` |
| `apply_top_k` | function | [`progs/topogpt3/topogpt3.c:1229`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L1229) | `static void apply_top_k(float *logits, int n, int k)` |
| `attention_forward` | function | [`progs/topogpt3/topogpt3.c:978`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L978) | `static void attention_forward(const float *x, float *out, int layer_idx, int pos, int total_kv_co...` |
| `build_torus_graph` | function | [`progs/topogpt3/topogpt3.c:296`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L296) | `static void build_torus_graph(void)` |
| `cmul` | function | [`progs/topogpt3/topogpt3.c:664`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L664) | `static void cmul(float ar, float ai, float cr, float di, float *rr, float *ri)` |
| `decode_token` | function | [`progs/topogpt3/topogpt3.c:1614`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L1614) | `static void decode_token(int tid)` |
| `decode_token_tiktoken` | function | [`progs/topogpt3/topogpt3.c:1652`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L1652) | `static void decode_token_tiktoken(int tid)` |
| `fclose` | function | [`progs/topogpt3/topogpt3.c:37`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L37) | `extern int fclose(FILE *);` |
| `fflush` | function | [`progs/topogpt3/topogpt3.c:42`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L42) | `extern int fflush(FILE *);` |
| `filter1d` | function | [`progs/topogpt3/topogpt3.c:537`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L537) | `static void filter1d(const float *x, const float *kr, const float *ki,                       floa...` |
| `fopen` | function | [`progs/topogpt3/topogpt3.c:36`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L36) | `extern FILE *fopen(const char *, const char *);` |
| `forward` | function | [`progs/topogpt3/topogpt3.c:1128`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L1128) | `static void forward(const int *token_ids, int seq_len, float *logits_out)` |
| `fprintf` | function | [`progs/topogpt3/topogpt3.c:29`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L29) | `extern int fprintf(FILE *, const char *, ...);` |
| `fputc` | function | [`progs/topogpt3/topogpt3.c:34`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L34) | `extern int fputc(int, FILE *);` |
| `fputs` | function | [`progs/topogpt3/topogpt3.c:35`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L35) | `extern int fputs(const char *, FILE *);` |
| `fread` | function | [`progs/topogpt3/topogpt3.c:38`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L38) | `extern unsigned long fread(void *, unsigned long, unsigned long, FILE *);` |
| `free` | function | [`progs/topogpt3/topogpt3.c:48`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L48) | `extern void free(void *);` |
| `fseek` | function | [`progs/topogpt3/topogpt3.c:40`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L40) | `extern int fseek(FILE *, long, int);` |
| `ftell` | function | [`progs/topogpt3/topogpt3.c:41`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L41) | `extern long ftell(FILE *);` |
| `fwrite` | function | [`progs/topogpt3/topogpt3.c:39`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L39) | `extern unsigned long fwrite(const void *, unsigned long, unsigned long, FILE *);` |
| `gelu` | function | [`progs/topogpt3/topogpt3.c:400`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L400) | `static void gelu(float *x, int n)` |
| `generate` | function | [`progs/topogpt3/topogpt3.c:1725`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L1725) | `static void generate(const char *prompt, int max_new_tokens, float temperature,                  ...` |
| `generate_tokens` | function | [`progs/topogpt3/topogpt3.c:1661`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L1661) | `static void generate_tokens(int *prompt_tokens, int n_prompt, int max_new_tokens,                ...` |
| `ifft2d` | function | [`progs/topogpt3/topogpt3.c:580`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L580) | `static void ifft2d(float *data_r, float *data_i, int h, int w)` |
| `ifft_radix2` | function | [`progs/topogpt3/topogpt3.c:505`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L505) | `static void ifft_radix2(float *real, float *imag, int n)` |
| `interactive_mode` | function | [`progs/topogpt3/topogpt3.c:1736`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L1736) | `static void interactive_mode(void)` |
| `irfft` | function | [`progs/topogpt3/topogpt3.c:522`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L522) | `static void irfft(const float *Xr, const float *Xi, float *x, int n)` |
| `irfft2d` | function | [`progs/topogpt3/topogpt3.c:629`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L629) | `static void irfft2d(const float *in_r, const float *in_i, float *out,                      int h,...` |
| `load_token_file` | function | [`progs/topogpt3/topogpt3.c:1629`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L1629) | `static int load_token_file(const char *path, int *out_ids, int max_ids)` |
| `load_vocab` | function | [`progs/topogpt3/topogpt3.c:255`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L255) | `static void load_vocab(const char *path)` |
| `load_weights` | function | [`progs/topogpt3/topogpt3.c:1282`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L1282) | `static int load_weights(const char *path)` |
| `load_weights_auto` | function | [`progs/topogpt3/topogpt3.c:1583`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L1583) | `static int load_weights_auto(const char *path)` |
| `load_weights_fp16` | function | [`progs/topogpt3/topogpt3.c:1452`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L1452) | `static int load_weights_fp16(const char *path)` |
| `main` | function | [`progs/topogpt3/topogpt3.c:1885`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L1885) | `int main(int argc, char **argv)` |
| `malloc` | function | [`progs/topogpt3/topogpt3.c:47`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L47) | `extern void *malloc(unsigned long);` |
| `matvec` | function | [`progs/topogpt3/topogpt3.c:359`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L359) | `static void matvec(const float *W, const float *x, float *y, int rows, int cols)` |
| `matvec_bias` | function | [`progs/topogpt3/topogpt3.c:370`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L370) | `static void matvec_bias(const float *W, const float *b, const float *x, float *y,                ...` |
| `memcpy` | function | [`progs/topogpt3/topogpt3.c:49`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L49) | `extern void *memcpy(void *, const void *, unsigned long);` |
| `memset` | function | [`progs/topogpt3/topogpt3.c:50`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L50) | `extern void *memset(void *, int, unsigned long);` |
| `message_passing` | function | [`progs/topogpt3/topogpt3.c:843`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L843) | `static void message_passing(const float *node_feat, float *out,                              cons...` |
| `moe_forward` | function | [`progs/topogpt3/topogpt3.c:1078`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L1078) | `static void moe_forward(const float *x, float *out, const LayerWeights *lw)` |
| `precompute_rope` | function | [`progs/topogpt3/topogpt3.c:327`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L327) | `static void precompute_rope(void)` |
| `print_help` | function | [`progs/topogpt3/topogpt3.c:1850`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L1850) | `static void print_help(void)` |
| `printf` | function | [`progs/topogpt3/topogpt3.c:28`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L28) | `extern int printf(const char *, ...);` |
| `process_torus_grid` | function | [`progs/topogpt3/topogpt3.c:800`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L800) | `static void process_torus_grid(const float *grid, float *out, const LayerWeights *lw)` |
| `putchar` | function | [`progs/topogpt3/topogpt3.c:33`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L33) | `extern int putchar(int);` |
| `puts` | function | [`progs/topogpt3/topogpt3.c:32`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L32) | `extern int puts(const char *);` |
| `quat_hamilton` | function | [`progs/topogpt3/topogpt3.c:440`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L440) | `static void quat_hamilton(const float *a, const float *b, float *c)` |
| `quat_linear` | function | [`progs/topogpt3/topogpt3.c:448`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L448) | `static void quat_linear(const float *Ww, const float *Wx, const float *Wy, const float *Wz,      ...` |
| `quat_normalize` | function | [`progs/topogpt3/topogpt3.c:435`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L435) | `static void quat_normalize(float *q)` |
| `quat_spectral_layer_2d` | function | [`progs/topogpt3/topogpt3.c:695`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L695) | `static void quat_spectral_layer_2d(     const float *x, float *y,     const float *kr_w, const fl...` |
| `rfft` | function | [`progs/topogpt3/topogpt3.c:513`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L513) | `static void rfft(const float *x, float *Xr, float *Xi, int n)` |
| `rfft2d_real` | function | [`progs/topogpt3/topogpt3.c:602`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L602) | `static void rfft2d_real(const float *data, float *out_r, float *out_i,                          i...` |
| `rmsnorm` | function | [`progs/topogpt3/topogpt3.c:382`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L382) | `static void rmsnorm(const float *x, const float *w, float *y, int d)` |
| `sample` | function | [`progs/topogpt3/topogpt3.c:1248`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L1248) | `static int sample(const float *logits, int n)` |
| `silu` | function | [`progs/topogpt3/topogpt3.c:410`](https://github.com/grisuno/miniOS/blob/38764aba0302fd0e20e2ed0931ffbfe7fb9ffcf6/progs/topogpt3/topogpt3.c#L410) | `static void silu(float *x, int n)` |

Next: [SYMBOLS_p24.md](Agent-SYMBOLS_p24)
