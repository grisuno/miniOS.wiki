# API (page 21 of 22)
Previous: [API_p20.md](Agent-API_p20)

## progs/wl/wl_mini.h
Imported by: [`progs/src/freedom_wl.c`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/freedom_wl.c), [`progs/wl/wl_mbox.h`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wl_mbox.h), [`progs/wl/wlcomp.c`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wlcomp.c), [`tests/test_wl.c`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tests/test_wl.c)
- `wl_hdr_encode` (function) [`progs/wl/wl_mini.h:71`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wl_mini.h#L71) `static inline int wl_hdr_encode(unsigned char *dst, int cap,
        unsigned int id, unsigned in...`
- `wl_hdr_decode` (function) [`progs/wl/wl_mini.h:99`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wl_mini.h#L99) `static inline int wl_hdr_decode(const unsigned char *src, int len,
        wl_hdr_t *out)`
- `wl_u32_encode` (function) [`progs/wl/wl_mini.h:128`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wl_mini.h#L128) `static inline int wl_u32_encode(unsigned char *dst, int cap, int off,
        unsigned int v)`
- `wl_u32_decode` (function) [`progs/wl/wl_mini.h:139`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wl_mini.h#L139) `static inline int wl_u32_decode(const unsigned char *src, int len, int off,
        unsigned int *v)`
- `wl_strlen_bounded` (function) [`progs/wl/wl_mini.h:150`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wl_mini.h#L150) `static inline int wl_strlen_bounded(const char *s)`
- `wl_str_encode` (function) [`progs/wl/wl_mini.h:163`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wl_mini.h#L163) `static inline int wl_str_encode(unsigned char *dst, int cap, int off,
        const char *s)` -- static inline int wl_strlen_bounded(const char *s) { int n = 0; if (!s) return WL_ERR_STR; while (s[n] != '\0') {...
- `wl_str_decode` (function) [`progs/wl/wl_mini.h:188`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wl_mini.h#L188) `static inline int wl_str_decode(const unsigned char *src, int len, int off,
        char *dst, in...`
- `wl_surface_id_valid` (function) [`progs/wl/wl_mini.h:214`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wl_mini.h#L214) `static inline int wl_surface_id_valid(unsigned int id)`
- `wl_pool_id_valid` (function) [`progs/wl/wl_mini.h:219`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wl_mini.h#L219) `static inline int wl_pool_id_valid(unsigned int id)`
- `wl_pool_fit` (function) [`progs/wl/wl_mini.h:223`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wl_mini.h#L223) `static inline int wl_pool_fit(int w, int h)`
- `wl_comp_init` (function) [`progs/wl/wl_mini.h:271`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wl_mini.h#L271) `static inline void wl_comp_init(wl_comp_t *c)`
- `wl_comp_refresh_active` (function) [`progs/wl/wl_mini.h:289`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wl_mini.h#L289) `static inline void wl_comp_refresh_active(wl_comp_t *c)` -- Refresh the active flag from z-order: only the top-most mapped, non-minimized surface reads active.
- `wl_comp_add` (function) [`progs/wl/wl_mini.h:309`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wl_mini.h#L309) `static inline int wl_comp_add(wl_comp_t *c, unsigned int id, int w, int h)`
- `wl_comp_remove` (function) [`progs/wl/wl_mini.h:345`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wl_mini.h#L345) `static inline int wl_comp_remove(wl_comp_t *c, unsigned int id)`
- `wl_comp_focus` (function) [`progs/wl/wl_mini.h:372`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wl_mini.h#L372) `static inline int wl_comp_focus(wl_comp_t *c, unsigned int id)`
- `wl_comp_hit` (function) [`progs/wl/wl_mini.h:397`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wl_mini.h#L397) `static inline int wl_comp_hit(const wl_comp_t *c, int x, int y)`
- `wl_surface_hit_zone` (function) [`progs/wl/wl_mini.h:415`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wl_mini.h#L415) `static inline int wl_surface_hit_zone(const wl_surface_t *s, int x, int y)` -- Classify a point inside one surface: close button first, then title drag strip, then the resize rim, else body.
- `wl_comp_top_visible` (function) [`progs/wl/wl_mini.h:441`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wl_mini.h#L441) `static inline int wl_comp_top_visible(const wl_comp_t *c)` -- Slot of the top-most mapped, non-minimized surface, or -1.
- `wl_comp_set_minimized` (function) [`progs/wl/wl_mini.h:460`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wl_mini.h#L460) `static inline int wl_comp_set_minimized(wl_comp_t *c, unsigned int id,
        int minimized)` -- Minimize/restore one surface.
- `wl_comp_set_color` (function) [`progs/wl/wl_mini.h:487`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wl_mini.h#L487) `static inline int wl_comp_set_color(wl_comp_t *c, unsigned int id, int color)`
- `wlcomp_render` (function) [`progs/wl/wl_mini.h:512`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wl_mini.h#L512) `static inline int wlcomp_render(const wl_comp_t *c, unsigned char *fb,
        int fb_w, int fb_h)`
- `wl_comp_set_rect` (function) [`progs/wl/wl_mini.h:550`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wl_mini.h#L550) `static inline int wl_comp_set_rect(wl_comp_t *c, unsigned int id,
        int x, int y, int w, in...` -- Move and resize a mapped surface.
- `wl_comp_layout_tile` (function) [`progs/wl/wl_mini.h:577`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wl_mini.h#L577) `static inline int wl_comp_layout_tile(wl_comp_t *c, int fb_w, int fb_h)` -- Tile every mapped surface over the frame in z-order.
- `wlcomp_blit` (function) [`progs/wl/wl_mini.h:637`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wl_mini.h#L637) `static inline int wlcomp_blit(const wl_comp_t *c, unsigned char *fb,
        int fb_w, int fb_h, ...` -- Composite the surface stack with real client pixels. px, pw and ph are slot-indexed tables over items[]; a null slot...
- `body` (function) [`progs/wl/wl_mini.h:698`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wl_mini.h#L698) `* resampled into the body (inside the 1 px border, below the title),
 * the exact rect wl_ev_map ...`
- `wl_scale_nearest` (function) [`progs/wl/wl_mini.h:793`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wl_mini.h#L793) `static inline int wl_scale_nearest(unsigned char *dst, int dw, int dh,
        const unsigned cha...` -- Nearest-neighbour scale of an indexed frame, the compositor side of a client buffer meeting a layout cell of another...
- `wl_attach_encode` (function) [`progs/wl/wl_mini.h:823`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wl_mini.h#L823) `static inline int wl_attach_encode(unsigned char *dst, int cap,
        unsigned int pool, int w,...` -- Attach payload: u32 pool id, u32 width, u32 height.
- `wl_attach_decode` (function) [`progs/wl/wl_mini.h:842`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wl_mini.h#L842) `static inline int wl_attach_decode(const unsigned char *src, int len,
        unsigned int *pool,...`
- `wl_commit_encode` (function) [`progs/wl/wl_mini.h:870`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wl_mini.h#L870) `static inline int wl_commit_encode(unsigned char *dst, int cap,
        unsigned int id)` -- Commit payload: u32 surface id naming the surface whose attached * buffer becomes visible.
- `wl_commit_decode` (function) [`progs/wl/wl_mini.h:883`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wl_mini.h#L883) `static inline int wl_commit_decode(const unsigned char *src, int len,
        unsigned int *id)`
- `wl_clip_encode` (function) [`progs/wl/wl_mini.h:907`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wl_mini.h#L907) `static inline int wl_clip_encode(unsigned char *dst, int cap,
        const unsigned char *text, ...`
- `wl_clip_decode` (function) [`progs/wl/wl_mini.h:930`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wl_mini.h#L930) `static inline int wl_clip_decode(const unsigned char *src, int len,
        unsigned char *dst, i...`
- `coords` (function) [`progs/wl/wl_mini.h:959`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wl_mini.h#L959) `* coords (mapped by wl_ev_map, -1 when outside), wheel is a * monotonic total the client diffs, scancodes are raw...`
- `wl_ev_encode` (function) [`progs/wl/wl_mini.h:978`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wl_mini.h#L978) `static inline int wl_ev_encode(unsigned char *dst, int cap,
        const wl_ev_t *ev)`
- `wl_ev_decode` (function) [`progs/wl/wl_mini.h:1008`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wl_mini.h#L1008) `static inline int wl_ev_decode(const unsigned char *src, int len,
        wl_ev_t *ev)`
- `wl_ev_map` (function) [`progs/wl/wl_mini.h:1051`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wl_mini.h#L1051) `static inline int wl_ev_map(int fx, int fy, int sx, int sy, int sw,
        int sh, int rw, int r...` -- Map a frame point into a client's raw buffer coords.
- `wl_client_init` (function) [`progs/wl/wl_mini.h:1092`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wl_mini.h#L1092) `static inline void wl_client_init(wl_client_t *cl)`
- `wl_client_surface` (function) [`progs/wl/wl_mini.h:1100`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wl_mini.h#L1100) `static inline int wl_client_surface(wl_client_t *cl, unsigned int *id)`
- `wl_client_pool` (function) [`progs/wl/wl_mini.h:1109`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wl_mini.h#L1109) `static inline int wl_client_pool(wl_client_t *cl, unsigned int *id)`
- `wl_stream_init` (function) [`progs/wl/wl_mini.h:1129`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wl_mini.h#L1129) `static inline void wl_stream_init(wl_stream_t *s)`
- `wl_stream_feed` (function) [`progs/wl/wl_mini.h:1135`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wl_mini.h#L1135) `static inline int wl_stream_feed(wl_stream_t *s, const unsigned char *src,
        int n)`
- `wl_stream_next` (function) [`progs/wl/wl_mini.h:1150`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wl_mini.h#L1150) `static inline int wl_stream_next(wl_stream_t *s, int *size)`
- `wl_stream_consume` (function) [`progs/wl/wl_mini.h:1166`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wl_mini.h#L1166) `static inline int wl_stream_consume(wl_stream_t *s, int n)`
- `wl_iface_find` (function) [`progs/wl/wl_mini.h:1187`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wl_mini.h#L1187) `static inline int wl_iface_find(const char *name)`
- `wl_comp_attach_buf` (function) [`progs/wl/wl_mini.h:1218`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wl_mini.h#L1218) `static inline int wl_comp_attach_buf(wl_comp_t *c, unsigned int id,
        unsigned int pool, in...` -- Bind an attached buffer to a surface, keeping its position.
- `wl_dispatch` (function) [`progs/wl/wl_mini.h:1245`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wl_mini.h#L1245) `static inline int wl_dispatch(wl_comp_t *c, wl_client_t *cl,
        unsigned int id, unsigned in...` -- Route one framed request to the compositor state, the protocol.c plus server.c shape collapsed into one pure function.

## progs/wl/wl_pixbuf.h
Depends on: [`kernel/string.c`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/string.c)
Imported by: [`progs/wl/wlcomp.c`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wlcomp.c), [`tests/test_wl.c`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tests/test_wl.c)
- `wpix_init` (function) [`progs/wl/wl_pixbuf.h:63`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wl_pixbuf.h#L63) `static int wpix_init(struct wpix_store *s)` -- unsigned char *p; int w; int h; }; /** Docstring: slot caches plus one reusable raw/decode scratch pair. struct...
- `wpix_free` (function) [`progs/wl/wl_pixbuf.h:78`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wl_pixbuf.h#L78) `static void wpix_free(struct wpix_store *s)` -- size_t k = 0; if (s == NULL) return -1; for (k = 0; k < (size_t)WPIX_MAX_SLOTS; k++) { s->slots[k].p = NULL...
- `wpix_used` (function) [`progs/wl/wl_pixbuf.h:95`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wl_pixbuf.h#L95) `static size_t wpix_used(const struct wpix_store *s)` -- for (k = 0; k < (size_t)WPIX_MAX_SLOTS; k++) { free(s->slots[k].p); s->slots[k].p = NULL; s->slots[k].w = 0...
- `wpix_ptr` (function) [`progs/wl/wl_pixbuf.h:107`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wl_pixbuf.h#L107) `static unsigned char *wpix_ptr(struct wpix_store *s, int idx)` -- /** Docstring: live pixel bytes held across all slots. static size_t wpix_used(const struct wpix_store *s) { size_t...
- `wpix_raw` (function) [`progs/wl/wl_pixbuf.h:115`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wl_pixbuf.h#L115) `static unsigned char *wpix_raw(struct wpix_store *s)` -- n += (size_t)s->slots[k].w * (size_t)s->slots[k].h; } return n; } /** Docstring: readable pixels for slot idx, null...
- `wpix_dst` (function) [`progs/wl/wl_pixbuf.h:121`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wl_pixbuf.h#L121) `static unsigned char *wpix_dst(struct wpix_store *s)` -- static unsigned char *wpix_ptr(struct wpix_store *s, int idx) { if (s == NULL || idx < 0 || idx >= WPIX_MAX_SLOTS)...
- `wpix_drop` (function) [`progs/wl/wl_pixbuf.h:127`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wl_pixbuf.h#L127) `static void wpix_drop(struct wpix_store *s, int idx)` -- /** Docstring: raw scratch for mailbox file reads, null below capacity. static unsigned char *wpix_raw(struct...
- `wpix_tmp` (function) [`progs/wl/wl_pixbuf.h:136`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wl_pixbuf.h#L136) `static int wpix_tmp(struct wpix_store *s, size_t need)` -- if (s == NULL) return NULL; return s->tmp_dst; } /** Docstring: drop slot pixels and release its memory to the...
- `wpix_ensure` (function) [`progs/wl/wl_pixbuf.h:153`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wl_pixbuf.h#L153) `static int wpix_ensure(struct wpix_store *s, int idx, int w, int h)` -- if (s == NULL) return -1; if (need == 0 || need > (size_t)WPIX_SLOT_MAX) return -1; if (s->tmp_cap >= need) return...
- `wpix_commit` (function) [`progs/wl/wl_pixbuf.h:175`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wl_pixbuf.h#L175) `static int wpix_commit(struct wpix_store *s, int idx, const unsigned char *src, int w, int h)` -- if (s->slots[idx].p != NULL && s->slots[idx].w == w && s->slots[idx].h == h) return 0; if (s->slots[idx].p != NULL...

## progs/wl/wlcomp.c
Depends on: [`kernel/string.c`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/string.c), [`progs/minios_abi.h`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/minios_abi.h), [`progs/nk_palette.h`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/nk_palette.h), [`progs/wl/wl_client.h`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wl_client.h), [`progs/wl/wl_mbox.h`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wl_mbox.h), [`progs/wl/wl_mini.h`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wl_mini.h), [`progs/wl/wl_pixbuf.h`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wl_pixbuf.h)
- `wlcomp_sys_title` (function) [`progs/wl/wlcomp.c:57`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wlcomp.c#L57) `static long wlcomp_sys_title(const char *t)`
- `wlcomp_sys_present` (function) [`progs/wl/wlcomp.c:65`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wlcomp.c#L65) `static long wlcomp_sys_present(long buf)`
- `wlcomp_sys_present_origin` (function) [`progs/wl/wlcomp.c:73`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wlcomp.c#L73) `static long wlcomp_sys_present_origin(long buf, int *origin)`
- `wlcomp_sys_palette` (function) [`progs/wl/wlcomp.c:81`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wlcomp.c#L81) `static long wlcomp_sys_palette(unsigned char *pal)`
- `wlcomp_sys_mouse` (function) [`progs/wl/wlcomp.c:89`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wlcomp.c#L89) `static long wlcomp_sys_mouse(int *m)`
- `wlcomp_sys_kbd` (function) [`progs/wl/wlcomp.c:97`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wlcomp.c#L97) `static long wlcomp_sys_kbd(void)`
- `wlcomp_sys_kbd_raw` (function) [`progs/wl/wlcomp.c:105`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wlcomp.c#L105) `static long wlcomp_sys_kbd_raw(long on)`
- `wlcomp_sys_vga_mode` (function) [`progs/wl/wlcomp.c:113`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wlcomp.c#L113) `static long wlcomp_sys_vga_mode(long on)`
- `wlcomp_sys_yield` (function) [`progs/wl/wlcomp.c:121`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wlcomp.c#L121) `static long wlcomp_sys_yield(void)`
- `wlcomp_sys_dir_list` (function) [`progs/wl/wlcomp.c:129`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wlcomp.c#L129) `static long wlcomp_sys_dir_list(const char *path, char *buf, long cap)`
- `wlcomp_palette` (function) [`progs/wl/wlcomp.c:139`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wlcomp.c#L139) `static int wlcomp_palette(void)` -- Upload the shared hybrid palette so indexed pixels expand through * desktop-exact colors on every VBE mode instead...
- `wlcomp_pattern` (function) [`progs/wl/wlcomp.c:150`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wlcomp.c#L150) `static void wlcomp_pattern(unsigned char *dst, int w, int h,
        unsigned char a, unsigned ch...` -- Paint a deterministic test pattern so the demo proves real pixels * travelled the blit path instead of solid fills.
- `wlcomp_demo` (function) [`progs/wl/wlcomp.c:189`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wlcomp.c#L189) `static int wlcomp_demo(wl_comp_t *c)`
- `wlcomp_demo_blit` (function) [`progs/wl/wlcomp.c:214`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wlcomp.c#L214) `static int wlcomp_demo_blit(wl_comp_t *c, unsigned char *fb)` -- if (wl_comp_add(c, s1, 320, 200) != WL_ERR_OK) return 1; if (wl_comp_set_color(c, s0, 4) != WL_ERR_OK) return 1; if...
- `wlcomp_emit` (function) [`progs/wl/wlcomp.c:260`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wlcomp.c#L260) `static int wlcomp_emit(unsigned char *s, int cap, int o, unsigned int id,
        unsigned int op...` -- wlcomp_pattern(p1, w1, h1, cfg.check_a, cfg.check_b, 1); px[c->order[0]] = p0; pw[c->order[0]] = w0; ph[c->order[0]]...
- `wlcomp_session` (function) [`progs/wl/wlcomp.c:272`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wlcomp.c#L272) `static int wlcomp_session(wl_comp_t *c, wl_client_t *cl)` -- Drive a full client session through stream plus dispatch.
- `wlcomp_selftest` (function) [`progs/wl/wlcomp.c:345`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wlcomp.c#L345) `static int wlcomp_selftest(void)`
- `wlserv_init` (function) [`progs/wl/wlcomp.c:418`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wlcomp.c#L418) `static void wlserv_init(wlserv_t *s)`
- `wlserv_slot` (function) [`progs/wl/wlcomp.c:437`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wlcomp.c#L437) `static int wlserv_slot(const wl_comp_t *c, unsigned int id)` -- wpix_init(&wlserv_raw); for (i = 0; i < WL_MAX_SURFACES; i++) { s->pw[i] = 0; s->ph[i] = 0; s->rw[i] = 0; s->rh[i] =...
- `wlserv_recolor` (function) [`progs/wl/wlcomp.c:450`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wlcomp.c#L450) `static void wlserv_recolor(wl_comp_t *c)` -- Paint every mapped slot a distinct desktop-exact ink so clients * without pixels still read as separate windows.
- `wlserv_present` (function) [`progs/wl/wlcomp.c:467`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wlcomp.c#L467) `static int wlserv_present(wlserv_t *s)` -- Composite the cached pixels and present with palette uploaded, capturing the content origin for pointer translation.
- `wlserv_load_raw` (function) [`progs/wl/wlcomp.c:502`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wlcomp.c#L502) `static int wlserv_load_raw(wlserv_t *s, int b, int idx)` -- Reload the raw copy of one slot from its box .raw file.
- `wlserv_fit` (function) [`progs/wl/wlcomp.c:547`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wlcomp.c#L547) `static void wlserv_fit(wlserv_t *s)` -- Fit every mapped surface to its laid-out size: reload the box raw copy only when the client published since the last...
- `wlserv_gc_strays` (function) [`progs/wl/wlcomp.c:609`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wlcomp.c#L609) `static void wlserv_gc_strays(void)` -- Unlink stray .msg files no client owns: names that fail the exact mailbox parse can never dispatch, so they are dead...
- `wlserv_focus_box` (function) [`progs/wl/wlcomp.c:664`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wlcomp.c#L664) `static int wlserv_focus_box(const wlserv_t *s)` -- Server-to-client input delivery (ADR-0026 live step).
- `wlserv_key` (function) [`progs/wl/wlcomp.c:686`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wlcomp.c#L686) `static void wlserv_key(wlserv_t *s, unsigned char byte)` -- Queue one raw byte for the focused client.
- `wlserv_ev_clear` (function) [`progs/wl/wlcomp.c:706`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wlcomp.c#L706) `static void wlserv_ev_clear(wlserv_t *s, int b)` -- b = wlserv_focus_box(s); if (b < 0) return; n = wlserv_ev_npend[b]; if (n >= WL_EV_SC_MAX) { for (i = 0; i + 1 <...
- `wlserv_push_ev` (function) [`progs/wl/wlcomp.c:717`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wlcomp.c#L717) `static void wlserv_push_ev(wlserv_t *s, int fx, int fy, int buttons)` -- Push the current input state to the focused box.
- `wlserv_clean_ev` (function) [`progs/wl/wlcomp.c:765`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wlcomp.c#L765) `static void wlserv_clean_ev(void)` -- Unlink every stale .ev file so no dead input replays after a restart.
- `wlserv_close` (function) [`progs/wl/wlcomp.c:798`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wlcomp.c#L798) `static int wlserv_close(wlserv_t *s, unsigned int id)` -- Close one surface by id: remove it, free its box slot for the next client, drop its cache and unlink its raw pixels.
- `wlserv_box_known` (function) [`progs/wl/wlcomp.c:830`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wlcomp.c#L830) `static int wlserv_box_known(const wlserv_t *s, const char *box)` -- if (s->boxes[b].used) { if (wl_mbox_raw_name(path, sizeof path, s->boxes[b].box) > 0) unlink(path); if...
- `forever` (function) [`progs/wl/wlcomp.c:844`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wlcomp.c#L844) `* one of the WL_MAX_SURFACES slots forever (eight bad names used to lock
 * every real client out...`
- `wlserv_drain` (function) [`progs/wl/wlcomp.c:933`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wlcomp.c#L933) `static int wlserv_drain(wlserv_t *s)` -- Drain at most WL_MBOX_POLL_MAX mailbox files: validate every frame before dispatch, unlink what was consumed, and...
- `wlclient_find` (function) [`progs/wl/wlcomp.c:1005`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wlcomp.c#L1005) `static const wlclient_pat_t *wlclient_find(const char *name)`
- `wlcomp_client` (function) [`progs/wl/wlcomp.c:1034`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wlcomp.c#L1034) `static int wlcomp_client(const char *box, const char *pat)` -- Attach one client surface from a second process through the shared wl_client.h transport: pixels first so the server...
- `wlcomp_path` (function) [`progs/wl/wlcomp.c:1103`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wlcomp.c#L1103) `static int wlcomp_path(char *dst, int cap, const char *name)` -- Join WL_MBOX_DIR + '/' + name into dst.
- `wlserv_relayout_present` (function) [`progs/wl/wlcomp.c:1123`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wlcomp.c#L1123) `static int wlserv_relayout_present(wlserv_t *s)` -- Tile, refit pixels and present.
- `wlcomp_clean` (function) [`progs/wl/wlcomp.c:1137`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wlcomp.c#L1137) `static int wlcomp_clean(void)` -- static int wlserv_relayout_present(wlserv_t *s) { if (!s) return 1; if (wl_comp_layout_tile(&s->comp, WLCOMP_W...
- `wlcomp_once` (function) [`progs/wl/wlcomp.c:1165`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wlcomp.c#L1165) `static int wlcomp_once(void)` -- Drain once and exit so scripts prove multiprocess composition * through the gfx frames counter without an...
- `wlcomp_server` (function) [`progs/wl/wlcomp.c:1197`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wlcomp.c#L1197) `static int wlcomp_server(void)` -- Interactive desktop: click focuses, title drag moves, rim drag resizes, close box closes, pure pointer motion...
- `main` (function) [`progs/wl/wlcomp.c:1467`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/wl/wlcomp.c#L1467) `int main(int argc, char **argv)`

## qga.c
Depends on: [`headers/qga.h`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/headers/qga.h), [`headers/rtc.h`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/headers/rtc.h)
- `channel` (function) [`qga.c:10`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/qga.c#L10) `* * Polled channel (no interrupt controller): qga_init sets up COM2 and * qga_poll, called from raw_blocking_getc...`
- `qga_tx_ready` (function) [`qga.c:27`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/qga.c#L27) `static int qga_tx_ready(void)`
- `qga_rx_ready` (function) [`qga.c:28`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/qga.c#L28) `static int qga_rx_ready(void)`
- `qga_putc` (function) [`qga.c:30`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/qga.c#L30) `static void qga_putc(char c)`
- `qga_init` (function) [`qga.c:35`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/qga.c#L35) `void qga_init(void)`
- `qga_ws` (function) [`qga.c:56`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/qga.c#L56) `static int qga_ws(char c)`
- `qga_parse_object` (function) [`qga.c:65`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/qga.c#L65) `static int qga_parse_object(const char **pp, struct qga_pair *out, int max,
                     ...` -- Parse a JSON object whose members are stored flat into out[*count..]: a nested object's members keep the parent key...
- `qga_parse_flat` (function) [`qga.c:147`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/qga.c#L147) `static int qga_parse_flat(const char *s, struct qga_pair *out, int max)` -- Parse a request line into the flat pair table.
- `qga_get_str` (function) [`qga.c:158`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/qga.c#L158) `static const char *qga_get_str(const struct qga_pair *pairs, int n, const char *key)`
- `qga_get_int` (function) [`qga.c:166`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/qga.c#L166) `static int qga_get_int(const struct qga_pair *pairs, int n, const char *key, long *out)`
- `qga_resp_reset` (function) [`qga.c:184`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/qga.c#L184) `static void qga_resp_reset(void)`
- `qga_resp_puts` (function) [`qga.c:186`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/qga.c#L186) `static void qga_resp_puts(const char *s)`
- `qga_resp_putc_enc` (function) [`qga.c:194`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/qga.c#L194) `static void qga_resp_putc_enc(char c)`
- `qga_resp_put_long` (function) [`qga.c:201`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/qga.c#L201) `static void qga_resp_put_long(long v)` -- Append the decimal form of v (a separate helper so no varargs forwarding is * needed; the kernel formatter is not...
- `qga_err` (function) [`qga.c:210`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/qga.c#L210) `static void qga_err(const char *klass, const char *desc)`
- `qga_puts_resp` (function) [`qga.c:218`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/qga.c#L218) `static void qga_puts_resp(void)`
- `qga_b64_encode` (function) [`qga.c:231`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/qga.c#L231) `static void qga_b64_encode(const unsigned char *in, int n)`
- `qga_cmd_get_time` (function) [`qga.c:281`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/qga.c#L281) `static void qga_cmd_get_time(void)`
- `qga_cmd_exec` (function) [`qga.c:306`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/qga.c#L306) `static void qga_cmd_exec(const struct qga_pair *pairs, int n)` -- guest-exec runs a shell command line; output goes to the console (the `>` redirect still captures it).
- `qga_cmd_shutdown` (function) [`qga.c:316`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/qga.c#L316) `static void qga_cmd_shutdown(const struct qga_pair *pairs, int n)`
- `qga_file_size` (function) [`qga.c:329`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/qga.c#L329) `static int qga_file_size(const KFILE *f)`
- `qga_cmd_file_open` (function) [`qga.c:334`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/qga.c#L334) `static void qga_cmd_file_open(const struct qga_pair *pairs, int n)`
- `qga_cmd_file_read` (function) [`qga.c:360`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/qga.c#L360) `static void qga_cmd_file_read(const struct qga_pair *pairs, int n)`
- `qga_cmd_file_close` (function) [`qga.c:384`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/qga.c#L384) `static void qga_cmd_file_close(const struct qga_pair *pairs, int n)`
- `qga_dispatch` (function) [`qga.c:401`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/qga.c#L401) `static void qga_dispatch(struct qga_pair *pairs, int n)`
- `qga_poll` (function) [`qga.c:446`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/qga.c#L446) `void qga_poll(void)` -- Accumulate bytes until a complete line, then parse and answer it.

## smp.c
Depends on: [`headers/acpi_hw.h`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/headers/acpi_hw.h), [`headers/ap_stub.h`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/headers/ap_stub.h), [`headers/arch/x86/boot/bootdefs.h`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/headers/arch/x86/boot/bootdefs.h), [`headers/arch/x86/cpu_setup.h`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/headers/arch/x86/cpu_setup.h), [`headers/arch/x86/msr.h`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/headers/arch/x86/msr.h), [`headers/sched.h`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/headers/sched.h), [`headers/smp.h`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/headers/smp.h)
- `syscall_entry` (function) [`smp.c:105`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/smp.c#L105) `extern void syscall_entry(void);` -- Per-AP kernel stack for the idle loop entry (the 2 KB stub stack is * too shallow for the loop's C frames plus...
- `lapic_read` (function) [`smp.c:107`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/smp.c#L107) `static unsigned lapic_read(unsigned off)`
- `lapic_write` (function) [`smp.c:110`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/smp.c#L110) `static void lapic_write(unsigned off, unsigned val)`
- `smp_nmi_broadcast` (function) [`smp.c:132`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/smp.c#L132) `void smp_nmi_broadcast(void)` -- Broadcast an NMI to every other CPU (TLB shootdown, kernel/mm/tlb.c).
- `map_lapic` (function) [`smp.c:147`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/smp.c#L147) `static int map_lapic(void)` -- Map the LAPIC so the BSP can program the ICR, and the APs can read their id registers.
- `ap_delay` (function) [`smp.c:160`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/smp.c#L160) `static void ap_delay(void)`
- `lapic_calibrate` (function) [`smp.c:189`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/smp.c#L189) `static void lapic_calibrate(void)`
- `ap_lapic_timer_start` (function) [`smp.c:223`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/smp.c#L223) `static void ap_lapic_timer_start(void)` -- ifdef MINIOS_AP_TIMER
- `ap_lapic_timer_init` (function) [`smp.c:229`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/smp.c#L229) `static void ap_lapic_timer_init(void)` -- endif
- `BSP` (function) [`smp.c:286`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/smp.c#L286) `* were programmed only on the BSP (syscall_init runs in kmain), so * an AP's first sysretq loaded SS from a zeroed...`
- `routine` (function) [`smp.c:314`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/smp.c#L314) `* routine (FreeDom's fetch threads, under -smp 2). */ cpu_enable_caches();`
- `lapic_icr_wait` (function) [`smp.c:372`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/smp.c#L372) `static void lapic_icr_wait(void)` -- it.
- `lapic_send_to` (function) [`smp.c:381`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/smp.c#L381) `static void lapic_send_to(unsigned apic_id, unsigned icr_lo)` -- __asm__ volatile("sti; hlt; cli"); } } /** Docstring: Wait for the ICR delivery-status bit to clear, bounded. static...
- `smp_wait_ms` (function) [`smp.c:389`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/smp.c#L389) `static void smp_wait_ms(unsigned long ms)` -- __asm__ volatile("pause"); spins++; } } /** Docstring: Send one IPI to a single xAPIC destination. static void...
- `smp_start_ap` (function) [`smp.c:396`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/smp.c#L396) `static int smp_start_ap(unsigned apic_id)` -- Docstring: Start one AP by APIC id with INIT-SIPI-SIPI and wait until it * has left the shared stub stack.
- `smp_start_from_madt` (function) [`smp.c:419`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/smp.c#L419) `static void smp_start_from_madt(const acpi_info_t *a)` -- Docstring: MADT-driven bring-up: one targeted INIT-SIPI-SIPI per enabled processor, strictly one at a time (the stub...
- `smp_init` (function) [`smp.c:441`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/smp.c#L441) `void smp_init(void)`
- `INIT` (function) [`smp.c:474`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/smp.c#L474) `* INIT (edge-triggered): resets APs to wait-for-SIPI state. * QEMU 11 drops level-triggered INIT (delivery status...`

## tools/abi_stamp.c
Depends on: [`progs/minios_abi.h`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/minios_abi.h)
- `main` (function) [`tools/abi_stamp.c:14`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/abi_stamp.c#L14) `int main(void)`

## tools/boot_run.sh
- `wait_for` (function) [`tools/boot_run.sh:31`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/boot_run.sh#L31) -- wait_for <fixed string> <seconds>: block until the guest output shows it.

## tools/boot_wl.py
Depends on: [`kernel/time.c`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/time.c)
- `WlBoot.__init__` (method) [`tools/boot_wl.py:68`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/boot_wl.py#L68) `def __init__(self, cfg)`
- `WlBoot.fail` (method) [`tools/boot_wl.py:75`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/boot_wl.py#L75) `def fail(self, msg)`
- `WlBoot.close` (method) [`tools/boot_wl.py:80`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/boot_wl.py#L80) `def close(self)`
- `WlBoot.boot` (method) [`tools/boot_wl.py:91`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/boot_wl.py#L91) `def boot(self)`
- `WlBoot.snapshot` (method) [`tools/boot_wl.py:107`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/boot_wl.py#L107) `def snapshot(self, timeout)`
- `WlBoot.wait_prompt` (method) [`tools/boot_wl.py:124`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/boot_wl.py#L124) `def wait_prompt(self)`
- `WlBoot.send` (method) [`tools/boot_wl.py:135`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/boot_wl.py#L135) `def send(self, line)`
- `WlBoot.send_wait` (method) [`tools/boot_wl.py:142`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/boot_wl.py#L142) `def send_wait(self, line, timeout)`
- `WlBoot.setup` (method) [`tools/boot_wl.py:154`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/boot_wl.py#L154) `def setup(self)`
- `WlBoot.qmp` (method) [`tools/boot_wl.py:165`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/boot_wl.py#L165) `def qmp(self, obj)`
- `WlBoot.headless` (method) [`tools/boot_wl.py:182`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/boot_wl.py#L182) `def headless(self)`
- `WlBoot.proxy` (method) [`tools/boot_wl.py:195`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/boot_wl.py#L195) `def proxy(self)`
- `main` (function) [`tools/boot_wl.py:226`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/boot_wl.py#L226) `def main()`

## tools/check_abi_numbers.py
- `normalize` (function) [`tools/check_abi_numbers.py:142`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/check_abi_numbers.py#L142) `def normalize(minios_name)`
- `parse_abi` (function) [`tools/check_abi_numbers.py:146`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/check_abi_numbers.py#L146) `def parse_abi(path)`
- `parse_ld_stubs` (function) [`tools/check_abi_numbers.py:157`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/check_abi_numbers.py#L157) `def parse_ld_stubs(path)` -- Read the sibling ld's built-in libc stubs: symbol -> syscall number.
- `parse_dispatch` (function) [`tools/check_abi_numbers.py:164`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/check_abi_numbers.py#L164) `def parse_dispatch(path)`
- `main` (function) [`tools/check_abi_numbers.py:177`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/check_abi_numbers.py#L177) `def main()`

## tools/check_addons.py
- `load_parser` (function) [`tools/check_addons.py:22`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/check_addons.py#L22) `def load_parser()`
- `main` (function) [`tools/check_addons.py:31`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/check_addons.py#L31) `def main()`

## tools/check_cohesion.py
- `load_cpg` (function) [`tools/check_cohesion.py:23`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/check_cohesion.py#L23) `def load_cpg(path)` -- Load and parse the CPG JSON-LD file.
- `compute_cohesion` (function) [`tools/check_cohesion.py:31`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/check_cohesion.py#L31) `def compute_cohesion(community_nodes, community_edges)` -- Compute cohesion as internal_edges / max_possible_edges.
- `extract_communities` (function) [`tools/check_cohesion.py:42`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/check_cohesion.py#L42) `def extract_communities(cpg)` -- Extract communities and their internal edges from CPG.
- `main` (function) [`tools/check_cohesion.py:58`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/check_cohesion.py#L58) `def main()`

## tools/check_complexity.py
- `count_symbols` (function) [`tools/check_complexity.py:24`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/check_complexity.py#L24) `def count_symbols(filepath)` -- Count top-level function and global variable definitions.
- `load_approval` (function) [`tools/check_complexity.py:46`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/check_complexity.py#L46) `def load_approval(policy_path)` -- Load explicit complexity approval from ARCH_POLICY.yaml.
- `main` (function) [`tools/check_complexity.py:61`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/check_complexity.py#L61) `def main()`

## tools/check_kb_sync.py
- `regenerate_kb` (function) [`tools/check_kb_sync.py:24`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/check_kb_sync.py#L24) `def regenerate_kb()` -- Attempt to regenerate KNOWLEDGE_BASE.md using readmenator.
- `main` (function) [`tools/check_kb_sync.py:43`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/check_kb_sync.py#L43) `def main()`

## tools/check_mutant_anchors.py
- `bash_unquote` (function) [`tools/check_mutant_anchors.py:26`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/check_mutant_anchors.py#L26) `def bash_unquote(expr)` -- Collapse the escapes bash applies inside the MUTATIONS string.
- `unescaped_quote` (function) [`tools/check_mutant_anchors.py:41`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/check_mutant_anchors.py#L41) `def unescaped_quote(expr)` -- True when expr holds a double quote bash would not keep.
- `parse_mutations` (function) [`tools/check_mutant_anchors.py:58`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/check_mutant_anchors.py#L58) `def parse_mutations(text)` -- Extract (name, expression, target) triples from the MUTATIONS block.
- `anchor_matches` (function) [`tools/check_mutant_anchors.py:84`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/check_mutant_anchors.py#L84) `def anchor_matches(repo, target, expr)` -- Apply the sed expression to a scratch copy; True when it changes it.
- `main` (function) [`tools/check_mutant_anchors.py:105`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/check_mutant_anchors.py#L105) `def main()` -- Entry point: report anchors that change nothing and exit nonzero.

## tools/check_provenance.py
- `load_manifest` (function) [`tools/check_provenance.py:35`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/check_provenance.py#L35) `def load_manifest(cfg)` -- Read and return the manifest object, raising on unreadable JSON.
- `expand_scan` (function) [`tools/check_provenance.py:41`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/check_provenance.py#L41) `def expand_scan(patterns)` -- Expand scan patterns to a sorted, deduplicated list of paths.
- `check_entry` (function) [`tools/check_provenance.py:49`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/check_provenance.py#L49) `def check_entry(path, entry, allowed, cfg)` -- Return failure strings for one manifest entry.
- `check_manifest` (function) [`tools/check_provenance.py:63`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/check_provenance.py#L63) `def check_manifest(manifest, cfg)` -- Return failure strings for the whole manifest.
- `main` (function) [`tools/check_provenance.py:86`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/check_provenance.py#L86) `def main()` -- Entry point used by lint and CI.

## tools/check_spin_discipline.py
- `iter_functions` (function) [`tools/check_spin_discipline.py:38`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/check_spin_discipline.py#L38) `def iter_functions(path)` -- Yield (name, first_line, body_lines) with a brace-depth split.
- `check_file` (function) [`tools/check_spin_discipline.py:64`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/check_spin_discipline.py#L64) `def check_file(path)` -- Return a list of violation strings for one translation unit.
- `main` (function) [`tools/check_spin_discipline.py:99`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/check_spin_discipline.py#L99) `def main(argv)` -- Walk the configured roots and fail closed on any violation.

## tools/check_surprising.py
- `load_cpg` (function) [`tools/check_surprising.py:25`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/check_surprising.py#L25) `def load_cpg(path)` -- Load and parse the CPG JSON-LD file.
- `build_graph` (function) [`tools/check_surprising.py:33`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/check_surprising.py#L33) `def build_graph(cpg)` -- Build adjacency list from CPG nodes and edges.
- `bfs_min_hops` (function) [`tools/check_surprising.py:56`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/check_surprising.py#L56) `def bfs_min_hops(nodes, edges, source, target_community, max_hops)` -- BFS from source to any node in target_community, returning hop count.
- `find_surprising_connections` (function) [`tools/check_surprising.py:87`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/check_surprising.py#L87) `def find_surprising_connections(nodes, edges, min_hops)` -- Find connections of min_hops or more between distinct communities.
- `main` (function) [`tools/check_surprising.py:118`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/check_surprising.py#L118) `def main()`

## tools/check_syscall_sanitize.py
- `split_functions` (function) [`tools/check_syscall_sanitize.py:70`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/check_syscall_sanitize.py#L70) `def split_functions(lines)` -- Yield (name, start, body_lines) triples using brace depth.
- `checked_names` (function) [`tools/check_syscall_sanitize.py:113`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/check_syscall_sanitize.py#L113) `def checked_names(body)` -- Return identifiers named inside sanitizer checks in a body.
- `delegated_only` (function) [`tools/check_syscall_sanitize.py:123`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/check_syscall_sanitize.py#L123) `def delegated_only(body, alias)` -- Decide whether an alias flows only into sanitizing callees.
- `split_top_args` (function) [`tools/check_syscall_sanitize.py:144`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/check_syscall_sanitize.py#L144) `def split_top_args(argtext)` -- Split a call argument list on top-level commas only.
- `audit_body` (function) [`tools/check_syscall_sanitize.py:163`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/check_syscall_sanitize.py#L163) `def audit_body(name, body)` -- Return violation strings for one function body.
- `audit_file` (function) [`tools/check_syscall_sanitize.py:218`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/check_syscall_sanitize.py#L218) `def audit_file(path)` -- Audit every handler in one file, return violation strings.
- `main` (function) [`tools/check_syscall_sanitize.py:229`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/check_syscall_sanitize.py#L229) `def main()` -- Entry point used by lint and CI.

## tools/clip_bridge.py
- `valid_dst` (function) [`tools/clip_bridge.py:41`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/clip_bridge.py#L41) `def valid_dst(name, cfg)` -- True when name is a safe guest path.
- `printable_line` (function) [`tools/clip_bridge.py:52`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/clip_bridge.py#L52) `def printable_line(line, cfg)` -- True when every char survives the kernel readline.
- `build_plan` (function) [`tools/clip_bridge.py:59`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/clip_bridge.py#L59) `def build_plan(text, dst, cfg)` -- Return (ok, lines, diagnostic) for carrying text to dst.
- `main` (function) [`tools/clip_bridge.py:84`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/clip_bridge.py#L84) `def main(argv)` -- Entry point: clip_bridge.py <src-file> <dst-name>.

## tools/doom_pwad.py
Imported by: [`tests/test_doom_pwad.py`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tests/test_doom_pwad.py)
- `pad_tex` (function) [`tools/doom_pwad.py:165`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/doom_pwad.py#L165) `def pad_tex(raw)` -- Return a texture or flat name padded to its 8-byte field.
- `parse_grid` (function) [`tools/doom_pwad.py:172`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/doom_pwad.py#L172) `def parse_grid(text)` -- Parse grid text into rows, refusing empty or ragged input.
- `grid_extents` (function) [`tools/doom_pwad.py:195`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/doom_pwad.py#L195) `def grid_extents(rows)` -- Return coordinate bounds of the lattice in map units.
- `is_wall` (function) [`tools/doom_pwad.py:203`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/doom_pwad.py#L203) `def is_wall(rows, row, col)` -- Treat out-of-bounds cells as solid wall so maps stay closed.
- `flood_reachable` (function) [`tools/doom_pwad.py:210`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/doom_pwad.py#L210) `def flood_reachable(rows)` -- Return the walkable set reachable from the player start tile.
- `validate_grid` (function) [`tools/doom_pwad.py:240`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/doom_pwad.py#L240) `def validate_grid(rows)` -- Enforce single player, single exit, and full reachability.
- `cell_corners` (function) [`tools/doom_pwad.py:269`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/doom_pwad.py#L269) `def cell_corners(row, col)` -- Return cell corners as (x0, x1, y_top, y_bottom) in map units.
- `cell_class` (function) [`tools/doom_pwad.py:279`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/doom_pwad.py#L279) `def cell_class(cell)` -- Classify a walkable cell: doors stand alone, styles never merge.
- `label_regions` (function) [`tools/doom_pwad.py:291`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/doom_pwad.py#L291) `def label_regions(rows)` -- Flood same-class walkable cells into region ids; walls stay -1.
- `region_sector` (function) [`tools/doom_pwad.py:326`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/doom_pwad.py#L326) `def region_sector(region, door_tag)` -- Map a labelled region to its sector record fields and wall skin.
- `compile_geometry` (function) [`tools/doom_pwad.py:371`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/doom_pwad.py#L371) `def compile_geometry(rows, exit_pos, wall_side)` -- Compile edges into vertexes, two-sided rooms and tagged doors.
- `vertex` (function) [`tools/doom_pwad.py:386`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/doom_pwad.py#L386) `def vertex(x, y)` -- Deduplicate lattice points shared by adjacent edges.
- `compile_things` (function) [`tools/doom_pwad.py:485`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/doom_pwad.py#L485) `def compile_things(rows)` -- Compile thing stamps into mapthing records in scan order.
- `seg_angle` (function) [`tools/doom_pwad.py:506`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/doom_pwad.py#L506) `def seg_angle(dx, dy)` -- Return the stored short angle for a seg direction vector.
- `build_lumps` (function) [`tools/doom_pwad.py:516`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/doom_pwad.py#L516) `def build_lumps(rows)` -- Compile a validated grid into the eleven E1M1 lump payloads.
- `build_pwad` (function) [`tools/doom_pwad.py:597`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/doom_pwad.py#L597) `def build_pwad(rows)` -- Assemble lump payloads into a complete PWAD byte string.
- `read_pwad` (function) [`tools/doom_pwad.py:616`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/doom_pwad.py#L616) `def read_pwad(data)` -- Split PWAD bytes into header fields and an ordered lump table.
- `check_pwad` (function) [`tools/doom_pwad.py:639`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/doom_pwad.py#L639) `def check_pwad(data)` -- Validate lump order, record sizes and cross-lump references.
- `payload` (function) [`tools/doom_pwad.py:650`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/doom_pwad.py#L650) `def payload(name)` -- Slice one lump payload out of the file image.
- `check_multiple` (function) [`tools/doom_pwad.py:655`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/doom_pwad.py#L655) `def check_multiple(name, fmt)` -- Require the lump length to hold whole records only.
- `cmd_build` (function) [`tools/doom_pwad.py:816`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/doom_pwad.py#L816) `def cmd_build(grid_path, out_path)` -- Build a PWAD from a grid file, refusing to write on any error.
- `cmd_check` (function) [`tools/doom_pwad.py:826`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/doom_pwad.py#L826) `def cmd_check(path)` -- Validate a PWAD file and report its lump census on success.
- `main` (function) [`tools/doom_pwad.py:834`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/doom_pwad.py#L834) `def main(argv)` -- Dispatch the build, check and info verbs with host-safe errors.

## tools/gdb_repro.py
Depends on: [`kernel/time.c`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/time.c)
- `rs` (function) [`tools/gdb_repro.py:23`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/gdb_repro.py#L23) `def rs(m, t)`
- `main` (function) [`tools/gdb_repro.py:27`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/gdb_repro.py#L27) `def main()`
- `send` (function) [`tools/gdb_repro.py:65`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/gdb_repro.py#L65) `def send(line)`
- `quit_doom` (function) [`tools/gdb_repro.py:70`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/gdb_repro.py#L70) `def quit_doom()`

## tools/gen_avatar.py
- `AvatarPainter.__init__` (method) [`tools/gen_avatar.py:64`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/gen_avatar.py#L64) `def __init__(self, cfg)`
- `AvatarPainter.background` (method) [`tools/gen_avatar.py:83`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/gen_avatar.py#L83) `def background(self)`
- `AvatarPainter.hair_back` (method) [`tools/gen_avatar.py:86`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/gen_avatar.py#L86) `def hair_back(self)`
- `AvatarPainter.face` (method) [`tools/gen_avatar.py:96`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/gen_avatar.py#L96) `def face(self)`
- `AvatarPainter.eye` (method) [`tools/gen_avatar.py:103`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/gen_avatar.py#L103) `def eye(self, cx, cy)`
- `AvatarPainter.eyes` (method) [`tools/gen_avatar.py:123`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/gen_avatar.py#L123) `def eyes(self)`
- `AvatarPainter.nose_mouth` (method) [`tools/gen_avatar.py:127`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/gen_avatar.py#L127) `def nose_mouth(self)`
- `AvatarPainter.bangs` (method) [`tools/gen_avatar.py:134`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/gen_avatar.py#L134) `def bangs(self)`
- `AvatarPainter.ribbon` (method) [`tools/gen_avatar.py:149`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/gen_avatar.py#L149) `def ribbon(self)`
- `AvatarPainter.render` (method) [`tools/gen_avatar.py:157`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/gen_avatar.py#L157) `def render(self)`
- `load_portrait` (function) [`tools/gen_avatar.py:169`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/gen_avatar.py#L169) `def load_portrait(path, crop)` -- Crop the square face region of a picture and downsample it.
- `parse_crop` (function) [`tools/gen_avatar.py:180`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/gen_avatar.py#L180) `def parse_crop(text)` -- Parse 'X,Y,SIZE' into three integers or abort with a clear message.
- `write_header` (function) [`tools/gen_avatar.py:191`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/gen_avatar.py#L191) `def write_header(image, path)` -- Write the avatar as a C header, atomically.
- `main` (function) [`tools/gen_avatar.py:225`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/gen_avatar.py#L225) `def main(argv)` -- Entry point: render, write the header, optionally a preview PNG.

## tools/gen_desktop_pngs.py
- `scaled` (function) [`tools/gen_desktop_pngs.py:75`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/gen_desktop_pngs.py#L75) `def scaled(im, scale)` -- Resize an image by a factor with Lanczos, never below one pixel.
- `fit_wallpaper` (function) [`tools/gen_desktop_pngs.py:81`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/gen_desktop_pngs.py#L81) `def fit_wallpaper(im)` -- Whole source, centred, over a blurred and dimmed cover-scaled copy.
- `write_atomic` (function) [`tools/gen_desktop_pngs.py:93`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/gen_desktop_pngs.py#L93) `def write_atomic(img, path)`
- `main` (function) [`tools/gen_desktop_pngs.py:99`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/gen_desktop_pngs.py#L99) `def main()`

## tools/gen_icons.py
- `make_png` (function) [`tools/gen_icons.py:179`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/gen_icons.py#L179) `def make_png(pixels, palette, width, height)` -- Create a minimal indexed-colour PNG from pixel indices and a palette.
- `make_chunk` (function) [`tools/gen_icons.py:209`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/gen_icons.py#L209) `def make_chunk(chunk_type, data)`
- `main` (function) [`tools/gen_icons.py:214`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/gen_icons.py#L214) `def main()`

## tools/gen_zip_fixtures.py
- `write_zip` (function) [`tools/gen_zip_fixtures.py:28`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/gen_zip_fixtures.py#L28) `def write_zip(path, entries)` -- entries: list of (name, data_or_None).  data None marks a directory.
- `main` (function) [`tools/gen_zip_fixtures.py:42`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/gen_zip_fixtures.py#L42) `def main()`

## tools/kernel_feature_survey.py
- `iter_sources` (function) [`tools/kernel_feature_survey.py:34`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/kernel_feature_survey.py#L34) `def iter_sources(root)` -- Yield C source paths under root, skipping vendored and cache dirs.
- `find_fnptr_hits` (function) [`tools/kernel_feature_survey.py:43`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/kernel_feature_survey.py#L43) `def find_fnptr_hits(path, text)` -- Return line numbers declaring function pointers.
- `find_asm_constraints` (function) [`tools/kernel_feature_survey.py:49`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/kernel_feature_survey.py#L49) `def find_asm_constraints(path, text)` -- Return sorted constraint letters used in extended asm.
- `count_params` (function) [`tools/kernel_feature_survey.py:59`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/kernel_feature_survey.py#L59) `def count_params(params)` -- Count parameters, treating void and empty as zero.
- `survey` (function) [`tools/kernel_feature_survey.py:67`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/kernel_feature_survey.py#L67) `def survey(root)` -- Collect findings per category across all sources.
- `render_text` (function) [`tools/kernel_feature_survey.py:103`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/kernel_feature_survey.py#L103) `def render_text(findings)` -- Render findings as plain text.
- `main` (function) [`tools/kernel_feature_survey.py:122`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/kernel_feature_survey.py#L122) `def main(argv)` -- Entry point for the survey tool.

## tools/lisp_scoped.sh
- `say` (function) [`tools/lisp_scoped.sh:8`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/lisp_scoped.sh#L8)
- `die` (function) [`tools/lisp_scoped.sh:9`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/lisp_scoped.sh#L9)
- `mutant` (function) [`tools/lisp_scoped.sh:20`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/lisp_scoped.sh#L20)
- `lisp_mut` (function) [`tools/lisp_scoped.sh:41`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/lisp_scoped.sh#L41)
- `mut_usage` (function) [`tools/lisp_scoped.sh:63`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/lisp_scoped.sh#L63)

## tools/make_usb.sh
- `usage` (function) [`tools/make_usb.sh:40`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/make_usb.sh#L40)
- `wizard` (function) [`tools/make_usb.sh:56`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/make_usb.sh#L56)

## tools/minifs_dump.py
- `u16` (function) [`tools/minifs_dump.py:13`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minifs_dump.py#L13) `def u16(d, o)`
- `u32` (function) [`tools/minifs_dump.py:14`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minifs_dump.py#L14) `def u32(d, o)`
- `mode_str` (function) [`tools/minifs_dump.py:16`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minifs_dump.py#L16) `def mode_str(m)`
- `FS.__init__` (method) [`tools/minifs_dump.py:26`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minifs_dump.py#L26) `def __init__(self, fn)`
- `FS.blk` (method) [`tools/minifs_dump.py:29`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minifs_dump.py#L29) `def blk(self, n)`
- `FS.inode` (method) [`tools/minifs_dump.py:38`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minifs_dump.py#L38) `def inode(self, i)`
- `FS.read` (method) [`tools/minifs_dump.py:48`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minifs_dump.py#L48) `def read(self, ino)`
- `FS.resolve` (method) [`tools/minifs_dump.py:68`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minifs_dump.py#L68) `def resolve(self, path)`
- `FS.ls` (method) [`tools/minifs_dump.py:87`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minifs_dump.py#L87) `def ls(self, ino, prefix)`
- `main` (function) [`tools/minifs_dump.py:106`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minifs_dump.py#L106) `def main()`

## tools/minifs_fsck.py
- `u16` (function) [`tools/minifs_fsck.py:13`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minifs_fsck.py#L13) `def u16(d, o)`
- `u32` (function) [`tools/minifs_fsck.py:14`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minifs_fsck.py#L14) `def u32(d, o)`
- `crc32` (function) [`tools/minifs_fsck.py:15`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minifs_fsck.py#L15) `def crc32(data)`
- `FSCK.__init__` (method) [`tools/minifs_fsck.py:24`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minifs_fsck.py#L24) `def __init__(self, fn)`
- `FSCK.blk` (method) [`tools/minifs_fsck.py:49`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minifs_fsck.py#L49) `def blk(self, n)`
- `FSCK.inode` (method) [`tools/minifs_fsck.py:58`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minifs_fsck.py#L58) `def inode(self, i)`
- `FSCK.inode_crc_ok` (method) [`tools/minifs_fsck.py:65`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minifs_fsck.py#L65) `def inode_crc_ok(self, i)`
- `FSCK.read` (method) [`tools/minifs_fsck.py:71`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minifs_fsck.py#L71) `def read(self, ino)`
- `FSCK.err` (method) [`tools/minifs_fsck.py:86`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minifs_fsck.py#L86) `def err(self, msg)`
- `FSCK.mark_block` (method) [`tools/minifs_fsck.py:88`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minifs_fsck.py#L88) `def mark_block(self, n)`
- `FSCK.scan_inode` (method) [`tools/minifs_fsck.py:93`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minifs_fsck.py#L93) `def scan_inode(self, i)`
- `FSCK.scan_dir` (method) [`tools/minifs_fsck.py:105`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minifs_fsck.py#L105) `def scan_dir(self, ino)`
- `FSCK.bitmap_free` (method) [`tools/minifs_fsck.py:137`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minifs_fsck.py#L137) `def bitmap_free(self, start, count)` -- Clear bits among the first count bits of the bitmap at block start.
- `FSCK.check_counters` (method) [`tools/minifs_fsck.py:146`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minifs_fsck.py#L146) `def check_counters(self)` -- The superblock free counters must match the bitmaps, or every free-space report (and the kernel's own decrement)...
- `FSCK.run` (method) [`tools/minifs_fsck.py:161`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minifs_fsck.py#L161) `def run(self)`
- `main` (function) [`tools/minifs_fsck.py:173`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minifs_fsck.py#L173) `def main()`

## tools/minifs_saves.py
- `u16` (function) [`tools/minifs_saves.py:53`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minifs_saves.py#L53) `def u16(d, o)`
- `u32` (function) [`tools/minifs_saves.py:57`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minifs_saves.py#L57) `def u32(d, o)`
- `Image.__init__` (method) [`tools/minifs_saves.py:64`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minifs_saves.py#L64) `def __init__(self, fn, base)`
- `Image.close` (method) [`tools/minifs_saves.py:72`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minifs_saves.py#L72) `def close(self)`
- `Image.blk` (method) [`tools/minifs_saves.py:75`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minifs_saves.py#L75) `def blk(self, n)`
- `FS.__init__` (method) [`tools/minifs_saves.py:86`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minifs_saves.py#L86) `def __init__(self, img)`
- `FS.inode` (method) [`tools/minifs_saves.py:95`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minifs_saves.py#L95) `def inode(self, i)`
- `FS.is_dir` (method) [`tools/minifs_saves.py:110`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minifs_saves.py#L110) `def is_dir(self, st)`
- `FS.read_file` (method) [`tools/minifs_saves.py:113`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minifs_saves.py#L113) `def read_file(self, ino)`
- `FS.listdir` (method) [`tools/minifs_saves.py:146`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minifs_saves.py#L146) `def listdir(self, ino)`
- `FS.read_file_dir` (method) [`tools/minifs_saves.py:165`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minifs_saves.py#L165) `def read_file_dir(self, ino)`
- `FS.read_file_raw` (method) [`tools/minifs_saves.py:173`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minifs_saves.py#L173) `def read_file_raw(self, st)`
- `FS.resolve` (method) [`tools/minifs_saves.py:197`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minifs_saves.py#L197) `def resolve(self, path)`
- `valid_name` (function) [`tools/minifs_saves.py:216`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minifs_saves.py#L216) `def valid_name(nm)`
- `strict_name` (function) [`tools/minifs_saves.py:224`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minifs_saves.py#L224) `def strict_name(nm)`
- `find_partition_base` (function) [`tools/minifs_saves.py:233`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minifs_saves.py#L233) `def find_partition_base(fn)` -- Locate the MiniFS partition inside a host image file.
- `cmd_backup` (function) [`tools/minifs_saves.py:271`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minifs_saves.py#L271) `def cmd_backup(img_path, stage)`
- `walk` (function) [`tools/minifs_saves.py:293`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minifs_saves.py#L293) `def walk(dir_ino, rel)`
- `main` (function) [`tools/minifs_saves.py:343`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minifs_saves.py#L343) `def main(argv)`

## tools/minios_cli.py
Depends on: [`kernel/time.c`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/time.c)
- `Client.__init__` (method) [`tools/minios_cli.py:39`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minios_cli.py#L39) `def __init__(self)`
- `Client.request` (method) [`tools/minios_cli.py:56`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minios_cli.py#L56) `def request(self, method, params)`
- `Client.tool` (method) [`tools/minios_cli.py:77`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minios_cli.py#L77) `def tool(self, name, params)`
- `Client.close` (method) [`tools/minios_cli.py:87`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minios_cli.py#L87) `def close(self)`
- `main` (function) [`tools/minios_cli.py:100`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minios_cli.py#L100) `def main()`

## tools/minios_gui.py
Depends on: [`kernel/time.c`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/time.c)
- `read_serial` (function) [`tools/minios_gui.py:50`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minios_gui.py#L50) `def read_serial(master, timeout)`
- `QMP.__init__` (method) [`tools/minios_gui.py:67`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minios_gui.py#L67) `def __init__(self, path)`
- `QMP.cmd` (method) [`tools/minios_gui.py:79`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minios_gui.py#L79) `def cmd(self, obj)`
- `QMP.mouse` (method) [`tools/minios_gui.py:98`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minios_gui.py#L98) `def mouse(self, dx, dy, click)`
- `QMP.key` (method) [`tools/minios_gui.py:108`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minios_gui.py#L108) `def key(self, qcode, up)`
- `QMP.screendump` (method) [`tools/minios_gui.py:114`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minios_gui.py#L114) `def screendump(self, path)`
- `main` (function) [`tools/minios_gui.py:118`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minios_gui.py#L118) `def main()`

## tools/minios_hyper.py
Depends on: [`kernel/time.c`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/time.c)
- `RspCodec.encode` (method) [`tools/minios_hyper.py:77`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minios_hyper.py#L77) `def encode(payload)` -- Wrap raw payload bytes into a $...#cs frame.
- `RspCodec.decode` (method) [`tools/minios_hyper.py:85`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minios_hyper.py#L85) `def decode(frame)` -- Extract payload from a $...#cs frame, empty bytes on malformed.
- `QmpChannel.__init__` (method) [`tools/minios_hyper.py:99`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minios_hyper.py#L99) `def __init__(self, path)`
- `QmpChannel.raw` (method) [`tools/minios_hyper.py:117`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minios_hyper.py#L117) `def raw(self, obj)` -- Send one QMP object and return the raw reply bytes.
- `QmpChannel.screendump` (method) [`tools/minios_hyper.py:121`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minios_hyper.py#L121) `def screendump(self, path)` -- Ask QEMU to write the VGA frame to path.
- `QmpChannel.rel` (method) [`tools/minios_hyper.py:126`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minios_hyper.py#L126) `def rel(self, dx, dy)` -- Inject relative mouse motion.
- `QmpChannel.key` (method) [`tools/minios_hyper.py:132`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minios_hyper.py#L132) `def key(self, qcode)` -- Tap one qemu keycode down and up.
- `QmpChannel.status` (method) [`tools/minios_hyper.py:141`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minios_hyper.py#L141) `def status(self)` -- Query the VM run state.
- `QmpChannel.close` (method) [`tools/minios_hyper.py:145`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minios_hyper.py#L145) `def close(self)`
- `GdbChannel.__init__` (method) [`tools/minios_hyper.py:155`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minios_hyper.py#L155) `def __init__(self, port)`
- `GdbChannel.regs` (method) [`tools/minios_hyper.py:181`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minios_hyper.py#L181) `def regs(self)` -- Return raw g-packet bytes, empty on failure.
- `GdbChannel.read_mem` (method) [`tools/minios_hyper.py:185`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minios_hyper.py#L185) `def read_mem(self, addr, length)` -- Read length bytes at addr, None on failure or malformed reply.
- `GdbChannel.halt` (method) [`tools/minios_hyper.py:195`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minios_hyper.py#L195) `def halt(self)`
- `GdbChannel.cont` (method) [`tools/minios_hyper.py:201`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minios_hyper.py#L201) `def cont(self)`
- `GdbChannel.close` (method) [`tools/minios_hyper.py:204`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minios_hyper.py#L204) `def close(self)`
- `Guest.__init__` (method) [`tools/minios_hyper.py:214`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minios_hyper.py#L214) `def __init__(self, with_gdb)`
- `Guest.snapshot` (method) [`tools/minios_hyper.py:276`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minios_hyper.py#L276) `def snapshot(self)`
- `Guest.wait_for` (method) [`tools/minios_hyper.py:280`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minios_hyper.py#L280) `def wait_for(self, marker, timeout)`
- `Guest.send` (method) [`tools/minios_hyper.py:288`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minios_hyper.py#L288) `def send(self, line, settle)`
- `Guest.qmp_chan` (method) [`tools/minios_hyper.py:298`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minios_hyper.py#L298) `def qmp_chan(self)`
- `Guest.gdb_chan` (method) [`tools/minios_hyper.py:303`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minios_hyper.py#L303) `def gdb_chan(self)`
- `Guest.dump` (method) [`tools/minios_hyper.py:308`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minios_hyper.py#L308) `def dump(self, name)`
- `Guest.stop` (method) [`tools/minios_hyper.py:314`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minios_hyper.py#L314) `def stop(self)`
- `FrameDiff.mean_diff` (method) [`tools/minios_hyper.py:343`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minios_hyper.py#L343) `def mean_diff(a_path, b_path)` -- Mean absolute grey difference above the taskbar strip.
- `FrameDiff.cursor_positions` (method) [`tools/minios_hyper.py:356`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minios_hyper.py#L356) `def cursor_positions(shot_path)` -- Clustered arrow-template hit positions, static-safe.
- `FrameDiff.count_cursors` (method) [`tools/minios_hyper.py:394`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minios_hyper.py#L394) `def count_cursors(shot_path)` -- Clustered arrow-sprite count for one frame.
- `FrameDiff.moved_cursors` (method) [`tools/minios_hyper.py:399`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minios_hyper.py#L399) `def moved_cursors(before_path, after_path)` -- Hits in after with no neighbour in before, the live pointer.
- `HyperChecks.__init__` (method) [`tools/minios_hyper.py:412`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minios_hyper.py#L412) `def __init__(self, guest)`
- `HyperChecks.vga_idle` (method) [`tools/minios_hyper.py:415`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minios_hyper.py#L415) `def vga_idle(self)` -- Two idle frames must match, no unsolicited redraw or flicker.
- `HyperChecks.vga_cursor` (method) [`tools/minios_hyper.py:427`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minios_hyper.py#L427) `def vga_cursor(self)` -- One live pointer must move, static template hits are ignored.
- `HyperChecks.gfx_frames` (method) [`tools/minios_hyper.py:439`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minios_hyper.py#L439) `def gfx_frames(self)` -- The composited-frame counter must climb across a real present.
- `HyperChecks.pixel_oob` (method) [`tools/minios_hyper.py:452`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minios_hyper.py#L452) `def pixel_oob(self)` -- Out-of-range pixel probes must diagnose, never wrap or crash.
- `HyperChecks.sys_trace` (method) [`tools/minios_hyper.py:465`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minios_hyper.py#L465) `def sys_trace(self)` -- Verbose trace must show a named syscall for a real program.
- `run_selftest` (function) [`tools/minios_hyper.py:491`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minios_hyper.py#L491) `def run_selftest()` -- Host-only vectors for the packet codec and pixel math, no QEMU.
- `check` (function) [`tools/minios_hyper.py:495`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minios_hyper.py#L495) `def check(ok, msg)`
- `run_boot` (function) [`tools/minios_hyper.py:523`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minios_hyper.py#L523) `def run_boot(checks, extra_shell, interactive)` -- Boot the guest and run the requested scripted checks.
- `repl` (function) [`tools/minios_hyper.py:561`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minios_hyper.py#L561) `def repl(guest)` -- Tiny interactive loop joining shell, QMP and gdb reads.
- `main` (function) [`tools/minios_hyper.py:591`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/minios_hyper.py#L591) `def main(argv)` -- Parse argv and dispatch to selftest, boot checks or repl.

## tools/mkcpyzip.py
- `build_zip` (function) [`tools/mkcpyzip.py:22`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/mkcpyzip.py#L22) `def build_zip(lib_dir, out_zip, skip)` -- Write out_zip with the Lib tree minus skip dirs; return file count.
- `main` (function) [`tools/mkcpyzip.py:41`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tools/mkcpyzip.py#L41) `def main()`


Next: [API_p22.md](Agent-API_p22)
