# API (page 10 of 21)
Previous: [API_p9.md](Agent-API_p9)

## net/tls_crypto.c
Depends on: [`headers/tls.h`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/headers/tls.h), [`headers/tls_port.h`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/headers/tls_port.h)
- `sha256_rotr` (function) [`net/tls_crypto.c:33`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L33) `static unsigned sha256_rotr(unsigned x, unsigned n)`
- `sha256_init` (function) [`net/tls_crypto.c:37`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L37) `void sha256_init(struct sha256_ctx *c)`
- `sha256_block` (function) [`net/tls_crypto.c:50`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L50) `static void sha256_block(struct sha256_ctx *c, const unsigned char *p)`
- `sha256_update` (function) [`net/tls_crypto.c:80`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L80) `void sha256_update(struct sha256_ctx *c, const unsigned char *data, unsigned len)`
- `sha256_final` (function) [`net/tls_crypto.c:105`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L105) `void sha256_final(struct sha256_ctx *c, unsigned char out[32])`
- `sha256` (function) [`net/tls_crypto.c:126`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L126) `void sha256(const unsigned char *data, unsigned len, unsigned char out[32])`
- `hmac_sha256` (function) [`net/tls_crypto.c:135`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L135) `void hmac_sha256(const unsigned char *key, unsigned klen,
                 const unsigned char *d...`
- `p_hash` (function) [`net/tls_crypto.c:165`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L165) `static void p_hash(const unsigned char *secret, unsigned secret_len,
                   const uns...`
- `tls_prf` (function) [`net/tls_crypto.c:188`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L188) `void tls_prf(const unsigned char *secret, unsigned secret_len,
             const char *label, co...`
- `aes_xtime` (function) [`net/tls_crypto.c:230`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L230) `static unsigned aes_xtime(unsigned x)`
- `aes_key_expand` (function) [`net/tls_crypto.c:235`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L235) `static void aes_key_expand(const unsigned char key[16], unsigned rk[44])`
- `aes_mixcol` (function) [`net/tls_crypto.c:253`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L253) `static void aes_mixcol(unsigned a0, unsigned a1, unsigned a2, unsigned a3,
                      ...`
- `aes128_encrypt_block` (function) [`net/tls_crypto.c:263`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L263) `void aes128_encrypt_block(const unsigned char key[16],
                          const unsigned c...`
- `gf_shift_right` (function) [`net/tls_crypto.c:321`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L321) `static gf128 gf_shift_right(gf128 v)`
- `word` (function) [`net/tls_crypto.c:326`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L326) `* of the low word (hi holds bits 64..127, lo bits 0..63). Masked in, * so the shift never branches on key bits. */...`
- `gf_mul` (function) [`net/tls_crypto.c:334`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L334) `static gf128 gf_mul(gf128 z, gf128 h)` -- z = z * h, in GF(2^128), MSB-first.
- `gf_put` (function) [`net/tls_crypto.c:351`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L351) `static gf128 gf_put(const unsigned char *p)`
- `ghash_blocks` (function) [`net/tls_crypto.c:361`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L361) `static gf128 ghash_blocks(gf128 z, gf128 h, const unsigned char *data, unsigned len)`
- `gcm_tag_core` (function) [`net/tls_crypto.c:384`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L384) `static void gcm_tag_core(const unsigned char key[16],
                         const unsigned cha...` -- if (len > 0) { unsigned char pad[16]; gf128 b; TLS_MEMSET(pad, 0, 16); TLS_MEMCPY(pad, data, len); b = gf_put(pad)...
- `gcm_ctr_core` (function) [`net/tls_crypto.c:427`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L427) `static void gcm_ctr_core(const unsigned char key[16],
                         const unsigned cha...`
- `tls_nonce` (function) [`net/tls_crypto.c:450`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L450) `static void tls_nonce(const unsigned char salt[4], unsigned long long seq,
                      ...` -- TLS_MEMCPY(blk, nonce, 12); blk[12] = (unsigned char)(ctr >> 24); blk[13] = (unsigned char)(ctr >> 16); blk[14] =...
- `gcm_tag` (function) [`net/tls_crypto.c:457`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L457) `static void gcm_tag(const unsigned char key[16], const unsigned char salt[4],
                   ...`
- `gcm_ctr` (function) [`net/tls_crypto.c:467`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L467) `static void gcm_ctr(const unsigned char key[16], const unsigned char salt[4],
                   ...`
- `aes128_gcm_seal` (function) [`net/tls_crypto.c:475`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L475) `int aes128_gcm_seal(const unsigned char key[16],
                    const unsigned char salt[4],...`
- `aes128_gcm_open` (function) [`net/tls_crypto.c:487`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L487) `int aes128_gcm_open(const unsigned char key[16],
                    const unsigned char salt[4],...`
- `aes128_gcm_seal_core` (function) [`net/tls_crypto.c:505`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L505) `int aes128_gcm_seal_core(const unsigned char key[16],
                         const unsigned cha...`
- `aes128_gcm_open_core` (function) [`net/tls_crypto.c:516`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L516) `int aes128_gcm_open_core(const unsigned char key[16],
                         const unsigned cha...`
- `bn_zero` (function) [`net/tls_crypto.c:537`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L537) `static void bn_zero(unsigned *a, int nw)`
- `bn_is_zero` (function) [`net/tls_crypto.c:542`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L542) `static int bn_is_zero(const unsigned *a, int nw)`
- `bn_cmp` (function) [`net/tls_crypto.c:549`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L549) `static int bn_cmp(const unsigned *a, const unsigned *b, int nw)`
- `bn_add` (function) [`net/tls_crypto.c:559`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L559) `static unsigned bn_add(const unsigned *a, const unsigned *b, unsigned *r, int nw)` -- for (i = 0; i < nw; i++) v |= a[i]; return v == 0; } static int bn_cmp(const unsigned *a, const unsigned *b, int nw)...
- `bn_sub` (function) [`net/tls_crypto.c:571`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L571) `static unsigned bn_sub(const unsigned *a, const unsigned *b, unsigned *r, int nw)` -- /* r = a + b; returns carry out. static unsigned bn_add(const unsigned *a, const unsigned *b, unsigned *r, int nw) {...
- `bn_dbl_mod` (function) [`net/tls_crypto.c:584`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L584) `static void bn_dbl_mod(const unsigned *a, const unsigned *n, const unsigned *v,
                 ...` -- r = 2a mod n, for a < n. v = 2^(32nw) mod n = 2^(32nw) - n (the * Montgomery "one"): 2a + carry means 2a - 2^(32nw)...
- `bn_mont_mul` (function) [`net/tls_crypto.c:596`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L596) `static void bn_mont_mul(const unsigned *a, const unsigned *b, const unsigned *n,
                ...` -- Montgomery multiplication. n is odd, n0inv = -n^(-1) mod 2^32. r = a*b*R^-1 mod n, R = 2^(32nw). * a, b < n.
- `bn_mont_n0inv` (function) [`net/tls_crypto.c:635`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L635) `static unsigned bn_mont_n0inv(unsigned n0)` -- carry = v >> 32; } s = (unsigned long long)t[nw] + carry; t[nw - 1] = (unsigned)s; t[nw] = t[nw + 1] + (unsigned)(s...
- `bn_mont_r2` (function) [`net/tls_crypto.c:643`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L643) `static void bn_mont_r2(const unsigned *n, const unsigned *v, int nw,
                       unsig...` -- } else { for (i = 0; i < nw; i++) r[i] = t[i]; } } /* -n^(-1) mod 2^32 via Newton iteration (n0 must be odd). static...
- `bn_from_be` (function) [`net/tls_crypto.c:663`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L663) `static void bn_from_be(const unsigned char *bytes, unsigned len,
                       unsigned ...`
- `bn_to_be` (function) [`net/tls_crypto.c:671`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L671) `static void bn_to_be(const unsigned *a, unsigned char *out, unsigned len)`
- `mont_init` (function) [`net/tls_crypto.c:677`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L677) `static void mont_init(struct mont_ctx *m, const unsigned char *p_bytes,
                      uns...`
- `mont_to` (function) [`net/tls_crypto.c:689`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L689) `static void mont_to(struct mont_ctx *m, const unsigned *a, unsigned *r)`
- `mont_from` (function) [`net/tls_crypto.c:693`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L693) `static void mont_from(struct mont_ctx *m, const unsigned *a, unsigned *r)`
- `mont_mul` (function) [`net/tls_crypto.c:700`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L700) `static void mont_mul(struct mont_ctx *m, const unsigned *a, const unsigned *b,
                  ...`
- `mont_sqr` (function) [`net/tls_crypto.c:705`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L705) `static void mont_sqr(struct mont_ctx *m, const unsigned *a, unsigned *r)`
- `mont_add` (function) [`net/tls_crypto.c:712`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L712) `static void mont_add(struct mont_ctx *m, const unsigned *a, const unsigned *b,
                  ...` -- Field add/sub over the mont modulus (in Montgomery domain).
- `mont_sub` (function) [`net/tls_crypto.c:721`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L721) `static void mont_sub(struct mont_ctx *m, const unsigned *a, const unsigned *b,
                  ...`
- `mont_inv` (function) [`net/tls_crypto.c:736`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L736) `static void mont_inv(struct mont_ctx *m, const unsigned *a, unsigned *r)` -- Field inverse via Fermat: a^(p-2) mod p (a in Montgomery domain; * the result stays in Montgomery domain).
- `ec_init` (function) [`net/tls_crypto.c:848`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L848) `static void ec_init(struct ec_curve *c, const unsigned char *p,
                    const unsigne...`
- `jpt_is_inf` (function) [`net/tls_crypto.c:865`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L865) `static int jpt_is_inf(const struct jpt *p, int nw)`
- `jpt_set_inf` (function) [`net/tls_crypto.c:869`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L869) `static void jpt_set_inf(struct jpt *p, int nw)`
- `jpt_copy` (function) [`net/tls_crypto.c:875`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L875) `static void jpt_copy(struct jpt *d, const struct jpt *s, int nw)`
- `jpt_cswap` (function) [`net/tls_crypto.c:885`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L885) `static void jpt_cswap(struct jpt *a, struct jpt *b, unsigned mask, int nw)` -- bn_zero(p->y, nw); bn_zero(p->z, nw); } static void jpt_copy(struct jpt *d, const struct jpt *s, int nw) { int i...
- `jpt_dbl` (function) [`net/tls_crypto.c:896`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L896) `static void jpt_dbl(struct ec_curve *c, const struct jpt *p1, struct jpt *p3)` -- } /* Constant-time swap of two points on a 0/~0 mask. static void jpt_cswap(struct jpt *a, struct jpt *b, unsigned...
- `jpt_add` (function) [`net/tls_crypto.c:936`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L936) `static void jpt_add(struct ec_curve *c, const struct jpt *p1, const struct jpt *p2,
             ...` -- mont_sqr(m, E, F); mont_add(m, D, D, t);          /* 2D mont_sub(m, F, t, p3->x);      /* X3 = F - 2D mont_sub(m, D...
- `jpt_scalar_mult` (function) [`net/tls_crypto.c:980`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L980) `static void jpt_scalar_mult(struct ec_curve *c, const struct jpt *base,
                         ...` -- Constant-iteration scalar multiplication: the classic ladder. * Fixed iteration count, no table lookups indexed by...
- `jpt_to_affine` (function) [`net/tls_crypto.c:1007`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L1007) `static void jpt_to_affine(struct ec_curve *c, const struct jpt *p,
                          unsi...` -- Affine from Jacobian: x = X/Z^2, y = Y/Z^3.
- `jpt_from_affine` (function) [`net/tls_crypto.c:1032`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L1032) `static int jpt_from_affine(struct ec_curve *c, const unsigned char *x_bytes,
                    ...` -- Affine from bytes with on-curve validation.
- `ec_curve_by_id` (function) [`net/tls_crypto.c:1076`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L1076) `static struct ec_curve *ec_curve_by_id(int curve)`
- `ec_boot` (function) [`net/tls_crypto.c:1080`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L1080) `static void ec_boot(void)`
- `p256_scalar_mult` (function) [`net/tls_crypto.c:1088`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L1088) `int p256_scalar_mult(const unsigned char scalar[32],
                     const unsigned char qx[...`
- `p384_scalar_mult` (function) [`net/tls_crypto.c:1101`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L1101) `int p384_scalar_mult(const unsigned char scalar[48],
                     const unsigned char qx[...`
- `p256_ecdh` (function) [`net/tls_crypto.c:1114`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L1114) `int p256_ecdh(const unsigned char priv[32],
              const unsigned char peer_x[32], const u...`
- `der_parse_sig` (function) [`net/tls_crypto.c:1129`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L1129) `static int der_parse_sig(const unsigned char *sig, unsigned sig_len,
                         con...`
- `ecdsa_verify` (function) [`net/tls_crypto.c:1163`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L1163) `int ecdsa_verify(int curve, const unsigned char pub_x[], const unsigned char pub_y[],
           ...`
- `rsa_verify_digestinfo` (function) [`net/tls_crypto.c:1261`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L1261) `static int rsa_verify_digestinfo(const unsigned char *em, unsigned em_len,
                      ...` -- EMSA-PKCS1-v1_5 DigestInfo check for an arbitrary hash: the encoding is 00 01 FF..
- `rsa_pkcs1_verify_raw` (function) [`net/tls_crypto.c:1285`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L1285) `static int rsa_pkcs1_verify_raw(const unsigned char *n, unsigned n_len,
                         ...` -- diff |= em[i] ^ 0xff; } if (i >= em_len) return -1;         /* no separator if (i < 10) return -1;              /*...
- `rsa_pkcs1_verify_sha256` (function) [`net/tls_crypto.c:1326`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L1326) `int rsa_pkcs1_verify_sha256(const unsigned char *n, unsigned n_len,
                            c...`
- `rsa_pkcs1_verify_sha384` (function) [`net/tls_crypto.c:1340`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L1340) `int rsa_pkcs1_verify_sha384(const unsigned char *n, unsigned n_len,
                            c...`
- `sha384_rotr` (function) [`net/tls_crypto.c:1386`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L1386) `static unsigned long long sha384_rotr(unsigned long long x, unsigned n)`
- `sha384_raw` (function) [`net/tls_crypto.c:1390`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L1390) `static void sha384_raw(const unsigned char *data, unsigned len,
                       unsigned c...`
- `sha384` (function) [`net/tls_crypto.c:1506`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L1506) `void sha384(const unsigned char *data, unsigned len, unsigned char out[48])`
- `p256_point_valid` (function) [`net/tls_crypto.c:1512`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L1512) `int p256_point_valid(const unsigned char x[32], const unsigned char y[32])`
- `p256_pub` (function) [`net/tls_crypto.c:1520`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L1520) `int p256_pub(const unsigned char priv[32],
             unsigned char x[32], unsigned char y[32])`
- `p256_scalar_valid` (function) [`net/tls_crypto.c:1539`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_crypto.c#L1539) `int p256_scalar_valid(const unsigned char scalar[32])`

## net/tls_x509.c
Depends on: [`headers/tls.h`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/headers/tls.h), [`headers/tls_port.h`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/headers/tls_port.h)
- `oid_eq` (function) [`net/tls_x509.c:36`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_x509.c#L36) `static int oid_eq(const unsigned char *bytes, unsigned len,
                  const unsigned char...`
- `der_next` (function) [`net/tls_x509.c:51`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_x509.c#L51) `static int der_next(const unsigned char *p, unsigned limit, unsigned *pos,
                    st...` -- Parse the TLV at p[pos]; advances pos to the first byte after it. * Returns 0 on success, -1 on any bound violation.
- `der_container` (function) [`net/tls_x509.c:82`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_x509.c#L82) `static int der_container(const unsigned char *p, unsigned limit, unsigned *pos,
                 ...` -- len = (len << 8) | p[(*pos)++]; } } else { len = p[(*pos)++]; } if (len > limit - *pos) return -1; out->val = p +...
- `days_from_civil` (function) [`net/tls_x509.c:94`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_x509.c#L94) `static long days_from_civil(int y, int m, int d)`
- `der_time_to_days` (function) [`net/tls_x509.c:106`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_x509.c#L106) `static long der_time_to_days(const struct der_tlv *t)` -- /* ---- Time ---- static long days_from_civil(int y, int m, int d) { long era, doe, yoe; int doy; y -= m <= 2 ?
- `name_find_cn` (function) [`net/tls_x509.c:135`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_x509.c#L135) `static int name_find_cn(const unsigned char *p, unsigned limit,
                        struct x5...` -- } if (mon < 1 || mon > 12 || day < 1 || day > 31 || year < 1970 || year > 2100) return -1; return...
- `san_add` (function) [`net/tls_x509.c:178`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_x509.c#L178) `static void san_add(struct x509_sans *out, const unsigned char *v, unsigned len)`
- `san_parse` (function) [`net/tls_x509.c:186`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_x509.c#L186) `static void san_parse(const unsigned char *p, unsigned limit,
                      struct x509_s...` -- struct x509_sans { unsigned char dns[TLS_SAN_MAX][64]; unsigned      len[TLS_SAN_MAX]; int           count; }...
- `spki_parse` (function) [`net/tls_x509.c:203`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_x509.c#L203) `static int spki_parse(const unsigned char *p, unsigned limit,
                      struct tls_pu...` -- unsigned seq_len, pos = 0; out->count = 0; if (der_container(p, limit, &pos, &seq, &seq_len) != 0) return; pos = 0...
- `cert_parse` (function) [`net/tls_x509.c:279`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_x509.c#L279) `static int cert_parse(const unsigned char *der, unsigned len,
                      struct x509_c...`
- `ascii_lower` (function) [`net/tls_x509.c:392`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_x509.c#L392) `static int ascii_lower(int c)`
- `host_match_exact` (function) [`net/tls_x509.c:397`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_x509.c#L397) `static int host_match_exact(const char *host, const unsigned char *name,
                        ...` -- } } } } return 0; } /* ---- Hostname matching ---- static int ascii_lower(int c) { return (c >= 'A' && c <= 'Z') ? c...
- `host_match_wildcard` (function) [`net/tls_x509.c:410`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_x509.c#L410) `static int host_match_wildcard(const char *host, const unsigned char *name,
                     ...` -- Wildcard: "*.example.com" matches exactly one label ("a.example.com", * never "a.b.example.com" nor "example.com").
- `host_matches` (function) [`net/tls_x509.c:431`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_x509.c#L431) `static int host_matches(const char *host, const struct x509_cert *leaf)`
- `tls_x509_parse_pubkey` (function) [`net/tls_x509.c:452`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_x509.c#L452) `int tls_x509_parse_pubkey(const unsigned char *der, unsigned len,
                          struc...`
- `pubkey_equal` (function) [`net/tls_x509.c:468`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_x509.c#L468) `static int pubkey_equal(const struct tls_pubkey *a, const struct tls_pubkey *b)` -- Trust anchors are matched by public key, not by self-signature: a presented root is often a cross-signed copy...
- `cert_verify_signature` (function) [`net/tls_x509.c:479`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_x509.c#L479) `static int cert_verify_signature(const struct x509_cert *cert,
                                 c...` -- signature-verified: an attacker cannot present a top cert carrying an embedded root's public key unless the chain...
- `tls_x509_verify_chain` (function) [`net/tls_x509.c:521`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/net/tls_x509.c#L521) `int tls_x509_verify_chain(const unsigned char *chain, unsigned chain_len,
                       ...`

## progs/asm/aes.s
- `aes_rk` (function) [`progs/asm/aes.s:3`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/aes.s#L3)
- `aes_sb` (function) [`progs/asm/aes.s:7`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/aes.s#L7)
- `aes_rc` (function) [`progs/asm/aes.s:11`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/aes.s#L11)
- `aes_st` (function) [`progs/asm/aes.s:15`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/aes.s#L15)
- `aes_iv` (function) [`progs/asm/aes.s:19`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/aes.s#L19)
- `aes_read_all` (function) [`progs/asm/aes.s:23`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/aes.s#L23)
- `aes_write_all` (function) [`progs/asm/aes.s:238`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/aes.s#L238)
- `aes_has` (function) [`progs/asm/aes.s:345`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/aes.s#L345)
- `hex_val` (function) [`progs/asm/aes.s:498`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/aes.s#L498)
- `aes_parse_hex` (function) [`progs/asm/aes.s:620`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/aes.s#L620)
- `aes_gf_mul` (function) [`progs/asm/aes.s:783`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/aes.s#L783)
- `aes_xtime` (function) [`progs/asm/aes.s:884`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/aes.s#L884)
- `aes_rotl8` (function) [`progs/asm/aes.s:933`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/aes.s#L933)
- `aes_init_tables` (function) [`progs/asm/aes.s:970`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/aes.s#L970)
- `aes_key_expand` (function) [`progs/asm/aes.s:1197`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/aes.s#L1197)
- `aes_add_round_key` (function) [`progs/asm/aes.s:1646`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/aes.s#L1646)
- `aes_sub_bytes` (function) [`progs/asm/aes.s:1721`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/aes.s#L1721)
- `aes_shift_rows` (function) [`progs/asm/aes.s:1774`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/aes.s#L1774)
- `aes_mix_columns` (function) [`progs/asm/aes.s:1993`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/aes.s#L1993)
- `aes_cipher` (function) [`progs/asm/aes.s:2466`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/aes.s#L2466)
- `aes_iv_increment` (function) [`progs/asm/aes.s:2565`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/aes.s#L2565)
- `aes_ctr_crypt` (function) [`progs/asm/aes.s:2648`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/aes.s#L2648)
- `aes_hdr_put` (function) [`progs/asm/aes.s:2791`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/aes.s#L2791)
- `aes_hdr_get` (function) [`progs/asm/aes.s:2906`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/aes.s#L2906)
- `aes_tool_name` (function) [`progs/asm/aes.s:3059`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/aes.s#L3059)
- `aes_run` (function) [`progs/asm/aes.s:3077`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/aes.s#L3077)
- `main` (function) [`progs/asm/aes.s:3807`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/aes.s#L3807)

## progs/asm/cp.s
- `main` (function) [`progs/asm/cp.s:3`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/cp.s#L3)

## progs/asm/cvmfmt.s
- `fwin` (function) [`progs/asm/cvmfmt.s:3`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/cvmfmt.s#L3)
- `fcanary` (function) [`progs/asm/cvmfmt.s:7`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/cvmfmt.s#L7)
- `main` (function) [`progs/asm/cvmfmt.s:11`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/cvmfmt.s#L11)

## progs/asm/fib.s
- `fib` (function) [`progs/asm/fib.s:3`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/fib.s#L3)
- `main` (function) [`progs/asm/fib.s:61`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/fib.s#L61)

## progs/asm/freedom.s
- `tls_close` (function) [`progs/asm/freedom.s:3`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L3)
- `f_host` (function) [`progs/asm/freedom.s:24`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L24)
- `f_path` (function) [`progs/asm/freedom.s:28`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L28)
- `f_port` (function) [`progs/asm/freedom.s:32`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L32)
- `f_secure` (function) [`progs/asm/freedom.s:36`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L36)
- `f_loc` (function) [`progs/asm/freedom.s:40`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L40)
- `f_redir` (function) [`progs/asm/freedom.s:44`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L44)
- `f_status` (function) [`progs/asm/freedom.s:48`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L48)
- `f_clen` (function) [`progs/asm/freedom.s:52`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L52)
- `f_has_clen` (function) [`progs/asm/freedom.s:56`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L56)
- `f_chunked` (function) [`progs/asm/freedom.s:60`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L60)
- `f_hdr` (function) [`progs/asm/freedom.s:64`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L64)
- `f_hlen` (function) [`progs/asm/freedom.s:68`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L68)
- `f_tag` (function) [`progs/asm/freedom.s:72`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L72)
- `f_suppress` (function) [`progs/asm/freedom.s:76`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L76)
- `f_comment` (function) [`progs/asm/freedom.s:80`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L80)
- `f_cmdash` (function) [`progs/asm/freedom.s:84`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L84)
- `f_tagn` (function) [`progs/asm/freedom.s:88`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L88)
- `f_tagnlen` (function) [`progs/asm/freedom.s:92`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L92)
- `f_ent` (function) [`progs/asm/freedom.s:96`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L96)
- `f_entlen` (function) [`progs/asm/freedom.s:100`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L100)
- `f_ws` (function) [`progs/asm/freedom.s:104`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L104)
- `f_utbuf` (function) [`progs/asm/freedom.s:108`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L108)
- `f_utlen` (function) [`progs/asm/freedom.s:112`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L112)
- `f_utrem` (function) [`progs/asm/freedom.s:116`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L116)
- `f_attr_on` (function) [`progs/asm/freedom.s:120`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L120)
- `f_waitq` (function) [`progs/asm/freedom.s:124`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L124)
- `f_inval` (function) [`progs/asm/freedom.s:128`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L128)
- `f_inval2` (function) [`progs/asm/freedom.s:132`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L132)
- `f_attr` (function) [`progs/asm/freedom.s:136`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L136)
- `f_attrlen` (function) [`progs/asm/freedom.s:140`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L140)
- `f_val` (function) [`progs/asm/freedom.s:144`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L144)
- `f_vallen` (function) [`progs/asm/freedom.s:148`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L148)
- `f_id` (function) [`progs/asm/freedom.s:152`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L152)
- `f_idlen` (function) [`progs/asm/freedom.s:156`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L156)
- `f_cls` (function) [`progs/asm/freedom.s:160`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L160)
- `f_clslen` (function) [`progs/asm/freedom.s:164`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L164)
- `f_href` (function) [`progs/asm/freedom.s:168`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L168)
- `f_hreflen` (function) [`progs/asm/freedom.s:172`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L172)
- `f_rel_ss` (function) [`progs/asm/freedom.s:176`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L176)
- `f_styleattr` (function) [`progs/asm/freedom.s:180`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L180)
- `f_stylelen` (function) [`progs/asm/freedom.s:184`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L184)
- `f_dump_css` (function) [`progs/asm/freedom.s:188`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L188)
- `f_dump_dom` (function) [`progs/asm/freedom.s:192`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L192)
- `f_mode` (function) [`progs/asm/freedom.s:196`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L196)
- `f_rawcap` (function) [`progs/asm/freedom.s:200`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L200)
- `f_depth` (function) [`progs/asm/freedom.s:204`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L204)
- `f_dom` (function) [`progs/asm/freedom.s:208`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L208)
- `f_domlen` (function) [`progs/asm/freedom.s:212`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L212)
- `f_css` (function) [`progs/asm/freedom.s:216`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L216)
- `f_csslen` (function) [`progs/asm/freedom.s:220`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L220)
- `f_linkhost` (function) [`progs/asm/freedom.s:224`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L224)
- `f_linkpath` (function) [`progs/asm/freedom.s:228`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L228)
- `f_linkn` (function) [`progs/asm/freedom.s:232`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L232)
- `f_cstage` (function) [`progs/asm/freedom.s:236`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L236)
- `f_csize` (function) [`progs/asm/freedom.s:240`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L240)
- `f_crem` (function) [`progs/asm/freedom.s:244`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L244)
- `f_bdone` (function) [`progs/asm/freedom.s:248`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L248)
- `atoi` (function) [`progs/asm/freedom.s:252`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L252)
- `append` (function) [`progs/asm/freedom.s:338`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L338)
- `ci_lower` (function) [`progs/asm/freedom.s:437`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L437)
- `ci_starts` (function) [`progs/asm/freedom.s:486`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L486)
- `ci_eq` (function) [`progs/asm/freedom.s:559`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L559)
- `ci_index` (function) [`progs/asm/freedom.s:656`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L656)
- `looks_like_url` (function) [`progs/asm/freedom.s:715`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L715)
- `has_scheme` (function) [`progs/asm/freedom.s:789`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L789)
- `make_search` (function) [`progs/asm/freedom.s:1064`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L1064)
- `split_url` (function) [`progs/asm/freedom.s:1295`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L1295)
- `resolve_redirect` (function) [`progs/asm/freedom.s:1810`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L1810)
- `put_ws` (function) [`progs/asm/freedom.s:2333`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L2333)
- `put_utf` (function) [`progs/asm/freedom.s:2379`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L2379)
- `put_text` (function) [`progs/asm/freedom.s:2915`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L2915)
- `put_entity` (function) [`progs/asm/freedom.s:3018`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L3018)
- `css_append` (function) [`progs/asm/freedom.s:3849`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L3849)
- `css_line` (function) [`progs/asm/freedom.s:3920`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L3920)
- `dom_append` (function) [`progs/asm/freedom.s:3978`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L3978)
- `dom_space` (function) [`progs/asm/freedom.s:4049`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L4049)
- `dom_nl` (function) [`progs/asm/freedom.s:4083`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L4083)
- `record_attr` (function) [`progs/asm/freedom.s:4117`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L4117)
- `is_void_tag` (function) [`progs/asm/freedom.s:4449`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L4449)
- `classify_tag` (function) [`progs/asm/freedom.s:4757`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L4757)
- `body_byte` (function) [`progs/asm/freedom.s:5961`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L5961)
- `head_line` (function) [`progs/asm/freedom.s:7203`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L7203)
- `parse_head` (function) [`progs/asm/freedom.s:7460`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L7460)
- `recv_body` (function) [`progs/asm/freedom.s:7676`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L7676)
- `send_all` (function) [`progs/asm/freedom.s:7736`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L7736)
- `fetch` (function) [`progs/asm/freedom.s:7810`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L7810)
- `fetch_css` (function) [`progs/asm/freedom.s:9293`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L9293)
- `print_css_dump` (function) [`progs/asm/freedom.s:10112`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L10112)
- `print_dom_dump` (function) [`progs/asm/freedom.s:10212`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L10212)
- `main` (function) [`progs/asm/freedom.s:10291`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/freedom.s#L10291)

## progs/asm/http.s
- `atoi` (function) [`progs/asm/http.s:3`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/http.s#L3)
- `main` (function) [`progs/asm/http.s:89`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/http.s#L89)

## progs/asm/json.s
- `js_key` (function) [`progs/asm/json.s:3`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/json.s#L3)
- `js_str` (function) [`progs/asm/json.s:7`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/json.s#L7)
- `js_type` (function) [`progs/asm/json.s:11`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/json.s#L11)
- `js_num` (function) [`progs/asm/json.s:15`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/json.s#L15)
- `js_first` (function) [`progs/asm/json.s:19`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/json.s#L19)
- `js_count` (function) [`progs/asm/json.s:23`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/json.s#L23)
- `js_next` (function) [`progs/asm/json.s:27`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/json.s#L27)
- `js_n` (function) [`progs/asm/json.s:31`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/json.s#L31)
- `js_pool` (function) [`progs/asm/json.s:35`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/json.s#L35)
- `js_plen` (function) [`progs/asm/json.s:39`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/json.s#L39)
- `js_src` (function) [`progs/asm/json.s:43`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/json.s#L43)
- `js_pos` (function) [`progs/asm/json.s:47`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/json.s#L47)
- `js_len` (function) [`progs/asm/json.s:51`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/json.s#L51)
- `js_err` (function) [`progs/asm/json.s:55`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/json.s#L55)
- `js_read_all` (function) [`progs/asm/json.s:59`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/json.s#L59)
- `js_new` (function) [`progs/asm/json.s:274`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/json.s#L274)
- `js_skip_ws` (function) [`progs/asm/json.s:306`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/json.s#L306)
- `js_peek` (function) [`progs/asm/json.s:397`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/json.s#L397)
- `js_parse_string` (function) [`progs/asm/json.s:437`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/json.s#L437)
- `js_parse_number` (function) [`progs/asm/json.s:851`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/json.s#L851)
- `js_key_match` (function) [`progs/asm/json.s:947`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/json.s#L947)
- `js_parse_object` (function) [`progs/asm/json.s:983`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/json.s#L983)
- `js_parse_array` (function) [`progs/asm/json.s:1335`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/json.s#L1335)
- `js_parse_value` (function) [`progs/asm/json.s:1594`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/json.s#L1594)
- `js_indent` (function) [`progs/asm/json.s:2481`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/json.s#L2481)
- `js_print_str` (function) [`progs/asm/json.s:2524`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/json.s#L2524)
- `js_print_value` (function) [`progs/asm/json.s:2747`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/json.s#L2747)
- `js_find_member` (function) [`progs/asm/json.s:3313`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/json.s#L3313)
- `js_array_at` (function) [`progs/asm/json.s:3391`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/json.s#L3391)
- `js_query` (function) [`progs/asm/json.s:3460`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/json.s#L3460)
- `main` (function) [`progs/asm/json.s:3772`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/json.s#L3772)

## progs/asm/ldhello.s
- `main` (function) [`progs/asm/ldhello.s:3`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/ldhello.s#L3)

## progs/asm/lz4.s
- `lz4_has` (function) [`progs/asm/lz4.s:3`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/lz4.s#L3)
- `lz4_read_all` (function) [`progs/asm/lz4.s:156`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/lz4.s#L156)
- `lz4_write_all` (function) [`progs/asm/lz4.s:371`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/lz4.s#L371)
- `lz4_compress_file` (function) [`progs/asm/lz4.s:478`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/lz4.s#L478)
- `lz4_decompress_file` (function) [`progs/asm/lz4.s:791`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/lz4.s#L791)
- `main` (function) [`progs/asm/lz4.s:1228`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/lz4.s#L1228)

## progs/asm/lzss.s
- `lz_win` (function) [`progs/asm/lzss.s:3`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/lzss.s#L3)
- `lz_src` (function) [`progs/asm/lzss.s:7`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/lzss.s#L7)
- `lz_srclen` (function) [`progs/asm/lzss.s:11`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/lzss.s#L11)
- `lz_srcpos` (function) [`progs/asm/lzss.s:15`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/lzss.s#L15)
- `lz_dst` (function) [`progs/asm/lzss.s:19`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/lzss.s#L19)
- `lz_dstcap` (function) [`progs/asm/lzss.s:23`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/lzss.s#L23)
- `lz_dstlen` (function) [`progs/asm/lzss.s:27`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/lzss.s#L27)
- `lz_err` (function) [`progs/asm/lzss.s:31`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/lzss.s#L31)
- `lz_buf` (function) [`progs/asm/lzss.s:35`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/lzss.s#L35)
- `lz_mask` (function) [`progs/asm/lzss.s:39`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/lzss.s#L39)
- `lz_in_getc` (function) [`progs/asm/lzss.s:43`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/lzss.s#L43)
- `lz_out_put` (function) [`progs/asm/lzss.s:79`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/lzss.s#L79)
- `lz_putbit1` (function) [`progs/asm/lzss.s:116`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/lzss.s#L116)
- `lz_putbit0` (function) [`progs/asm/lzss.s:174`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/lzss.s#L174)
- `lz_flush_bits` (function) [`progs/asm/lzss.s:223`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/lzss.s#L223)
- `lz_out_literal` (function) [`progs/asm/lzss.s:251`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/lzss.s#L251)
- `lz_out_pair` (function) [`progs/asm/lzss.s:321`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/lzss.s#L321)
- `lz_next_mb` (function) [`progs/asm/lzss.s:447`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/lzss.s#L447)
- `lz_encode` (function) [`progs/asm/lzss.s:451`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/lzss.s#L451)
- `lz_getbit` (function) [`progs/asm/lzss.s:1051`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/lzss.s#L1051)
- `lz_decode` (function) [`progs/asm/lzss.s:1171`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/lzss.s#L1171)
- `lz_hdr_put` (function) [`progs/asm/lzss.s:1514`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/lzss.s#L1514)
- `lz_hdr_get` (function) [`progs/asm/lzss.s:1629`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/lzss.s#L1629)
- `lz_has` (function) [`progs/asm/lzss.s:1782`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/lzss.s#L1782)
- `lz_read_all` (function) [`progs/asm/lzss.s:1935`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/lzss.s#L1935)
- `lz_write_all` (function) [`progs/asm/lzss.s:2150`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/lzss.s#L2150)
- `lz_compress` (function) [`progs/asm/lzss.s:2257`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/lzss.s#L2257)
- `lz_decompress` (function) [`progs/asm/lzss.s:2628`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/lzss.s#L2628)
- `main` (function) [`progs/asm/lzss.s:3178`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/lzss.s#L3178)

## progs/asm/mtop.s
- `h_cpu` (function) [`progs/asm/mtop.s:3`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/mtop.s#L3)
- `h_mem` (function) [`progs/asm/mtop.s:7`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/mtop.s#L7)
- `h_fill` (function) [`progs/asm/mtop.s:11`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/mtop.s#L11)
- `last_dns` (function) [`progs/asm/mtop.s:15`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/mtop.s#L15)
- `last_dns_ms` (function) [`progs/asm/mtop.s:19`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/mtop.s#L19)
- `last_sock` (function) [`progs/asm/mtop.s:23`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/mtop.s#L23)
- `prev_total` (function) [`progs/asm/mtop.s:27`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/mtop.s#L27)
- `prev_idle` (function) [`progs/asm/mtop.s:31`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/mtop.s#L31)
- `have_prev` (function) [`progs/asm/mtop.s:35`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/mtop.s#L35)
- `disk_f` (function) [`progs/asm/mtop.s:39`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/mtop.s#L39)
- `disk_path` (function) [`progs/asm/mtop.s:43`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/mtop.s#L43)
- `sc3` (function) [`progs/asm/mtop.s:47`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/mtop.s#L47)
- `mtop_time` (function) [`progs/asm/mtop.s:78`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/mtop.s#L78)
- `mtop_rtc` (function) [`progs/asm/mtop.s:106`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/mtop.s#L106)
- `mtop_key` (function) [`progs/asm/mtop.s:137`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/mtop.s#L137)
- `mtop_minfo` (function) [`progs/asm/mtop.s:165`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/mtop.s#L165)
- `emit` (function) [`progs/asm/mtop.s:206`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/mtop.s#L206)
- `mtop_quit_key` (function) [`progs/asm/mtop.s:241`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/mtop.s#L241)
- `mtop_clear_ansi` (function) [`progs/asm/mtop.s:317`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/mtop.s#L317)
- `mtop_clear` (function) [`progs/asm/mtop.s:401`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/mtop.s#L401)
- `mtop_atoi` (function) [`progs/asm/mtop.s:443`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/mtop.s#L443)
- `mtop_putu` (function) [`progs/asm/mtop.s:569`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/mtop.s#L569)
- `mtop_put2` (function) [`progs/asm/mtop.s:725`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/mtop.s#L725)
- `mtop_put_kb` (function) [`progs/asm/mtop.s:765`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/mtop.s#L765)
- `mtop_bar` (function) [`progs/asm/mtop.s:887`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/mtop.s#L887)
- `mtop_hist_max` (function) [`progs/asm/mtop.s:1038`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/mtop.s#L1038)
- `mtop_hist_push` (function) [`progs/asm/mtop.s:1106`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/mtop.s#L1106)
- `mtop_spark` (function) [`progs/asm/mtop.s:1201`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/mtop.s#L1201)
- `mtop_mem` (function) [`progs/asm/mtop.s:1452`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/mtop.s#L1452)
- `mtop_cpu` (function) [`progs/asm/mtop.s:1556`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/mtop.s#L1556)
- `mtop_disk_open` (function) [`progs/asm/mtop.s:1842`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/mtop.s#L1842)
- `mtop_disk_read` (function) [`progs/asm/mtop.s:1966`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/mtop.s#L1966)
- `mtop_net_probe` (function) [`progs/asm/mtop.s:2128`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/mtop.s#L2128)
- `mtop_frame` (function) [`progs/asm/mtop.s:2275`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/mtop.s#L2275)
- `main` (function) [`progs/asm/mtop.s:3831`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/mtop.s#L3831)

## progs/asm/sign.s
- `sign_k0` (function) [`progs/asm/sign.s:3`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L3)
- `sign_k1` (function) [`progs/asm/sign.s:7`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L7)
- `sign_k2` (function) [`progs/asm/sign.s:11`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L11)
- `sign_k3` (function) [`progs/asm/sign.s:15`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L15)
- `sign_k4` (function) [`progs/asm/sign.s:19`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L19)
- `sign_k5` (function) [`progs/asm/sign.s:23`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L23)
- `sign_k6` (function) [`progs/asm/sign.s:27`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L27)
- `sign_k7` (function) [`progs/asm/sign.s:31`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L31)
- `sign_seed_hex` (function) [`progs/asm/sign.s:35`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L35)
- `sign_bx_hex` (function) [`progs/asm/sign.s:39`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L39)
- `sign_by_hex` (function) [`progs/asm/sign.s:43`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L43)
- `sign_ax_hex` (function) [`progs/asm/sign.s:47`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L47)
- `sign_ay_hex` (function) [`progs/asm/sign.s:51`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L51)
- `sign_pub_hex` (function) [`progs/asm/sign.s:55`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L55)
- `sign_note_name` (function) [`progs/asm/sign.s:59`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L59)
- `sign_section_name` (function) [`progs/asm/sign.s:63`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L63)
- `sign_k` (function) [`progs/asm/sign.s:67`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L67)
- `sign_h` (function) [`progs/asm/sign.s:71`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L71)
- `sign_w` (function) [`progs/asm/sign.s:75`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L75)
- `sign_buf` (function) [`progs/asm/sign.s:79`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L79)
- `sign_used` (function) [`progs/asm/sign.s:83`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L83)
- `sign_nlo` (function) [`progs/asm/sign.s:87`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L87)
- `sign_nhi` (function) [`progs/asm/sign.s:91`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L91)
- `sign_q4` (function) [`progs/asm/sign.s:95`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L95)
- `sign_l8` (function) [`progs/asm/sign.s:99`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L99)
- `sign_gb` (function) [`progs/asm/sign.s:103`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L103)
- `sign_ga` (function) [`progs/asm/sign.s:107`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L107)
- `sign_hexval` (function) [`progs/asm/sign.s:111`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L111)
- `sign_unhex` (function) [`progs/asm/sign.s:232`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L232)
- `sign_byte` (function) [`progs/asm/sign.s:325`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L325)
- `sign_copy` (function) [`progs/asm/sign.s:363`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L363)
- `sign_strlen` (function) [`progs/asm/sign.s:405`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L405)
- `sign_le16` (function) [`progs/asm/sign.s:444`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L444)
- `sign_le32` (function) [`progs/asm/sign.s:494`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L494)
- `sign_put32` (function) [`progs/asm/sign.s:596`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L596)
- `sign_hexout` (function) [`progs/asm/sign.s:688`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L688)
- `sign_offok` (function) [`progs/asm/sign.s:866`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L866)
- `sign_rotr` (function) [`progs/asm/sign.s:927`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L927)
- `sign_carry2` (function) [`progs/asm/sign.s:1099`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L1099)
- `sign_borrow2` (function) [`progs/asm/sign.s:1158`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L1158)
- `sign_add3` (function) [`progs/asm/sign.s:1218`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L1218)
- `sign_be32` (function) [`progs/asm/sign.s:1292`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L1292)
- `sign_block` (function) [`progs/asm/sign.s:1394`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L1394)
- `sign_sha_init` (function) [`progs/asm/sign.s:3105`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L3105)
- `sign_sha_update` (function) [`progs/asm/sign.s:3287`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L3287)
- `sign_sha_final` (function) [`progs/asm/sign.s:3477`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L3477)
- `sign_feed32` (function) [`progs/asm/sign.s:3871`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L3871)
- `sign_key_init` (function) [`progs/asm/sign.s:3962`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L3962)
- `fe_copy` (function) [`progs/asm/sign.s:4387`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L4387)
- `fe_zero` (function) [`progs/asm/sign.s:4435`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L4435)
- `fe_one` (function) [`progs/asm/sign.s:4476`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L4476)
- `fe_cmov` (function) [`progs/asm/sign.s:4505`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L4505)
- `fe_ge` (function) [`progs/asm/sign.s:4589`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L4589)
- `fe_rawsub` (function) [`progs/asm/sign.s:4713`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L4713)
- `fe_add` (function) [`progs/asm/sign.s:4837`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L4837)
- `fe_sub` (function) [`progs/asm/sign.s:5031`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L5031)
- `fe_rowadd` (function) [`progs/asm/sign.s:5297`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L5297)
- `fe_foldadd` (function) [`progs/asm/sign.s:5426`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L5426)
- `fe_mul` (function) [`progs/asm/sign.s:5481`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L5481)
- `fe_sq` (function) [`progs/asm/sign.s:6109`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L6109)
- `fe_inv` (function) [`progs/asm/sign.s:6135`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L6135)
- `fe_frombytes` (function) [`progs/asm/sign.s:6284`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L6284)
- `fe_tobytes` (function) [`progs/asm/sign.s:6432`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L6432)
- `fe_curved` (function) [`progs/asm/sign.s:6586`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L6586)
- `ge_copy` (function) [`progs/asm/sign.s:6712`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L6712)
- `fe_off` (function) [`progs/asm/sign.s:6760`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L6760)
- `ge_cmov` (function) [`progs/asm/sign.s:6780`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L6780)
- `ge_add` (function) [`progs/asm/sign.s:6864`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L6864)
- `ge_double` (function) [`progs/asm/sign.s:7325`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L7325)
- `ge_scalarmult` (function) [`progs/asm/sign.s:7701`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L7701)
- `sc_mod_l` (function) [`progs/asm/sign.s:7916`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L7916)
- `sc_mul_add` (function) [`progs/asm/sign.s:8461`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L8461)
- `sign_rev32` (function) [`progs/asm/sign.s:9013`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L9013)
- `sign_points_init` (function) [`progs/asm/sign.s:9084`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L9084)
- `sign_digest` (function) [`progs/asm/sign.s:9485`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L9485)
- `sign_read` (function) [`progs/asm/sign.s:10733`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L10733)
- `sign_write` (function) [`progs/asm/sign.s:10972`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L10972)
- `sign_note_span` (function) [`progs/asm/sign.s:11061`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L11061)
- `sign_digest_of` (function) [`progs/asm/sign.s:11374`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L11374)
- `sign_patch_notes` (function) [`progs/asm/sign.s:11834`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L11834)
- `sign_append` (function) [`progs/asm/sign.s:12154`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L12154)
- `sign_file` (function) [`progs/asm/sign.s:13433`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L13433)
- `sign_selftest` (function) [`progs/asm/sign.s:14501`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L14501)
- `main` (function) [`progs/asm/sign.s:14647`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/sign.s#L14647)

## progs/asm/w1.s
- `main` (function) [`progs/asm/w1.s:3`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/progs/asm/w1.s#L3)


Next: [API_p11.md](Agent-API_p11)
