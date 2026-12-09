# Symbols (page 12 of 29)
Previous: [SYMBOLS_p11.md](Agent-SYMBOLS_p11)

| Symbol | Kind | File:Line | Signature |
|--------|------|-----------|-----------|
| `jelly_rect` | function | [`kernel/vga_fb.c:3687`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L3687) | `static int jelly_rect(int *x, int *y, int *w, int *h)` |
| `jelly_shadow_px` | function | [`kernel/vga_fb.c:3753`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L3753) | `static unsigned int jelly_shadow_px(int x, int y)` |
| `jelly_tick` | function | [`kernel/vga_fb.c:3866`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L3866) | `static void jelly_tick(int held)` |
| `jelly_try_present` | function | [`kernel/vga_fb.c:3842`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L3842) | `static int jelly_try_present(void)` |
| `jelly_warp_band` | function | [`kernel/vga_fb.c:3785`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L3785) | `static void jelly_warp_band(void)` |
| `letterbox` | function | [`kernel/vga_fb.c:612`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L612) | `* present to repaint chrome plus letterbox (after a desktop redraw or a * view change);` |
| `lg_alloc` | function | [`kernel/vga_fb.c:349`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L349) | `static void lg_alloc(void)` |
| `lg_get` | function | [`kernel/vga_fb.c:321`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L321) | `static const char *lg_get(int i)` |
| `lg_push` | function | [`kernel/vga_fb.c:328`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L328) | `static void lg_push(const char *line, int len)` |
| `line` | function | [`kernel/vga_fb.c:3533`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L3533) | `* display stale bytes left over from a longer previous line (e.g. the prompt  * would show the ta...` |
| `line_at` | function | [`kernel/vga_fb.c:416`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L416) | `static const char *line_at(int abs, int *off)` |
| `line_nrows` | function | [`kernel/vga_fb.c:380`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L380) | `static int line_nrows(int len)` |
| `mouse_apply_wheel` | function | [`kernel/vga_fb.c:5251`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L5251) | `static void mouse_apply_wheel(int wheel, int step)` |
| `mouse_drag_gfx` | function | [`kernel/vga_fb.c:5275`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L5275) | `static void mouse_drag_gfx(const wm_geom_config_t *gcfg, int mx, int my)` |
| `mouse_drag_term` | function | [`kernel/vga_fb.c:5332`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L5332) | `static void mouse_drag_term(const wm_geom_config_t *gcfg, int win_w, int mx, int my, int gfx_cursor)` |
| `mouse_focus_topmost` | function | [`kernel/vga_fb.c:5225`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L5225) | `static int mouse_focus_topmost(int mx, int my)` |
| `mouse_scrollbar` | function | [`kernel/vga_fb.c:5355`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L5355) | `static void mouse_scrollbar(const wm_geom_config_t *gcfg, int mx, int my)` |
| `path` | function | [`kernel/vga_fb.c:5404`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L5404) | `* present path (blit_gfx_buf) is the sole cursor painter. The tick * used to share the sprite state with it and...` |
| `pipe_field` | function | [`kernel/vga_fb.c:4597`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L4597) | `static const char *pipe_field(const char *line, int idx, char *buf, int buflen)` |
| `pointer` | function | [`kernel/vga_fb.c:5272`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L5272) | `* tiled window floats it at native size under the pointer (the grab point * keeps its relative position along the...` |
| `render_blank_row` | function | [`kernel/vga_fb.c:3412`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L3412) | `static void render_blank_row(int vrow)` |
| `render_row` | function | [`kernel/vga_fb.c:3422`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L3422) | `static void render_row(int vrow, int abs)` |
| `shcmd_base` | function | [`kernel/vga_fb.c:707`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L707) | `static void shcmd_base(const char *cmd, char *out, unsigned long cap)` |
| `shortcut_cell_left` | function | [`kernel/vga_fb.c:4740`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L4740) | `static int shortcut_cell_left(int i)` |
| `shortcut_draw_scaled` | function | [`kernel/vga_fb.c:4803`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L4803) | `static void shortcut_draw_scaled(const struct desktop_shortcut *sc,                              ...` |
| `shortcuts_layout` | function | [`kernel/vga_fb.c:4722`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L4722) | `static void shortcuts_layout(void)` |
| `state` | function | [`kernel/vga_fb.c:5518`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L5518) | `* ignores the button state (the arming press is consumed) and settles      * once on expiry, so t...` |
| `strip_compose_begin` | function | [`kernel/vga_fb.c:5120`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L5120) | `static int strip_compose_begin(void)` |
| `strip_compose_end` | function | [`kernel/vga_fb.c:5131`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L5131) | `static void strip_compose_end(int owner, int x, int y, int w, int h)` |
| `taskbar` | function | [`kernel/vga_fb.c:2754`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L2754) | `* minimize hides the app to the taskbar (it never closes it), maximize  * toggles true fullscreen...` |
| `taskbar_handle_click` | function | [`kernel/vga_fb.c:3316`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L3316) | `static void taskbar_handle_click(int mx, int my)` |
| `taskbar_layout` | function | [`kernel/vga_fb.c:3120`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L3120) | `static void taskbar_layout(void)` |
| `taskbar_render` | function | [`kernel/vga_fb.c:3160`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L3160) | `static void taskbar_render(void)` |
| `taskbar_theme_cycle` | function | [`kernel/vga_fb.c:3276`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L3276) | `static void taskbar_theme_cycle(void)` |
| `taskbar_tick` | function | [`kernel/vga_fb.c:3239`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L3239) | `static void taskbar_tick(void)` |
| `term_close_default` | function | [`kernel/vga_fb.c:4307`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L4307) | `static void term_close_default(void)` |
| `term_finish_layout` | function | [`kernel/vga_fb.c:4391`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L4391) | `static void term_finish_layout(void)` |
| `term_max_cols` | function | [`kernel/vga_fb.c:4382`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L4382) | `static int term_max_cols(void)` |
| `term_max_rows` | function | [`kernel/vga_fb.c:4386`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L4386) | `static int term_max_rows(void)` |
| `term_recalc` | function | [`kernel/vga_fb.c:3061`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L3061) | `static void term_recalc(void)` |
| `term_render` | function | [`kernel/vga_fb.c:3457`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L3457) | `static void term_render(void)` |
| `term_render_active` | function | [`kernel/vga_fb.c:3490`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L3490) | `static void term_render_active(void)` |
| `term_toggle_fullscreen` | function | [`kernel/vga_fb.c:4215`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L4215) | `static void term_toggle_fullscreen(void)` |
| `term_toggle_minimize` | function | [`kernel/vga_fb.c:4238`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L4238) | `static void term_toggle_minimize(void)` |
| `termwin_t` | struct | [`kernel/vga_fb.c:1061`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L1061) | `` |
| `text_px` | function | [`kernel/vga_fb.c:2171`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L2171) | `static void text_px(int px, int py, const char *s, uint8_t fg, uint8_t bg)` |
| `title` | function | [`kernel/vga_fb.c:3170`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L3170) | `* 8px row plus its title (bright when focused). The hint line * starts after it instead of underneath. */ const...` |
| `total_rows` | function | [`kernel/vga_fb.c:390`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L390) | `static int total_rows(void)` |
| `tw_hit` | function | [`kernel/vga_fb.c:1732`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L1732) | `static int tw_hit(int i, int mx, int my)` |
| `tw_park` | function | [`kernel/vga_fb.c:1118`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L1118) | `static void tw_park(int i)` |
| `tw_select` | function | [`kernel/vga_fb.c:1208`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L1208) | `static void tw_select(int i)` |
| `tw_unpark` | function | [`kernel/vga_fb.c:1148`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L1148) | `static void tw_unpark(int i)` |
| `vga_fb_act_empty` | function | [`kernel/vga_fb.c:1672`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L1672) | `int vga_fb_act_empty(void)` |
| `vga_fb_blit_gfx_window` | function | [`kernel/vga_fb.c:3037`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L3037) | `void vga_fb_blit_gfx_window(void)` |
| `vga_fb_blit_nk_rgb_window` | function | [`kernel/vga_fb.c:3052`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L3052) | `void vga_fb_blit_nk_rgb_window(void)` |
| `vga_fb_blit_nk_window` | function | [`kernel/vga_fb.c:3046`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L3046) | `void vga_fb_blit_nk_window(void)` |
| `vga_fb_boot_config` | function | [`kernel/vga_fb.c:98`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L98) | `void vga_fb_boot_config(void)` |
| `vga_fb_boot_history_to_active` | function | [`kernel/vga_fb.c:1337`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L1337) | `static void vga_fb_boot_history_to_active(void)` |
| `vga_fb_char` | function | [`kernel/vga_fb.c:2130`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L2130) | `void vga_fb_char(int col, int row, char c, uint8_t fg, uint8_t bg)` |
| `vga_fb_clear` | function | [`kernel/vga_fb.c:2089`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L2089) | `void vga_fb_clear(void)` |
| `vga_fb_clear_prompt` | function | [`kernel/vga_fb.c:1681`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L1681) | `void vga_fb_clear_prompt(void)` |
| `vga_fb_close_active` | function | [`kernel/vga_fb.c:4323`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L4323) | `int vga_fb_close_active(void)` |
| `vga_fb_draw_desktop` | function | [`kernel/vga_fb.c:3889`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L3889) | `void vga_fb_draw_desktop(void)` |
| `vga_fb_focus_event` | function | [`kernel/vga_fb.c:1103`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L1103) | `const wm_notify_event_t *vga_fb_focus_event(void)` |
| `vga_fb_focus_get` | function | [`kernel/vga_fb.c:1220`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L1220) | `int vga_fb_focus_get(void)` |
| `vga_fb_focus_id` | function | [`kernel/vga_fb.c:1302`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L1302) | `int vga_fb_focus_id(int id)` |
| `vga_fb_focus_next` | function | [`kernel/vga_fb.c:1237`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L1237) | `void vga_fb_focus_next(void)` |
| `vga_fb_focus_report` | function | [`kernel/vga_fb.c:1109`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L1109) | `void vga_fb_focus_report(int before, int source)` |
| `vga_fb_gfx_cursor_draw` | function | [`kernel/vga_fb.c:892`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L892) | `static void vga_fb_gfx_cursor_draw(void)` |
| `vga_fb_gfx_cursor_erase` | function | [`kernel/vga_fb.c:882`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L882) | `static void vga_fb_gfx_cursor_erase(void)` |
| `vga_fb_gfx_map_mouse` | function | [`kernel/vga_fb.c:867`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L867) | `void vga_fb_gfx_map_mouse(int *x, int *y)` |
| `vga_fb_gfx_origin` | function | [`kernel/vga_fb.c:850`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L850) | `void vga_fb_gfx_origin(int *x, int *y)` |
| `vga_fb_gfx_set_hidden` | function | [`kernel/vga_fb.c:4153`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L4153) | `int vga_fb_gfx_set_hidden(int hide)` |
| `vga_fb_gfx_view_name` | function | [`kernel/vga_fb.c:4203`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L4203) | `const char *vga_fb_gfx_view_name(void)` |
| `vga_fb_hide_text_cursor` | function | [`kernel/vga_fb.c:3613`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L3613) | `void vga_fb_hide_text_cursor(void)` |
| `vga_fb_history_page` | function | [`kernel/vga_fb.c:5658`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L5658) | `void vga_fb_history_page(int dir)` |
| `vga_fb_init` | function | [`kernel/vga_fb.c:5670`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L5670) | `void vga_fb_init(void)` |
| `vga_fb_is_fullscreen` | function | [`kernel/vga_fb.c:4269`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L4269) | `int vga_fb_is_fullscreen(void)` |
| `vga_fb_is_minimized` | function | [`kernel/vga_fb.c:4268`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L4268) | `int vga_fb_is_minimized(void)` |
| `vga_fb_layout_cycle` | function | [`kernel/vga_fb.c:1453`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L1453) | `void vga_fb_layout_cycle(void)` |
| `vga_fb_layout_get` | function | [`kernel/vga_fb.c:1469`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L1469) | `int vga_fb_layout_get(void)` |
| `vga_fb_layout_name` | function | [`kernel/vga_fb.c:1475`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L1475) | `const char *vga_fb_layout_name(void)` |
| `vga_fb_layout_set` | function | [`kernel/vga_fb.c:1442`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L1442) | `int vga_fb_layout_set(int mode)` |
| `vga_fb_list_windows` | function | [`kernel/vga_fb.c:1614`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L1614) | `void vga_fb_list_windows(void)` |
| `vga_fb_mouse_init` | function | [`kernel/vga_fb.c:5599`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L5599) | `void vga_fb_mouse_init(void)` |
| `vga_fb_mouse_tick` | function | [`kernel/vga_fb.c:5393`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L5393) | `void vga_fb_mouse_tick(void)` |
| `vga_fb_move_terminal` | function | [`kernel/vga_fb.c:4337`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L4337) | `void vga_fb_move_terminal(int dx, int dy)` |
| `vga_fb_note_prompt` | function | [`kernel/vga_fb.c:1676`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L1676) | `void vga_fb_note_prompt(void)` |
| `vga_fb_nterms_get` | function | [`kernel/vga_fb.c:1221`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L1221) | `int vga_fb_nterms_get(void)` |
| `vga_fb_park_line` | function | [`kernel/vga_fb.c:1702`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L1702) | `void vga_fb_park_line(const char *b, int p)` |
| `vga_fb_pixel` | function | [`kernel/vga_fb.c:2079`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L2079) | `void vga_fb_pixel(int x, int y, uint8_t color)` |
| `vga_fb_pixel_rgb` | function | [`kernel/vga_fb.c:2114`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L2114) | `void vga_fb_pixel_rgb(int x, int y, uint8_t r, uint8_t g, uint8_t b)` |
| `vga_fb_prompt_live` | function | [`kernel/vga_fb.c:1695`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L1695) | `int vga_fb_prompt_live(void)` |
| `vga_fb_prompted` | function | [`kernel/vga_fb.c:1686`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L1686) | `int vga_fb_prompted(void)` |
| `vga_fb_ps2_owner` | function | [`kernel/vga_fb.c:2734`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L2734) | `int vga_fb_ps2_owner(int pid)` |
| `vga_fb_puts_term` | function | [`kernel/vga_fb.c:3599`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L3599) | `void vga_fb_puts_term(const char *s)` |
| `vga_fb_read_rgb` | function | [`kernel/vga_fb.c:1913`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L1913) | `unsigned long vga_fb_read_rgb(int x, int y)` |
| `vga_fb_rect` | function | [`kernel/vga_fb.c:2099`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L2099) | `void vga_fb_rect(int x, int y, int w, int h, uint8_t color)` |
| `vga_fb_rect_rgb` | function | [`kernel/vga_fb.c:2123`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L2123) | `void vga_fb_rect_rgb(int x, int y, int w, int h, uint8_t r, uint8_t g, uint8_t b)` |
| `vga_fb_reset_default` | function | [`kernel/vga_fb.c:4445`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L4445) | `void vga_fb_reset_default(void)` |
| `vga_fb_resize` | function | [`kernel/vga_fb.c:4425`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L4425) | `void vga_fb_resize(int dcols, int drows)` |
| `vga_fb_set_gfx_mode` | function | [`kernel/vga_fb.c:750`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L750) | `void vga_fb_set_gfx_mode(int on)` |
| `vga_fb_set_gfx_palette` | function | [`kernel/vga_fb.c:1838`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L1838) | `void vga_fb_set_gfx_palette(const unsigned char *pal)` |
| `vga_fb_set_gfx_program` | function | [`kernel/vga_fb.c:688`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L688) | `void vga_fb_set_gfx_program(const char *name)` |
| `vga_fb_set_palette` | function | [`kernel/vga_fb.c:2005`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L2005) | `static void vga_fb_set_palette(void)` |
| `vga_fb_snap_window` | function | [`kernel/vga_fb.c:4397`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L4397) | `void vga_fb_snap_window(int zone)` |
| `vga_fb_str` | function | [`kernel/vga_fb.c:2156`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L2156) | `void vga_fb_str(int col, int row, const char *s, uint8_t fg, uint8_t bg)` |
| `vga_fb_term_feed` | function | [`kernel/vga_fb.c:373`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L373) | `void vga_fb_term_feed(const char *line, int len)` |
| `vga_fb_term_ring_init` | function | [`kernel/vga_fb.c:365`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L365) | `void vga_fb_term_ring_init(void)` |
| `vga_fb_text_cursor` | function | [`kernel/vga_fb.c:3605`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L3605) | `void vga_fb_text_cursor(int col)` |
| `vga_fb_theme_name` | function | [`kernel/vga_fb.c:3255`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L3255) | `int vga_fb_theme_name(char *dst, int cap)` |
| `vga_fb_toggle_fullscreen` | function | [`kernel/vga_fb.c:4227`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L4227) | `void vga_fb_toggle_fullscreen(void)` |
| `vga_fb_toggle_minimize` | function | [`kernel/vga_fb.c:4260`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L4260) | `void vga_fb_toggle_minimize(void)` |
| `vga_fb_unpark_line` | function | [`kernel/vga_fb.c:1717`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L1717) | `int vga_fb_unpark_line(char *b, int *p)` |
| `vga_fb_wait_tick` | function | [`kernel/vga_fb.c:5384`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L5384) | `void vga_fb_wait_tick(void)` |
| `wall_level` | function | [`kernel/vga_fb.c:1996`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L1996) | `static int wall_level(int v)` |
| `wallpaper_draw` | function | [`kernel/vga_fb.c:4559`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L4559) | `static void wallpaper_draw(void)` |
| `wallpaper_ensure` | function | [`kernel/vga_fb.c:4502`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L4502) | `static void wallpaper_ensure(void)` |
| `wallpaper_packed` | function | [`kernel/vga_fb.c:4575`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L4575) | `static int wallpaper_packed(int x, int y, unsigned int *out)` |
| `wallpaper_rect` | function | [`kernel/vga_fb.c:5093`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L5093) | `static void wallpaper_rect(int x0, int y0, int w, int h)` |
| `wallpaper_usable` | function | [`kernel/vga_fb.c:4554`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L4554) | `static int wallpaper_usable(void)` |
| `wm_buttons_hit` | function | [`kernel/vga_fb.c:2714`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L2714) | `static int wm_buttons_hit(int mx, int my, int win_x, int win_y, int win_w)` |
| `wm_clear_close` | function | [`kernel/vga_fb.c:2730`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L2730) | `void wm_clear_close(void)` |
| `wm_close_pending` | function | [`kernel/vga_fb.c:2729`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L2729) | `int wm_close_pending(void)` |
| `wm_drag_reset` | function | [`kernel/vga_fb.c:76`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L76) | `static void wm_drag_reset(void)` |
| `wm_draw_buttons` | function | [`kernel/vga_fb.c:2200`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L2200) | `static void wm_draw_buttons(int px, int py, int win_w, uint8_t fg, uint8_t bg)` |
| `wm_emit_focus_moved` | function | [`kernel/vga_fb.c:1091`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L1091) | `static void wm_emit_focus_moved(int before, int source)` |
| `wm_event_cfg` | function | [`kernel/vga_fb.c:67`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L67) | `static wm_event_config_t wm_event_cfg(void)` |
| `wm_focus_cursor_sync` | function | [`kernel/vga_fb.c:1084`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L1084) | `static void wm_focus_cursor_sync(const wm_notify_event_t *e)` |
| `wm_geom_cfg` | function | [`kernel/vga_fb.c:56`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L56) | `static wm_geom_config_t wm_geom_cfg(void)` |
| `wm_gfx_focus_sync` | function | [`kernel/vga_fb.c:1283`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L1283) | `static void wm_gfx_focus_sync(int on)` |
| `wm_gfx_mode_active` | function | [`kernel/vga_fb.c:2731`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L2731) | `int wm_gfx_mode_active(void)` |
| `wm_init_once` | function | [`kernel/vga_fb.c:1183`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L1183) | `static void wm_init_once(void)` |
| `wm_snapshot_state` | function | [`kernel/vga_fb.c:1224`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fb.c#L1224) | `static void wm_snapshot_state(wm_focus_state_t *st)` |
| `fx_wait_until` | function | [`kernel/vga_fx.c:40`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fx.c#L40) | `static void fx_wait_until(unsigned long deadline)` |
| `once` | function | [`kernel/vga_fx.c:95`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fx.c#L95) | `* once (prev[] tracks the revealed frontier per column), then the final  * restore guarantees the...` |
| `vga_fx_enabled` | function | [`kernel/vga_fx.c:32`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fx.c#L32) | `int vga_fx_enabled(void)` |
| `vga_fx_free` | function | [`kernel/vga_fx.c:82`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fx.c#L82) | `void vga_fx_free(unsigned int *buf)` |
| `vga_fx_melt_from_black` | function | [`kernel/vga_fx.c:164`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fx.c#L164) | `void vga_fx_melt_from_black(int x, int y, int w, int h, const unsigned int *newb)` |
| `vga_fx_melt_rect` | function | [`kernel/vga_fx.c:155`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fx.c#L155) | `void vga_fx_melt_rect(int x, int y, int w, int h,     const unsigned int *oldb, const unsigned in...` |
| `vga_fx_restore_rect` | function | [`kernel/vga_fx.c:68`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fx.c#L68) | `void vga_fx_restore_rect(int x, int y, int w, int h, const unsigned int *buf)` |
| `vga_fx_set_enabled` | function | [`kernel/vga_fx.c:27`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fx.c#L27) | `void vga_fx_set_enabled(int on)` |
| `vga_fx_snap_rect` | function | [`kernel/vga_fx.c:46`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/vga_fx.c#L46) | `unsigned int *vga_fx_snap_rect(int x, int y, int w, int h)` |
| `Client` | class | [`mcp/mcp_dbg_driver.py:15`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/mcp_dbg_driver.py#L15) | `class Client` |
| `__init__` | method | [`mcp/mcp_dbg_driver.py:16`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/mcp_dbg_driver.py#L16) | `def __init__(self)` |
| `close` | method | [`mcp/mcp_dbg_driver.py:54`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/mcp_dbg_driver.py#L54) | `def close(self)` |
| `main` | function | [`mcp/mcp_dbg_driver.py:64`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/mcp_dbg_driver.py#L64) | `def main()` |
| `request` | method | [`mcp/mcp_dbg_driver.py:28`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/mcp_dbg_driver.py#L28) | `def request(self, method, params)` |
| `tool` | method | [`mcp/mcp_dbg_driver.py:46`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/mcp_dbg_driver.py#L46) | `def tool(self, name, params)` |
| `Client` | class | [`mcp/mcp_dogfood.py:19`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/mcp_dogfood.py#L19) | `class Client` |
| `__init__` | method | [`mcp/mcp_dogfood.py:20`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/mcp_dogfood.py#L20) | `def __init__(self, addons_dir)` |
| `close` | method | [`mcp/mcp_dogfood.py:68`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/mcp_dogfood.py#L68) | `def close(self)` |
| `main` | function | [`mcp/mcp_dogfood.py:78`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/mcp_dogfood.py#L78) | `def main()` |
| `request` | method | [`mcp/mcp_dogfood.py:40`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/mcp_dogfood.py#L40) | `def request(self, method, params)` |
| `tool` | method | [`mcp/mcp_dogfood.py:58`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/mcp_dogfood.py#L58) | `def tool(self, name, params)` |
| `AddonError` | class | [`mcp/minios_addons.py:56`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_addons.py#L56) | `class AddonError(Exception)` |
| `AddonState` | class | [`mcp/minios_addons.py:377`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_addons.py#L377) | `class AddonState` |
| `__init__` | method | [`mcp/minios_addons.py:380`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_addons.py#L380) | `def __init__(self, path)` |
| `_clean` | function | [`mcp/minios_addons.py:62`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_addons.py#L62) | `def _clean(s)` |
| `_unquote` | function | [`mcp/minios_addons.py:66`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_addons.py#L66) | `def _unquote(v)` |
| `exit_code_of` | function | [`mcp/minios_addons.py:372`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_addons.py#L372) | `def exit_code_of(text)` |
| `fail` | function | [`mcp/minios_addons.py:85`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_addons.py#L85) | `def fail(lineno, why)` |
| `install_addon` | function | [`mcp/minios_addons.py:401`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_addons.py#L401) | `def install_addon(session, addon, cfg)` |
| `load` | method | [`mcp/minios_addons.py:383`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_addons.py#L383) | `def load(self)` |
| `load_addons_dir` | function | [`mcp/minios_addons.py:323`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_addons.py#L323) | `def load_addons_dir(addons_dir)` |
| `parse_addon_yaml` | function | [`mcp/minios_addons.py:73`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_addons.py#L73) | `def parse_addon_yaml(text)` |
| `save` | method | [`mcp/minios_addons.py:393`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_addons.py#L393) | `def save(self, addons)` |
| `split_for_editor` | function | [`mcp/minios_addons.py:347`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_addons.py#L347) | `def split_for_editor(text)` |
| `validate_addon` | function | [`mcp/minios_addons.py:205`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_addons.py#L205) | `def validate_addon(addon, source)` |
| `validate_addon_path` | function | [`mcp/minios_addons.py:295`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_addons.py#L295) | `def validate_addon_path(path)` |
| `validate_shell_line` | function | [`mcp/minios_addons.py:309`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_addons.py#L309) | `def validate_shell_line(line)` |
| `LogBuffer` | class | [`mcp/minios_mcp.py:146`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_mcp.py#L146) | `class LogBuffer` |
| `MCPServer` | class | [`mcp/minios_mcp.py:731`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_mcp.py#L731) | `class MCPServer` |
| `MiniOSSession` | class | [`mcp/minios_mcp.py:216`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_mcp.py#L216) | `class MiniOSSession` |
| `RPCError` | class | [`mcp/minios_mcp.py:137`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_mcp.py#L137) | `class RPCError(Exception)` |
| `ToolError` | class | [`mcp/minios_mcp.py:131`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_mcp.py#L131) | `class ToolError(Exception)` |
| `__init__` | method | [`mcp/minios_mcp.py:140`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_mcp.py#L140) | `def __init__(self, code, message)` |
| `__init__` | method | [`mcp/minios_mcp.py:149`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_mcp.py#L149) | `def __init__(self, cap)` |
| `__init__` | method | [`mcp/minios_mcp.py:219`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_mcp.py#L219) | `def __init__(self, cfg)` |
| `__init__` | method | [`mcp/minios_mcp.py:734`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_mcp.py#L734) | `def __init__(self, cfg)` |
| `_addon_install` | method | [`mcp/minios_mcp.py:863`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_mcp.py#L863) | `def _addon_install(self, args)` |
| `_addons_list` | method | [`mcp/minios_mcp.py:842`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_mcp.py#L842) | `def _addons_list(self)` |
| `_call` | method | [`mcp/minios_mcp.py:779`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_mcp.py#L779) | `def _call(self, params)` |
| `_cleanup_parts` | method | [`mcp/minios_mcp.py:493`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_mcp.py#L493) | `def _cleanup_parts(self, parts)` |
| `_close_pty` | method | [`mcp/minios_mcp.py:329`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_mcp.py#L329) | `def _close_pty(self)` |
| `_dispatch` | method | [`mcp/minios_mcp.py:796`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_mcp.py#L796) | `def _dispatch(self, name, args)` |
| `_drop_pidfile` | method | [`mcp/minios_mcp.py:278`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_mcp.py#L278) | `def _drop_pidfile(self)` |
| `_find_locked` | method | [`mcp/minios_mcp.py:206`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_mcp.py#L206) | `def _find_locked(self, marker, start)` |
| `_handle` | method | [`mcp/minios_mcp.py:746`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_mcp.py#L746) | `def _handle(self, line)` |
| `_initialize` | method | [`mcp/minios_mcp.py:772`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_mcp.py#L772) | `def _initialize(self, params)` |
| `_read_loop` | method | [`mcp/minios_mcp.py:319`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_mcp.py#L319) | `def _read_loop(self)` |
| `_reap_stale` | method | [`mcp/minios_mcp.py:242`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_mcp.py#L242) | `def _reap_stale(self)` |
| `_reply` | method | [`mcp/minios_mcp.py:884`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_mcp.py#L884) | `def _reply(self, msg)` |
| `_write_editor_line` | method | [`mcp/minios_mcp.py:348`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_mcp.py#L348) | `def _write_editor_line(self, line)` |
| `_write_line` | method | [`mcp/minios_mcp.py:339`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_mcp.py#L339) | `def _write_line(self, line)` |
| `append` | method | [`mcp/minios_mcp.py:155`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_mcp.py#L155) | `def append(self, data)` |
| `boot` | method | [`mcp/minios_mcp.py:284`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_mcp.py#L284) | `def boot(self, timeout_ms)` |
| `booted` | method | [`mcp/minios_mcp.py:230`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_mcp.py#L230) | `def booted(self)` |
| `bytes_from` | method | [`mcp/minios_mcp.py:163`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_mcp.py#L163) | `def bytes_from(self, pos)` |
| `cat` | method | [`mcp/minios_mcp.py:447`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_mcp.py#L447) | `def cat(self, path)` |
| `cat_body` | method | [`mcp/minios_mcp.py:464`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_mcp.py#L464) | `def cat_body(self, path, missing_ok)` |
| `clamp_timeout` | function | [`mcp/minios_mcp.py:89`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_mcp.py#L89) | `def clamp_timeout(ms)` |
| `close` | method | [`mcp/minios_mcp.py:576`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_mcp.py#L576) | `def close(self)` |
| `env_config` | function | [`mcp/minios_mcp.py:71`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_mcp.py#L71) | `def env_config()` |
| `expect` | method | [`mcp/minios_mcp.py:367`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_mcp.py#L367) | `def expect(self, marker, timeout_ms)` |
| `find` | method | [`mcp/minios_mcp.py:175`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_mcp.py#L175) | `def find(self, marker, start)` |
| `main` | function | [`mcp/minios_mcp.py:888`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_mcp.py#L888) | `def main()` |
| `poweroff` | method | [`mcp/minios_mcp.py:537`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_mcp.py#L537) | `def poweroff(self, timeout_ms)` |
| `run` | method | [`mcp/minios_mcp.py:738`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_mcp.py#L738) | `def run(self)` |
| `run_python` | method | [`mcp/minios_mcp.py:453`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_mcp.py#L453) | `def run_python(self, script, args, timeout_ms)` |
| `run_test` | method | [`mcp/minios_mcp.py:391`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_mcp.py#L391) | `def run_test(self, commands, expect, refute, timeout_ms)` |
| `send` | method | [`mcp/minios_mcp.py:356`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_mcp.py#L356) | `def send(self, line, timeout_ms)` |
| `snapshot` | method | [`mcp/minios_mcp.py:381`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_mcp.py#L381) | `def snapshot(self, max_bytes)` |
| `status` | method | [`mcp/minios_mcp.py:233`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_mcp.py#L233) | `def status(self)` |
| `subprocess_launch` | function | [`mcp/minios_mcp.py:580`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_mcp.py#L580) | `def subprocess_launch(cfg, slave_fd)` |
| `terminate` | method | [`mcp/minios_mcp.py:557`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_mcp.py#L557) | `def terminate(self)` |
| `text_from` | method | [`mcp/minios_mcp.py:168`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_mcp.py#L168) | `def text_from(self, pos, end)` |
| `validate_content` | function | [`mcp/minios_mcp.py:118`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_mcp.py#L118) | `def validate_content(text)` |
| `validate_path` | function | [`mcp/minios_mcp.py:102`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_mcp.py#L102) | `def validate_path(name)` |
| `wait_for` | method | [`mcp/minios_mcp.py:179`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_mcp.py#L179) | `def wait_for(self, marker, start, timeout_ms)` |
| `wait_for_any` | method | [`mcp/minios_mcp.py:192`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_mcp.py#L192) | `def wait_for_any(self, markers, start, timeout_ms)` |
| `write` | method | [`mcp/minios_mcp.py:500`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_mcp.py#L500) | `def write(self, path, content)` |
| `run_one` | function | [`mcp/mutate_mcp.sh:116`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/mutate_mcp.sh#L116) | `` |
| `FakeOS` | class | [`mcp/test_minios_mcp.py:642`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L642) | `class FakeOS` |
| `MCPServer` | class | [`mcp/test_minios_mcp.py:58`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L58) | `class MCPServer` |
| `TestAddonBDD` | class | [`mcp/test_minios_mcp.py:844`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L844) | `class TestAddonBDD(_ConsoleBDDBase)` |
| `TestAddonHelpers` | class | [`mcp/test_minios_mcp.py:602`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L602) | `class TestAddonHelpers(TestCase)` |
| `TestAddonInstall` | class | [`mcp/test_minios_mcp.py:708`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L708) | `class TestAddonInstall(TestCase)` |
| `TestAddonYaml` | class | [`mcp/test_minios_mcp.py:480`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L480) | `class TestAddonYaml(TestCase)` |
| `TestLogBuffer` | class | [`mcp/test_minios_mcp.py:254`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L254) | `class TestLogBuffer(TestCase)` |
| `TestMiniOSBDD` | class | [`mcp/test_minios_mcp.py:342`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L342) | `class TestMiniOSBDD(_ConsoleBDDBase)` |
| `TestProtocol` | class | [`mcp/test_minios_mcp.py:141`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L141) | `class TestProtocol(TestCase)` |
| `TestValidation` | class | [`mcp/test_minios_mcp.py:205`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L205) | `class TestValidation(TestCase)` |
| `_ConsoleBDDBase` | class | [`mcp/test_minios_mcp.py:306`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L306) | `class _ConsoleBDDBase(TestCase)` |
| `__init__` | method | [`mcp/test_minios_mcp.py:61`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L61) | `def __init__(self, env_extra)` |
| `__init__` | method | [`mcp/test_minios_mcp.py:645`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L645) | `def __init__(self, exit_codes)` |
| `_cleanup_parts` | method | [`mcp/test_minios_mcp.py:702`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L702) | `def _cleanup_parts(self, parts)` |
| `_read_response` | method | [`mcp/test_minios_mcp.py:96`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L96) | `def _read_response(self)` |
| `_roundtrip` | method | [`mcp/test_minios_mcp.py:102`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L102) | `def _roundtrip(self, msg)` |
| `_toolerror` | class | [`mcp/test_minios_mcp.py:697`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L697) | `class _toolerror(Exception)` |
| `boot` | method | [`mcp/test_minios_mcp.py:655`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L655) | `def boot(self, timeout_ms)` |
| `booted` | method | [`mcp/test_minios_mcp.py:652`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L652) | `def booted(self)` |
| `broken_cat` | function | [`mcp/test_minios_mcp.py:786`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L786) | `def broken_cat(path, missing_ok)` |
| `cat_body` | method | [`mcp/test_minios_mcp.py:690`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L690) | `def cat_body(self, path, missing_ok)` |
| `close` | method | [`mcp/test_minios_mcp.py:120`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L120) | `def close(self)` |
| `guard_server` | method | [`mcp/test_minios_mcp.py:315`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L315) | `def guard_server(cls)` |
| `guarded` | function | [`mcp/test_minios_mcp.py:318`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L318) | `def guarded(name, params)` |
| `have_qemu` | function | [`mcp/test_minios_mcp.py:52`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L52) | `def have_qemu()` |
| `initialize` | method | [`mcp/test_minios_mcp.py:80`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L80) | `def initialize(self)` |
| `load_module` | function | [`mcp/test_minios_mcp.py:29`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L29) | `def load_module()` |
| `make_addon` | method | [`mcp/test_minios_mcp.py:747`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L747) | `def make_addon(self)` |
| `raw` | method | [`mcp/test_minios_mcp.py:91`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L91) | `def raw(self, line)` |
| `request` | method | [`mcp/test_minios_mcp.py:84`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L84) | `def request(self, method, params)` |
| `send` | method | [`mcp/test_minios_mcp.py:666`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L666) | `def send(self, line, timeout_ms)` |
| `setUp` | method | [`mcp/test_minios_mcp.py:336`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L336) | `def setUp(self)` |
| `setUpClass` | method | [`mcp/test_minios_mcp.py:143`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L143) | `def setUpClass(cls)` |
| `setUpClass` | method | [`mcp/test_minios_mcp.py:207`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L207) | `def setUpClass(cls)` |
| `setUpClass` | method | [`mcp/test_minios_mcp.py:256`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L256) | `def setUpClass(cls)` |
| `setUpClass` | method | [`mcp/test_minios_mcp.py:344`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L344) | `def setUpClass(cls)` |
| `setUpClass` | method | [`mcp/test_minios_mcp.py:482`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L482) | `def setUpClass(cls)` |
| `setUpClass` | method | [`mcp/test_minios_mcp.py:604`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L604) | `def setUpClass(cls)` |
| `setUpClass` | method | [`mcp/test_minios_mcp.py:710`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L710) | `def setUpClass(cls)` |
| `setUpClass` | method | [`mcp/test_minios_mcp.py:848`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L848) | `def setUpClass(cls)` |
| `tearDownClass` | method | [`mcp/test_minios_mcp.py:149`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L149) | `def tearDownClass(cls)` |
| `tearDownClass` | method | [`mcp/test_minios_mcp.py:351`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L351) | `def tearDownClass(cls)` |
| `tearDownClass` | method | [`mcp/test_minios_mcp.py:742`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L742) | `def tearDownClass(cls)` |
| `tearDownClass` | method | [`mcp/test_minios_mcp.py:886`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L886) | `def tearDownClass(cls)` |
| `test_addons_list` | method | [`mcp/test_minios_mcp.py:894`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L894) | `def test_addons_list(self)` |
| `test_bad_indent_rejected` | method | [`mcp/test_minios_mcp.py:510`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L510) | `def test_bad_indent_rejected(self)` |
| `test_bad_kind_rejected` | method | [`mcp/test_minios_mcp.py:564`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L564) | `def test_bad_kind_rejected(self)` |
| `test_bounds` | method | [`mcp/test_minios_mcp.py:261`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L261) | `def test_bounds(self)` |
| `test_cat_body_drops_console_framing` | method | [`mcp/test_minios_mcp.py:292`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L292) | `def test_cat_body_drops_console_framing(self)` |
| `test_content_accepts_ascii` | method | [`mcp/test_minios_mcp.py:223`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L223) | `def test_content_accepts_ascii(self)` |
| `test_content_rejects_non_printable` | method | [`mcp/test_minios_mcp.py:226`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L226) | `def test_content_rejects_non_printable(self)` |
| `test_cursor_prevents_stale_match` | method | [`mcp/test_minios_mcp.py:275`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L275) | `def test_cursor_prevents_stale_match(self)` |
| `test_editor_prompt_forms_cover_kernel_markers` | method | [`mcp/test_minios_mcp.py:298`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L298) | `def test_editor_prompt_forms_cover_kernel_markers(self)` |
| `test_exit_code_of` | method | [`mcp/test_minios_mcp.py:629`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L629) | `def test_exit_code_of(self)` |
| `test_find_and_total` | method | [`mcp/test_minios_mcp.py:268`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L268) | `def test_find_and_total(self)` |
| `test_host_kind_accepts_empty_files` | method | [`mcp/test_minios_mcp.py:541`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L541) | `def test_host_kind_accepts_empty_files(self)` |
| `test_host_kind_requires_artifact` | method | [`mcp/test_minios_mcp.py:572`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L572) | `def test_host_kind_requires_artifact(self)` |
| `test_initialize` | method | [`mcp/test_minios_mcp.py:152`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L152) | `def test_initialize(self)` |
| `test_install_build_failure_aborts` | method | [`mcp/test_minios_mcp.py:835`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L835) | `def test_install_build_failure_aborts(self)` |
| `test_install_fixture` | method | [`mcp/test_minios_mcp.py:900`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L900) | `def test_install_fixture(self)` |
| `test_install_mismatch_aborts_and_cleans` | method | [`mcp/test_minios_mcp.py:782`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L782) | `def test_install_mismatch_aborts_and_cleans(self)` |
| `test_install_multi_chunk_reassembly` | method | [`mcp/test_minios_mcp.py:796`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L796) | `def test_install_multi_chunk_reassembly(self)` |
| `test_install_refuses_host_before_touching_session` | method | [`mcp/test_minios_mcp.py:586`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L586) | `def test_install_refuses_host_before_touching_session(self)` |
| `test_install_success` | method | [`mcp/test_minios_mcp.py:769`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L769) | `def test_install_success(self)` |
| `test_install_unknown_addon_fails` | method | [`mcp/test_minios_mcp.py:909`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L909) | `def test_install_unknown_addon_fails(self)` |
| `test_install_verify_failure_aborts` | method | [`mcp/test_minios_mcp.py:828`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L828) | `def test_install_verify_failure_aborts(self)` |
| `test_malformed_json` | method | [`mcp/test_minios_mcp.py:174`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L174) | `def test_malformed_json(self)` |
| `test_parse_valid` | method | [`mcp/test_minios_mcp.py:492`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L492) | `def test_parse_valid(self)` |
| `test_path_accepts_plain_names` | method | [`mcp/test_minios_mcp.py:212`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L212) | `def test_path_accepts_plain_names(self)` |
| `test_path_rejects_long` | method | [`mcp/test_minios_mcp.py:220`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L220) | `def test_path_rejects_long(self)` |
| `test_path_rejects_unsafe` | method | [`mcp/test_minios_mcp.py:216`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L216) | `def test_path_rejects_unsafe(self)` |
| `test_ping` | method | [`mcp/test_minios_mcp.py:166`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L166) | `def test_ping(self)` |
| `test_reference_kind_carries_nothing` | method | [`mcp/test_minios_mcp.py:556`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L556) | `def test_reference_kind_carries_nothing(self)` |
| `test_send_empty_line_rejected` | method | [`mcp/test_minios_mcp.py:189`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L189) | `def test_send_empty_line_rejected(self)` |
| `test_send_not_booted` | method | [`mcp/test_minios_mcp.py:183`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L183) | `def test_send_not_booted(self)` |
| `test_split_for_editor_chunks` | method | [`mcp/test_minios_mcp.py:614`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L614) | `def test_split_for_editor_chunks(self)` |
| `test_split_rejects_long_line` | method | [`mcp/test_minios_mcp.py:621`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L621) | `def test_split_rejects_long_line(self)` |
| `test_split_rejects_non_ascii` | method | [`mcp/test_minios_mcp.py:625`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L625) | `def test_split_rejects_non_ascii(self)` |
| `test_state_roundtrip` | method | [`mcp/test_minios_mcp.py:634`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L634) | `def test_state_roundtrip(self)` |
| `test_t01_boot` | method | [`mcp/test_minios_mcp.py:355`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L355) | `def test_t01_boot(self)` |
| `test_t02_expect` | method | [`mcp/test_minios_mcp.py:365`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L365) | `def test_t02_expect(self)` |
| `test_t03_write_and_cat` | method | [`mcp/test_minios_mcp.py:372`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L372) | `def test_t03_write_and_cat(self)` |
| `test_t04_toolchain_elf` | method | [`mcp/test_minios_mcp.py:382`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L382) | `def test_t04_toolchain_elf(self)` |
| `test_t05_toolchain_cvm` | method | [`mcp/test_minios_mcp.py:394`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L394) | `def test_t05_toolchain_cvm(self)` |
| `test_t06_selfhosted_compiler` | method | [`mcp/test_minios_mcp.py:404`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L404) | `def test_t06_selfhosted_compiler(self)` |
| `test_t07_bin_command_path` | method | [`mcp/test_minios_mcp.py:411`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L411) | `def test_t07_bin_command_path(self)` |
| `test_t08_python_script` | method | [`mcp/test_minios_mcp.py:419`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L419) | `def test_t08_python_script(self)` |
| `test_t09_py_eval` | method | [`mcp/test_minios_mcp.py:426`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L426) | `def test_t09_py_eval(self)` |
| `test_t10_minios_test` | method | [`mcp/test_minios_mcp.py:431`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L431) | `def test_t10_minios_test(self)` |
| `test_t11_poweroff_and_reboot` | method | [`mcp/test_minios_mcp.py:452`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L452) | `def test_t11_poweroff_and_reboot(self)` |
| `test_test_not_booted` | method | [`mcp/test_minios_mcp.py:195`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L195) | `def test_test_not_booted(self)` |
| `test_timeout_clamped` | method | [`mcp/test_minios_mcp.py:230`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L230) | `def test_timeout_clamped(self)` |
| `test_tools_list` | method | [`mcp/test_minios_mcp.py:158`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L158) | `def test_tools_list(self)` |
| `test_unknown_key_rejected` | method | [`mcp/test_minios_mcp.py:506`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L506) | `def test_unknown_key_rejected(self)` |
| `test_unknown_method` | method | [`mcp/test_minios_mcp.py:170`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L170) | `def test_unknown_method(self)` |
| `test_unknown_tool` | method | [`mcp/test_minios_mcp.py:178`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L178) | `def test_unknown_tool(self)` |
| `test_validate_accepts_valid` | method | [`mcp/test_minios_mcp.py:502`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L502) | `def test_validate_accepts_valid(self)` |
| `test_validate_rejects_bad_dst` | method | [`mcp/test_minios_mcp.py:514`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L514) | `def test_validate_rejects_bad_dst(self)` |
| `test_validate_rejects_control_chars` | method | [`mcp/test_minios_mcp.py:531`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L531) | `def test_validate_rejects_control_chars(self)` |
| `test_validate_rejects_empty_files` | method | [`mcp/test_minios_mcp.py:536`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L536) | `def test_validate_rejects_empty_files(self)` |
| `test_validate_rejects_long_build_line` | method | [`mcp/test_minios_mcp.py:523`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L523) | `def test_validate_rejects_long_build_line(self)` |
| `test_validate_rejects_missing_name` | method | [`mcp/test_minios_mcp.py:519`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L519) | `def test_validate_rejects_missing_name(self)` |
| `test_wait_for_any_earliest` | method | [`mcp/test_minios_mcp.py:284`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L284) | `def test_wait_for_any_earliest(self)` |
| `test_write_rejects_line_too_long` | method | [`mcp/test_minios_mcp.py:234`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L234) | `def test_write_rejects_line_too_long(self)` |
| `test_write_rejects_too_many_lines` | method | [`mcp/test_minios_mcp.py:243`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L243) | `def test_write_rejects_too_many_lines(self)` |
| `tool` | method | [`mcp/test_minios_mcp.py:110`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L110) | `def tool(self, name, params)` |
| `write` | method | [`mcp/test_minios_mcp.py:659`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/test_minios_mcp.py#L659) | `def write(self, path, content)` |
| `LNX_AF_INET` | macro | [`net/net.c:1028`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1028) | `#define LNX_AF_INET` |
| `LNX_EAFNOSUPPORT` | macro | [`net/net.c:1081`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1081) | `#define LNX_EAFNOSUPPORT` |
| `LNX_EAGAIN` | macro | [`net/net.c:1072`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1072) | `#define LNX_EAGAIN` |
| `LNX_EALREADY` | macro | [`net/net.c:1086`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1086) | `#define LNX_EALREADY` |
| `LNX_EBADF` | macro | [`net/net.c:1071`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1071) | `#define LNX_EBADF` |
| `LNX_ECONNREFUSED` | macro | [`net/net.c:1085`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1085) | `#define LNX_ECONNREFUSED` |
| `LNX_EDESTADDRREQ` | macro | [`net/net.c:1076`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1076) | `#define LNX_EDESTADDRREQ` |
| `LNX_EFAULT` | macro | [`net/net.c:1073`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1073) | `#define LNX_EFAULT` |
| `LNX_EINPROGRESS` | macro | [`net/net.c:1087`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1087) | `#define LNX_EINPROGRESS` |
| `LNX_EINVAL` | macro | [`net/net.c:1074`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1074) | `#define LNX_EINVAL` |
| `LNX_EISCONN` | macro | [`net/net.c:1082`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1082) | `#define LNX_EISCONN` |
| `LNX_EMSGSIZE` | macro | [`net/net.c:1077`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1077) | `#define LNX_EMSGSIZE` |
| `LNX_ENOPROTOOPT` | macro | [`net/net.c:1078`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1078) | `#define LNX_ENOPROTOOPT` |
| `LNX_ENOTCONN` | macro | [`net/net.c:1083`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1083) | `#define LNX_ENOTCONN` |
| `LNX_ENOTTY` | macro | [`net/net.c:1667`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1667) | `#define LNX_ENOTTY` |
| `LNX_EOPNOTSUPP` | macro | [`net/net.c:1080`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1080) | `#define LNX_EOPNOTSUPP` |
| `LNX_EPIPE` | macro | [`net/net.c:1075`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1075) | `#define LNX_EPIPE` |
| `LNX_EPROTONOSUPPORT` | macro | [`net/net.c:1079`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1079) | `#define LNX_EPROTONOSUPPORT` |
| `LNX_ETIMEDOUT` | macro | [`net/net.c:1084`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1084) | `#define LNX_ETIMEDOUT` |
| `LNX_FD_CLOEXEC` | macro | [`net/net.c:1061`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1061) | `#define LNX_FD_CLOEXEC` |
| `LNX_FIOCLEX` | macro | [`net/net.c:1666`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1666) | `#define LNX_FIOCLEX` |
| `LNX_FIONBIO` | macro | [`net/net.c:1664`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1664) | `#define LNX_FIONBIO` |
| `LNX_FIONCLEX` | macro | [`net/net.c:1665`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1665) | `#define LNX_FIONCLEX` |
| `LNX_FIONREAD` | macro | [`net/net.c:1663`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1663) | `#define LNX_FIONREAD` |
| `LNX_F_GETFD` | macro | [`net/net.c:1062`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1062) | `#define LNX_F_GETFD` |
| `LNX_F_GETFL` | macro | [`net/net.c:1064`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1064) | `#define LNX_F_GETFL` |
| `LNX_F_SETFD` | macro | [`net/net.c:1063`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1063) | `#define LNX_F_SETFD` |
| `LNX_F_SETFL` | macro | [`net/net.c:1065`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1065) | `#define LNX_F_SETFL` |
| `LNX_IPPROTO_IP` | macro | [`net/net.c:1049`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1049) | `#define LNX_IPPROTO_IP` |
| `LNX_IPPROTO_TCP` | macro | [`net/net.c:1034`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1034) | `#define LNX_IPPROTO_TCP` |
| `LNX_IPPROTO_UDP` | macro | [`net/net.c:1035`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1035) | `#define LNX_IPPROTO_UDP` |
| `LNX_IP_MTU_DISCOVER` | macro | [`net/net.c:1052`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1052) | `#define LNX_IP_MTU_DISCOVER` |
| `LNX_IP_RECVERR` | macro | [`net/net.c:1053`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1053) | `#define LNX_IP_RECVERR` |
| `LNX_IP_TOS` | macro | [`net/net.c:1050`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1050) | `#define LNX_IP_TOS` |
| `LNX_IP_TTL` | macro | [`net/net.c:1051`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1051) | `#define LNX_IP_TTL` |
| `LNX_MSG_DONTWAIT` | macro | [`net/net.c:1037`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1037) | `#define LNX_MSG_DONTWAIT` |
| `LNX_MSG_NOSIGNAL` | macro | [`net/net.c:1038`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1038) | `#define LNX_MSG_NOSIGNAL` |
| `LNX_MSG_PEEK` | macro | [`net/net.c:1036`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1036) | `#define LNX_MSG_PEEK` |
| `LNX_O_NONBLOCK` | macro | [`net/net.c:1060`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1060) | `#define LNX_O_NONBLOCK` |
| `LNX_O_RDWR` | macro | [`net/net.c:1059`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1059) | `#define LNX_O_RDWR` |
| `LNX_POLLERR` | macro | [`net/net.c:1068`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1068) | `#define LNX_POLLERR` |
| `LNX_POLLHUP` | macro | [`net/net.c:1069`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1069) | `#define LNX_POLLHUP` |
| `LNX_POLLIN` | macro | [`net/net.c:1066`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1066) | `#define LNX_POLLIN` |
| `LNX_POLLNVAL` | macro | [`net/net.c:1070`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1070) | `#define LNX_POLLNVAL` |
| `LNX_POLLOUT` | macro | [`net/net.c:1067`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1067) | `#define LNX_POLLOUT` |
| `LNX_SOCK_CLOEXEC` | macro | [`net/net.c:1033`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1033) | `#define LNX_SOCK_CLOEXEC` |
| `LNX_SOCK_DGRAM` | macro | [`net/net.c:1030`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1030) | `#define LNX_SOCK_DGRAM` |
| `LNX_SOCK_NONBLOCK` | macro | [`net/net.c:1032`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1032) | `#define LNX_SOCK_NONBLOCK` |
| `LNX_SOCK_STREAM` | macro | [`net/net.c:1029`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1029) | `#define LNX_SOCK_STREAM` |
| `LNX_SOCK_TYPE_MASK` | macro | [`net/net.c:1031`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1031) | `#define LNX_SOCK_TYPE_MASK` |
| `LNX_SOL_SOCKET` | macro | [`net/net.c:1039`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1039) | `#define LNX_SOL_SOCKET` |
| `LNX_SO_ERROR` | macro | [`net/net.c:1042`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1042) | `#define LNX_SO_ERROR` |
| `LNX_SO_KEEPALIVE` | macro | [`net/net.c:1045`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1045) | `#define LNX_SO_KEEPALIVE` |
| `LNX_SO_LINGER` | macro | [`net/net.c:1046`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1046) | `#define LNX_SO_LINGER` |
| `LNX_SO_RCVBUF` | macro | [`net/net.c:1044`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1044) | `#define LNX_SO_RCVBUF` |
| `LNX_SO_RCVTIMEO` | macro | [`net/net.c:1047`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1047) | `#define LNX_SO_RCVTIMEO` |
| `LNX_SO_REUSEADDR` | macro | [`net/net.c:1040`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1040) | `#define LNX_SO_REUSEADDR` |
| `LNX_SO_SNDBUF` | macro | [`net/net.c:1043`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1043) | `#define LNX_SO_SNDBUF` |
| `LNX_SO_SNDTIMEO` | macro | [`net/net.c:1048`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1048) | `#define LNX_SO_SNDTIMEO` |
| `LNX_SO_TYPE` | macro | [`net/net.c:1041`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1041) | `#define LNX_SO_TYPE` |
| `LNX_TCP_KEEPCNT` | macro | [`net/net.c:1058`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1058) | `#define LNX_TCP_KEEPCNT` |
| `LNX_TCP_KEEPIDLE` | macro | [`net/net.c:1056`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1056) | `#define LNX_TCP_KEEPIDLE` |
| `LNX_TCP_KEEPINTVL` | macro | [`net/net.c:1057`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1057) | `#define LNX_TCP_KEEPINTVL` |
| `LNX_TCP_NODELAY` | macro | [`net/net.c:1055`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1055) | `#define LNX_TCP_NODELAY` |
| `NET_IP_DEFAULT_TTL` | macro | [`net/net.c:1054`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1054) | `#define NET_IP_DEFAULT_TTL` |
| `NET_RECV_FLAGS_OK` | macro | [`net/net.c:1089`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1089) | `#define NET_RECV_FLAGS_OK` |
| `NET_SEND_FLAGS_OK` | macro | [`net/net.c:1088`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1088) | `#define NET_SEND_FLAGS_OK` |
| `NET_TCP_CLOSED` | macro | [`net/net.c:400`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L400) | `#define NET_TCP_CLOSED` |
| `NET_TCP_DEAD` | macro | [`net/net.c:404`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L404) | `#define NET_TCP_DEAD` |
| `NET_TCP_ESTABLISHED` | macro | [`net/net.c:402`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L402) | `#define NET_TCP_ESTABLISHED` |
| `NET_TCP_FIN_SENT` | macro | [`net/net.c:403`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L403) | `#define NET_TCP_FIN_SENT` |
| `NET_TCP_LISTEN` | macro | [`net/net.c:405`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L405) | `#define NET_TCP_LISTEN` |
| `NET_TCP_SYN_RCVD` | macro | [`net/net.c:406`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L406) | `#define NET_TCP_SYN_RCVD` |
| `NET_TCP_SYN_SENT` | macro | [`net/net.c:401`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L401) | `#define NET_TCP_SYN_SENT` |
| `net_accept_nb` | function | [`net/net.c:942`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L942) | `int net_accept_nb(int fd)` |
| `net_arp_entry` | struct | [`net/net.c:95`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L95) | `` |
| `net_arp_lookup` | function | [`net/net.c:118`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L118) | `static int net_arp_lookup(const unsigned char *ip, unsigned char *mac_out)` |
| `net_arp_request` | function | [`net/net.c:129`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L129) | `static void net_arp_request(const unsigned char *ip)` |
| `net_arp_resolve` | function | [`net/net.c:147`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L147) | `static int net_arp_resolve(const unsigned char *ip, unsigned char *mac_out)` |
| `net_arp_store` | function | [`net/net.c:103`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L103) | `static void net_arp_store(const unsigned char *ip, const unsigned char *mac)` |
| `net_checksum` | function | [`net/net.c:78`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L78) | `static unsigned short net_checksum(const void *data, unsigned len)` |
| `net_close` | function | [`net/net.c:916`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L916) | `void net_close(int fd)` |
| `net_cmd_dns` | function | [`net/net.c:1842`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1842) | `void net_cmd_dns(const char *host)` |
| `net_cmd_ping` | function | [`net/net.c:1831`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1831) | `void net_cmd_ping(const char *ip_text)` |
| `net_cmd_status` | function | [`net/net.c:1803`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1803) | `void net_cmd_status(void)` |
| `net_connect` | function | [`net/net.c:892`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L892) | `int net_connect(const char *host, unsigned short port)` |
| `net_dns_parse` | function | [`net/net.c:230`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L230) | `static void net_dns_parse(const unsigned char *data, unsigned len)` |
| `net_dns_resolve` | function | [`net/net.c:268`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L268) | `static int net_dns_resolve(const char *host, unsigned char ip_out[4])` |
| `net_dns_state` | struct | [`net/net.c:221`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L221) | `` |
| `net_drv_poll` | function | [`net/net.c:43`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L43) | `static void net_drv_poll(void)` |
| `net_drv_present` | function | [`net/net.c:48`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L48) | `static int net_drv_present(void)` |
| `net_drv_send` | function | [`net/net.c:38`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L38) | `static int net_drv_send(const unsigned char *frame, unsigned len)` |
| `net_fd_udp` | function | [`net/net.c:1096`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1096) | `static int net_fd_udp(long fd)` |
| `net_gather_msg` | function | [`net/net.c:1450`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1450) | `static long net_gather_msg(long msg, unsigned char *kbuf, long cap)` |
| `net_get16` | function | [`net/net.c:69`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L69) | `static unsigned short net_get16(const unsigned char *p)` |
| `net_get32` | function | [`net/net.c:73`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L73) | `static unsigned int net_get32(const unsigned char *p)` |
| `net_get_addrs` | function | [`net/net.c:1825`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1825) | `void net_get_addrs(unsigned char mac_out[NET_ETH_ALEN], unsigned char ip_out[4])` |
| `net_icmp_rx` | function | [`net/net.c:348`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L348) | `static void net_icmp_rx(const unsigned char *ip, unsigned len)` |
| `net_init` | function | [`net/net.c:1863`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1863) | `void net_init(void)` |
| `net_ip_send` | function | [`net/net.c:172`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L172) | `static int net_ip_send(const unsigned char *dip, unsigned char proto,                        cons...` |
| `net_listen` | function | [`net/net.c:927`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L927) | `int net_listen(unsigned short port)` |
| `net_load_sockaddr` | function | [`net/net.c:1185`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1185) | `static long net_load_sockaddr(long addr, long len, unsigned char ip[4], unsigned short *port)` |
| `net_open` | function | [`net/net.c:886`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L886) | `int net_open(void)` |
| `net_parse_ip` | function | [`net/net.c:1778`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1778) | `static int net_parse_ip(const char *text, unsigned char ip[4])` |
| `net_ping` | function | [`net/net.c:377`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L377) | `static int net_ping(const unsigned char ip[4])` |
| `net_put16` | function | [`net/net.c:57`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L57) | `static void net_put16(unsigned char *p, unsigned short v)` |
| `net_put32` | function | [`net/net.c:62`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L62) | `static void net_put32(unsigned char *p, unsigned int v)` |
| `net_put_sockaddr` | function | [`net/net.c:1158`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1158) | `static void net_put_sockaddr(unsigned char *sa, const unsigned char ip[4], unsigned short port)` |
| `net_recv` | function | [`net/net.c:906`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L906) | `int net_recv(int fd, char *buf, int len)` |
| `net_recv_timeout` | function | [`net/net.c:911`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L911) | `int net_recv_timeout(int fd, char *buf, int len, unsigned long timeout_ms)` |
| `net_register_symbols` | function | [`net/net.c:1855`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1855) | `void net_register_symbols(void)` |
| `net_rx_handle_frame` | function | [`net/net.c:822`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L822) | `void net_rx_handle_frame(const unsigned char *frame, unsigned len)` |
| `net_send` | function | [`net/net.c:901`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L901) | `int net_send(int fd, const char *buf, int len)` |
| `net_send_bytes` | function | [`net/net.c:1347`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1347) | `static long net_send_bytes(long fd, const unsigned char *buf, long len,                          ...` |
| `net_sock_alloc` | function | [`net/net.c:469`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L469) | `static struct net_tcp_sock *net_sock_alloc(void)` |
| `net_sock_index` | function | [`net/net.c:484`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L484) | `static int net_sock_index(const struct net_tcp_sock *s)` |
| `net_sock_state` | function | [`net/net.c:976`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L976) | `int net_sock_state(int fd)` |
| `net_socket_revents` | function | [`net/net.c:1707`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1707) | `static unsigned short net_socket_revents(long fd)` |
| `net_store_sockaddr` | function | [`net/net.c:1168`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1168) | `static long net_store_sockaddr(long addr, long lenp, const unsigned char ip[4],                  ...` |
| `net_sys_accept` | function | [`net/net.c:1329`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1329) | `long net_sys_accept(long fd, long sockaddr, long addrlen)` |
| `net_sys_bind` | function | [`net/net.c:1296`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1296) | `long net_sys_bind(long fd, long sockaddr, long addrlen)` |
| `net_sys_close` | function | [`net/net.c:1523`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1523) | `long net_sys_close(long fd)` |
| `net_sys_connect` | function | [`net/net.c:1249`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1249) | `long net_sys_connect(long fd, long sockaddr, long addrlen)` |
| `net_sys_dns` | function | [`net/net.c:1767`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1767) | `long net_sys_dns(long host)` |
| `net_sys_fcntl` | function | [`net/net.c:1643`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1643) | `long net_sys_fcntl(long fd, long cmd, long arg)` |
| `net_sys_getpeername` | function | [`net/net.c:1625`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1625) | `long net_sys_getpeername(long fd, long addr, long lenp)` |
| `net_sys_getsockname` | function | [`net/net.c:1616`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1616) | `long net_sys_getsockname(long fd, long addr, long lenp)` |
| `net_sys_getsockopt` | function | [`net/net.c:1569`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1569) | `long net_sys_getsockopt(long fd, long level, long name, long val, long lenp)` |
| `net_sys_ioctl` | function | [`net/net.c:1674`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1674) | `long net_sys_ioctl(long fd, long req, long arg)` |
| `net_sys_is_socket` | function | [`net/net.c:1102`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1102) | `int net_sys_is_socket(long fd)` |
| `net_sys_listen` | function | [`net/net.c:1318`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1318) | `long net_sys_listen(long fd, long backlog)` |
| `net_sys_poll` | function | [`net/net.c:1727`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1727) | `long net_sys_poll(long fds, long nfds, long timeout_ms)` |
| `net_sys_recvfrom` | function | [`net/net.c:1390`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1390) | `long net_sys_recvfrom(long fd, long buf, long len, long flags, long from, long fromlen)` |
| `net_sys_sendmmsg` | function | [`net/net.c:1498`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1498) | `long net_sys_sendmmsg(long fd, long vec, long vlen, long flags)` |
| `net_sys_sendmsg` | function | [`net/net.c:1470`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1470) | `long net_sys_sendmsg(long fd, long msg, long flags)` |
| `net_sys_sendto` | function | [`net/net.c:1375`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1375) | `long net_sys_sendto(long fd, long buf, long len, long flags, long to, long tolen)` |
| `net_sys_setsockopt` | function | [`net/net.c:1534`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1534) | `long net_sys_setsockopt(long fd, long level, long name, long val, long len)` |
| `net_sys_shutdown` | function | [`net/net.c:1514`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1514) | `long net_sys_shutdown(long fd, long how)` |
| `net_sys_socket` | function | [`net/net.c:1222`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1222) | `long net_sys_socket(long a1, long a2, long a3)` |
| `net_tcp_checksum` | function | [`net/net.c:493`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L493) | `static unsigned short net_tcp_checksum(const unsigned char *src, const unsigned char *dst,       ...` |
| `net_tcp_close` | function | [`net/net.c:802`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L802) | `static void net_tcp_close(struct net_tcp_sock *s)` |
| `net_tcp_connect_into` | function | [`net/net.c:711`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L711) | `static int net_tcp_connect_into(struct net_tcp_sock *s, const unsigned char ip[4],               ...` |
| `net_tcp_passive_open` | function | [`net/net.c:687`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L687) | `static int net_tcp_passive_open(struct net_tcp_sock *ls,         const unsigned char peer[4], uns...` |
| `net_tcp_recv` | function | [`net/net.c:764`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L764) | `static int net_tcp_recv(struct net_tcp_sock *s, char *buf, int len)` |
| `net_tcp_rx` | function | [`net/net.c:559`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L559) | `static void net_tcp_rx(const unsigned char *ip, unsigned len)` |
| `net_tcp_send` | function | [`net/net.c:738`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L738) | `static int net_tcp_send(struct net_tcp_sock *s, const char *buf, int len)` |
| `net_tcp_sock` | struct | [`net/net.c:408`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L408) | `` |
| `net_tcp_xmit` | function | [`net/net.c:525`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L525) | `static int net_tcp_xmit(struct net_tcp_sock *s, unsigned flags,                         const uns...` |
| `net_udp_alloc` | function | [`net/net.c:1106`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1106) | `static struct net_udp_sock *net_udp_alloc(void)` |
| `net_udp_checksum_ok` | function | [`net/net.c:509`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L509) | `static int net_udp_checksum_ok(const unsigned char *src, const unsigned char *dst,               ...` |
| `net_udp_deliver` | function | [`net/net.c:1136`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1136) | `static int net_udp_deliver(const unsigned char sip[4], unsigned short sport,                     ...` |
| `net_udp_dgram` | struct | [`net/net.c:437`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L437) | `` |
| `net_udp_ephemeral` | function | [`net/net.c:1120`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L1120) | `static unsigned short net_udp_ephemeral(void)` |
| `net_udp_send` | function | [`net/net.c:208`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L208) | `static int net_udp_send(const unsigned char *dip, unsigned short sport,                         u...` |
| `net_udp_send` | function | [`net/net.c:329`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L329) | `net_udp_send((const unsigned char[])` |
| `net_udp_sock` | struct | [`net/net.c:445`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L445) | `` |
| `polling` | function | [`net/net.c:959`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c#L959) | `* without polling (the peer's ACK arrives through the driver poll). */ int net_accept(int fd, uns...` |
| `RTL_MIN_FRAME` | macro | [`net/rtl8139.c:99`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/rtl8139.c#L99) | `#define RTL_MIN_FRAME` |
| `RTL_REG_9346CR` | macro | [`net/rtl8139.c:52`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/rtl8139.c#L52) | `#define RTL_REG_9346CR` |
| `RTL_REG_CAPR` | macro | [`net/rtl8139.c:50`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/rtl8139.c#L50) | `#define RTL_REG_CAPR` |
| `RTL_REG_CBR` | macro | [`net/rtl8139.c:51`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/rtl8139.c#L51) | `#define RTL_REG_CBR` |
| `RTL_REG_CONFIG1` | macro | [`net/rtl8139.c:53`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/rtl8139.c#L53) | `#define RTL_REG_CONFIG1` |
| `RTL_REG_CR` | macro | [`net/rtl8139.c:46`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/rtl8139.c#L46) | `#define RTL_REG_CR` |

Next: [SYMBOLS_p13.md](Agent-SYMBOLS_p13)
