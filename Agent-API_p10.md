# API (page 10 of 19)
Previous: [API_p9.md](Agent-API_p9)

## progs/doomgeneric/dummy.c
Depends on: [`progs/doomgeneric/doomtype.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/doomtype.h)
- `I_InitTimidityConfig` (function) [`progs/doomgeneric/dummy.c:43`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/dummy.c#L43) `void I_InitTimidityConfig(void)`

## progs/doomgeneric/f_finale.c
Depends on: [`progs/doomgeneric/d_main.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/d_main.h), [`progs/doomgeneric/deh_main.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/deh_main.h), [`progs/doomgeneric/doomstat.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/doomstat.h), [`progs/doomgeneric/dstrings.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/dstrings.h), [`progs/doomgeneric/hu_stuff.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/hu_stuff.h), [`progs/doomgeneric/i_swap.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_swap.h), [`progs/doomgeneric/i_system.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_system.h), [`progs/doomgeneric/r_state.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/r_state.h), [`progs/doomgeneric/s_sound.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/s_sound.h), [`progs/doomgeneric/sounds.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/sounds.h), [`progs/doomgeneric/v_video.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/v_video.h), [`progs/doomgeneric/w_wad.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/w_wad.h), [`progs/doomgeneric/z_zone.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/z_zone.h)
- `F_StartFinale` (function) [`progs/doomgeneric/f_finale.c:108`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/f_finale.c#L108) `void F_StartFinale (void)` -- F_StartFinale
- `F_Responder` (function) [`progs/doomgeneric/f_finale.c:160`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/f_finale.c#L160) `boolean F_Responder (event_t *event)`
- `F_Ticker` (function) [`progs/doomgeneric/f_finale.c:172`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/f_finale.c#L172) `void F_Ticker (void)` -- F_Ticker
- `F_TextWrite` (function) [`progs/doomgeneric/f_finale.c:227`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/f_finale.c#L227) `void F_TextWrite (void)`
- `F_StartCast` (function) [`progs/doomgeneric/f_finale.c:340`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/f_finale.c#L340) `void F_StartCast (void)` -- F_StartCast
- `F_CastTicker` (function) [`progs/doomgeneric/f_finale.c:358`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/f_finale.c#L358) `void F_CastTicker (void)` -- F_CastTicker
- `F_CastResponder` (function) [`progs/doomgeneric/f_finale.c:465`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/f_finale.c#L465) `boolean F_CastResponder (event_t* ev)`
- `F_CastPrint` (function) [`progs/doomgeneric/f_finale.c:486`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/f_finale.c#L486) `void F_CastPrint (char* text)`
- `F_CastDrawer` (function) [`progs/doomgeneric/f_finale.c:541`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/f_finale.c#L541) `void F_CastDrawer (void)`
- `F_DrawPatchCol` (function) [`progs/doomgeneric/f_finale.c:572`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/f_finale.c#L572) `void
F_DrawPatchCol
( int		x,
  patch_t*	patch,
  int		col )`
- `F_BunnyScroll` (function) [`progs/doomgeneric/f_finale.c:606`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/f_finale.c#L606) `void F_BunnyScroll (void)` -- F_BunnyScroll
- `F_ArtScreenDrawer` (function) [`progs/doomgeneric/f_finale.c:661`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/f_finale.c#L661) `static void F_ArtScreenDrawer(void)`
- `F_Drawer` (function) [`progs/doomgeneric/f_finale.c:702`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/f_finale.c#L702) `void F_Drawer (void)` -- F_Drawer

## progs/doomgeneric/f_finale.h
Depends on: [`progs/doomgeneric/d_event.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/d_event.h), [`progs/doomgeneric/doomtype.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/doomtype.h)
Imported by: [`progs/doomgeneric/d_main.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/d_main.c), [`progs/doomgeneric/g_game.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/g_game.c)
- `F_Ticker` (function) [`progs/doomgeneric/f_finale.h:34`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/f_finale.h#L34) `void F_Ticker (void);` -- Called by main loop.
- `F_Drawer` (function) [`progs/doomgeneric/f_finale.h:37`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/f_finale.h#L37) `void F_Drawer (void);` -- Called by main loop.
- `F_StartFinale` (function) [`progs/doomgeneric/f_finale.h:40`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/f_finale.h#L40) `void F_StartFinale (void);`

## progs/doomgeneric/f_wipe.c
Depends on: [`kernel/string.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/kernel/string.c), [`progs/doomgeneric/doomtype.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/doomtype.h), [`progs/doomgeneric/f_wipe.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/f_wipe.h), [`progs/doomgeneric/i_video.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_video.h), [`progs/doomgeneric/m_random.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/m_random.h), [`progs/doomgeneric/v_video.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/v_video.h), [`progs/doomgeneric/z_zone.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/z_zone.h)
- `wipe_shittyColMajorXform` (function) [`progs/doomgeneric/f_wipe.c:43`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/f_wipe.c#L43) `void
wipe_shittyColMajorXform
( short*	array,
  int		width,
  int		height )`
- `wipe_initColorXForm` (function) [`progs/doomgeneric/f_wipe.c:65`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/f_wipe.c#L65) `int
wipe_initColorXForm
( int	width,
  int	height,
  int	ticks )`
- `wipe_doColorXForm` (function) [`progs/doomgeneric/f_wipe.c:75`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/f_wipe.c#L75) `int
wipe_doColorXForm
( int	width,
  int	height,
  int	ticks )`
- `wipe_exitColorXForm` (function) [`progs/doomgeneric/f_wipe.c:121`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/f_wipe.c#L121) `int
wipe_exitColorXForm
( int	width,
  int	height,
  int	ticks )`
- `wipe_initMelt` (function) [`progs/doomgeneric/f_wipe.c:133`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/f_wipe.c#L133) `int
wipe_initMelt
( int	width,
  int	height,
  int	ticks )`
- `wipe_doMelt` (function) [`progs/doomgeneric/f_wipe.c:164`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/f_wipe.c#L164) `int
wipe_doMelt
( int	width,
  int	height,
  int	ticks )`
- `wipe_exitMelt` (function) [`progs/doomgeneric/f_wipe.c:219`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/f_wipe.c#L219) `int
wipe_exitMelt
( int	width,
  int	height,
  int	ticks )`
- `wipe_StartScreen` (function) [`progs/doomgeneric/f_wipe.c:231`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/f_wipe.c#L231) `int
wipe_StartScreen
( int	x,
  int	y,
  int	width,
  int	height )`
- `wipe_EndScreen` (function) [`progs/doomgeneric/f_wipe.c:243`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/f_wipe.c#L243) `int
wipe_EndScreen
( int	x,
  int	y,
  int	width,
  int	height )`
- `wipe_ScreenWipe` (function) [`progs/doomgeneric/f_wipe.c:256`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/f_wipe.c#L256) `int
wipe_ScreenWipe
( int	wipeno,
  int	x,
  int	y,
  int	width,
  int	height,
  int	ticks )`

## progs/doomgeneric/f_wipe.h
Imported by: [`progs/doomgeneric/d_main.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/d_main.c), [`progs/doomgeneric/f_wipe.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/f_wipe.c)
- `wipe_StartScreen` (function) [`progs/doomgeneric/f_wipe.h:39`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/f_wipe.h#L39) `int wipe_StartScreen ( int x, int y, int width, int height );`
- `wipe_EndScreen` (function) [`progs/doomgeneric/f_wipe.h:47`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/f_wipe.h#L47) `int wipe_EndScreen ( int x, int y, int width, int height );`
- `wipe_ScreenWipe` (function) [`progs/doomgeneric/f_wipe.h:55`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/f_wipe.h#L55) `int wipe_ScreenWipe ( int wipeno, int x, int y, int width, int height, int ticks );`

## progs/doomgeneric/g_game.c
Depends on: [`kernel/string.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/kernel/string.c), [`progs/doomgeneric/am_map.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/am_map.h), [`progs/doomgeneric/d_main.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/d_main.h), [`progs/doomgeneric/deh_main.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/deh_main.h), [`progs/doomgeneric/deh_misc.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/deh_misc.h), [`progs/doomgeneric/doomdef.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/doomdef.h), [`progs/doomgeneric/doomkeys.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/doomkeys.h), [`progs/doomgeneric/doomstat.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/doomstat.h), [`progs/doomgeneric/dstrings.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/dstrings.h), [`progs/doomgeneric/f_finale.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/f_finale.h), [`progs/doomgeneric/g_game.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/g_game.h), [`progs/doomgeneric/hu_stuff.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/hu_stuff.h), [`progs/doomgeneric/i_system.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_system.h), [`progs/doomgeneric/i_timer.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_timer.h), [`progs/doomgeneric/i_video.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_video.h), [`progs/doomgeneric/m_argv.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/m_argv.h), [`progs/doomgeneric/m_controls.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/m_controls.h), [`progs/doomgeneric/m_menu.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/m_menu.h), [`progs/doomgeneric/m_misc.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/m_misc.h), [`progs/doomgeneric/m_random.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/m_random.h), [`progs/doomgeneric/p_local.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_local.h), [`progs/doomgeneric/p_saveg.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_saveg.h), [`progs/doomgeneric/p_setup.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_setup.h), [`progs/doomgeneric/p_tick.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_tick.h), [`progs/doomgeneric/r_data.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/r_data.h), [`progs/doomgeneric/r_sky.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/r_sky.h), [`progs/doomgeneric/s_sound.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/s_sound.h), [`progs/doomgeneric/sounds.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/sounds.h), [`progs/doomgeneric/st_stuff.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/st_stuff.h), [`progs/doomgeneric/statdump.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/statdump.h), [`progs/doomgeneric/v_video.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/v_video.h), [`progs/doomgeneric/w_wad.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/w_wad.h), [`progs/doomgeneric/wi_stuff.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/wi_stuff.h), [`progs/doomgeneric/z_zone.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/z_zone.h)
- `G_DoVictory` (function) [`progs/doomgeneric/g_game.c:88`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/g_game.c#L88) `void G_DoVictory (void);`
- `G_CmdChecksum` (function) [`progs/doomgeneric/g_game.c:233`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/g_game.c#L233) `int G_CmdChecksum (ticcmd_t* cmd)`
- `WeaponSelectable` (function) [`progs/doomgeneric/g_game.c:244`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/g_game.c#L244) `static boolean WeaponSelectable(weapontype_t weapon)`
- `G_NextWeapon` (function) [`progs/doomgeneric/g_game.c:281`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/g_game.c#L281) `static int G_NextWeapon(int direction)`
- `G_BuildTiccmd` (function) [`progs/doomgeneric/g_game.c:322`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/g_game.c#L322) `void G_BuildTiccmd (ticcmd_t* cmd, int maketic)` -- G_BuildTiccmd Builds a ticcmd from all of the available inputs or reads it from the demo buffer.
- `G_DoLoadLevel` (function) [`progs/doomgeneric/g_game.c:603`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/g_game.c#L603) `void G_DoLoadLevel (void)` -- G_DoLoadLevel
- `SetJoyButtons` (function) [`progs/doomgeneric/g_game.c:675`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/g_game.c#L675) `static void SetJoyButtons(unsigned int buttons_mask)`
- `SetMouseButtons` (function) [`progs/doomgeneric/g_game.c:703`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/g_game.c#L703) `static void SetMouseButtons(unsigned int buttons_mask)`
- `G_Responder` (function) [`progs/doomgeneric/g_game.c:733`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/g_game.c#L733) `boolean G_Responder (event_t* ev)` -- G_Responder Get info needed to make ticcmd_ts for the players.
- `G_Ticker` (function) [`progs/doomgeneric/g_game.c:854`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/g_game.c#L854) `void G_Ticker (void)` -- G_Ticker Make ticcmd_ts for the players.
- `G_InitPlayer` (function) [`progs/doomgeneric/g_game.c:1039`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/g_game.c#L1039) `void G_InitPlayer (int player)` -- G_InitPlayer Called at the start.
- `G_PlayerFinishLevel` (function) [`progs/doomgeneric/g_game.c:1051`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/g_game.c#L1051) `void G_PlayerFinishLevel (int player)` -- G_PlayerFinishLevel Can when a player completes a level.
- `G_PlayerReborn` (function) [`progs/doomgeneric/g_game.c:1072`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/g_game.c#L1072) `void G_PlayerReborn (int player)` -- G_PlayerReborn Called after a player dies almost everything is cleared and initialized
- `P_SpawnPlayer` (function) [`progs/doomgeneric/g_game.c:1113`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/g_game.c#L1113) `void P_SpawnPlayer (mapthing_t* mthing);` -- G_CheckSpot Returns false if the player cannot be respawned at the given mapthing_t spot because something is...
- `G_CheckSpot` (function) [`progs/doomgeneric/g_game.c:1116`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/g_game.c#L1116) `boolean
G_CheckSpot
( int		playernum,
  mapthing_t*	mthing )`
- `G_DeathMatchSpawnPlayer` (function) [`progs/doomgeneric/g_game.c:1223`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/g_game.c#L1223) `void G_DeathMatchSpawnPlayer (int playernum)` -- G_DeathMatchSpawnPlayer Spawns a player at one of the random death match spots called at level load and each death
- `G_DoReborn` (function) [`progs/doomgeneric/g_game.c:1250`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/g_game.c#L1250) `void G_DoReborn (int playernum)` -- G_DoReborn
- `G_ScreenShot` (function) [`progs/doomgeneric/g_game.c:1296`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/g_game.c#L1296) `void G_ScreenShot (void)`
- `G_ExitLevel` (function) [`progs/doomgeneric/g_game.c:1328`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/g_game.c#L1328) `void G_ExitLevel (void)`
- `G_SecretExitLevel` (function) [`progs/doomgeneric/g_game.c:1335`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/g_game.c#L1335) `void G_SecretExitLevel (void)` -- Here's for the german edition.
- `G_DoCompleted` (function) [`progs/doomgeneric/g_game.c:1346`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/g_game.c#L1346) `void G_DoCompleted (void)`
- `G_WorldDone` (function) [`progs/doomgeneric/g_game.c:1494`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/g_game.c#L1494) `void G_WorldDone (void)` -- G_WorldDone
- `G_DoWorldDone` (function) [`progs/doomgeneric/g_game.c:1519`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/g_game.c#L1519) `void G_DoWorldDone (void)`
- `R_ExecuteSetViewSize` (function) [`progs/doomgeneric/g_game.c:1535`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/g_game.c#L1535) `void R_ExecuteSetViewSize (void);`
- `G_LoadGame` (function) [`progs/doomgeneric/g_game.c:1539`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/g_game.c#L1539) `void G_LoadGame (char* name)`
- `G_DoLoadGame` (function) [`progs/doomgeneric/g_game.c:1548`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/g_game.c#L1548) `void G_DoLoadGame (void)`
- `G_SaveGame` (function) [`progs/doomgeneric/g_game.c:1601`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/g_game.c#L1601) `void
G_SaveGame
( int	slot,
  char*	description )`
- `G_DoSaveGame` (function) [`progs/doomgeneric/g_game.c:1610`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/g_game.c#L1610) `void G_DoSaveGame (void)`
- `G_DeferedInitNew` (function) [`progs/doomgeneric/g_game.c:1698`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/g_game.c#L1698) `void
G_DeferedInitNew
( skill_t	skill,
  int		episode,
  int		map)`
- `G_DoNewGame` (function) [`progs/doomgeneric/g_game.c:1710`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/g_game.c#L1710) `void G_DoNewGame (void)`
- `G_InitNew` (function) [`progs/doomgeneric/g_game.c:1727`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/g_game.c#L1727) `void
G_InitNew
( skill_t	skill,
  int		episode,
  int		map )`
- `G_ReadDemoTiccmd` (function) [`progs/doomgeneric/g_game.c:1898`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/g_game.c#L1898) `void G_ReadDemoTiccmd (ticcmd_t* cmd)`
- `IncreaseDemoBuffer` (function) [`progs/doomgeneric/g_game.c:1926`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/g_game.c#L1926) `static void IncreaseDemoBuffer(void)`
- `G_WriteDemoTiccmd` (function) [`progs/doomgeneric/g_game.c:1956`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/g_game.c#L1956) `void G_WriteDemoTiccmd (ticcmd_t* cmd)`
- `G_RecordDemo` (function) [`progs/doomgeneric/g_game.c:2010`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/g_game.c#L2010) `void G_RecordDemo (char *name)` -- G_RecordDemo
- `G_VanillaVersionCode` (function) [`progs/doomgeneric/g_game.c:2040`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/g_game.c#L2040) `int G_VanillaVersionCode(void)` -- Get the demo version code appropriate for the version set in gameversion.
- `G_BeginRecording` (function) [`progs/doomgeneric/g_game.c:2058`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/g_game.c#L2058) `void G_BeginRecording (void)`
- `G_DeferedPlayDemo` (function) [`progs/doomgeneric/g_game.c:2107`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/g_game.c#L2107) `void G_DeferedPlayDemo (char* name)`
- `DemoVersionDescription` (function) [`progs/doomgeneric/g_game.c:2115`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/g_game.c#L2115) `static char *DemoVersionDescription(int version)`
- `G_DoPlayDemo` (function) [`progs/doomgeneric/g_game.c:2152`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/g_game.c#L2152) `void G_DoPlayDemo (void)`
- `G_TimeDemo` (function) [`progs/doomgeneric/g_game.c:2215`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/g_game.c#L2215) `void G_TimeDemo (char* name)` -- G_TimeDemo
- `G_CheckDemoStatus` (function) [`progs/doomgeneric/g_game.c:2243`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/g_game.c#L2243) `boolean G_CheckDemoStatus (void)`

## progs/doomgeneric/g_game.h
Depends on: [`progs/doomgeneric/d_event.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/d_event.h), [`progs/doomgeneric/d_ticcmd.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/d_ticcmd.h), [`progs/doomgeneric/doomdef.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/doomdef.h)
Imported by: [`progs/doomgeneric/d_main.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/d_main.c), [`progs/doomgeneric/d_net.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/d_net.c), [`progs/doomgeneric/g_game.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/g_game.c), [`progs/doomgeneric/m_menu.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/m_menu.c), [`progs/doomgeneric/p_enemy.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_enemy.c), [`progs/doomgeneric/p_saveg.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_saveg.c), [`progs/doomgeneric/p_setup.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_setup.c), [`progs/doomgeneric/p_spec.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_spec.c), [`progs/doomgeneric/p_switch.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_switch.c), [`progs/doomgeneric/st_stuff.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/st_stuff.c), [`progs/doomgeneric/wi_stuff.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/wi_stuff.c)
- `G_DeathMatchSpawnPlayer` (function) [`progs/doomgeneric/g_game.h:31`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/g_game.h#L31) `void G_DeathMatchSpawnPlayer (int playernum);` -- GAME
- `G_InitNew` (function) [`progs/doomgeneric/g_game.h:33`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/g_game.h#L33) `void G_InitNew (skill_t skill, int episode, int map);`
- `G_DeferedInitNew` (function) [`progs/doomgeneric/g_game.h:38`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/g_game.h#L38) `void G_DeferedInitNew (skill_t skill, int episode, int map);` -- Can be called by the startup code or M_Responder.
- `G_DeferedPlayDemo` (function) [`progs/doomgeneric/g_game.h:40`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/g_game.h#L40) `void G_DeferedPlayDemo (char* demo);`
- `G_LoadGame` (function) [`progs/doomgeneric/g_game.h:44`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/g_game.h#L44) `void G_LoadGame (char* name);` -- Can be called by the startup code or M_Responder, calls P_SetupLevel or W_EnterWorld.
- `G_DoLoadGame` (function) [`progs/doomgeneric/g_game.h:46`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/g_game.h#L46) `void G_DoLoadGame (void);`
- `G_SaveGame` (function) [`progs/doomgeneric/g_game.h:49`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/g_game.h#L49) `void G_SaveGame (int slot, char* description);` -- Called by M_Responder.
- `G_RecordDemo` (function) [`progs/doomgeneric/g_game.h:52`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/g_game.h#L52) `void G_RecordDemo (char* name);` -- Only called by startup code.
- `G_BeginRecording` (function) [`progs/doomgeneric/g_game.h:54`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/g_game.h#L54) `void G_BeginRecording (void);`
- `G_PlayDemo` (function) [`progs/doomgeneric/g_game.h:56`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/g_game.h#L56) `void G_PlayDemo (char* name);`
- `G_TimeDemo` (function) [`progs/doomgeneric/g_game.h:57`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/g_game.h#L57) `void G_TimeDemo (char* name);`
- `G_ExitLevel` (function) [`progs/doomgeneric/g_game.h:60`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/g_game.h#L60) `void G_ExitLevel (void);`
- `G_SecretExitLevel` (function) [`progs/doomgeneric/g_game.h:61`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/g_game.h#L61) `void G_SecretExitLevel (void);`
- `G_WorldDone` (function) [`progs/doomgeneric/g_game.h:63`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/g_game.h#L63) `void G_WorldDone (void);`
- `G_BuildTiccmd` (function) [`progs/doomgeneric/g_game.h:67`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/g_game.h#L67) `void G_BuildTiccmd (ticcmd_t *cmd, int maketic);`
- `G_Ticker` (function) [`progs/doomgeneric/g_game.h:69`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/g_game.h#L69) `void G_Ticker (void);`
- `G_ScreenShot` (function) [`progs/doomgeneric/g_game.h:72`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/g_game.h#L72) `void G_ScreenShot (void);`
- `G_DrawMouseSpeedBox` (function) [`progs/doomgeneric/g_game.h:74`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/g_game.h#L74) `void G_DrawMouseSpeedBox(void);`
- `G_VanillaVersionCode` (function) [`progs/doomgeneric/g_game.h:75`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/g_game.h#L75) `int G_VanillaVersionCode(void);`

## progs/doomgeneric/gusconf.c
Depends on: [`kernel/string.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/kernel/string.c), [`progs/doomgeneric/w_wad.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/w_wad.h), [`progs/doomgeneric/z_zone.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/z_zone.h)
- `MappingIndex` (function) [`progs/doomgeneric/gusconf.c:43`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/gusconf.c#L43) `static unsigned int MappingIndex(void)`
- `SplitLine` (function) [`progs/doomgeneric/gusconf.c:61`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/gusconf.c#L61) `static int SplitLine(char *line, char **fields, unsigned int max_fields)`
- `ParseLine` (function) [`progs/doomgeneric/gusconf.c:108`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/gusconf.c#L108) `static void ParseLine(gus_config_t *config, char *line)`
- `ParseDMXConfig` (function) [`progs/doomgeneric/gusconf.c:129`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/gusconf.c#L129) `static void ParseDMXConfig(char *dmxconf, gus_config_t *config)`
- `FreeDMXConfig` (function) [`progs/doomgeneric/gusconf.c:165`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/gusconf.c#L165) `static void FreeDMXConfig(gus_config_t *config)`
- `ReadDMXConfig` (function) [`progs/doomgeneric/gusconf.c:175`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/gusconf.c#L175) `static char *ReadDMXConfig(void)`
- `WriteTimidityConfig` (function) [`progs/doomgeneric/gusconf.c:197`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/gusconf.c#L197) `static boolean WriteTimidityConfig(char *path, gus_config_t *config)`
- `GUS_WriteConfig` (function) [`progs/doomgeneric/gusconf.c:244`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/gusconf.c#L244) `boolean GUS_WriteConfig(char *path)`

## progs/doomgeneric/hu_lib.c
Depends on: [`progs/doomgeneric/doomdef.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/doomdef.h), [`progs/doomgeneric/doomkeys.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/doomkeys.h), [`progs/doomgeneric/hu_lib.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/hu_lib.h), [`progs/doomgeneric/i_swap.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_swap.h), [`progs/doomgeneric/r_draw.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/r_draw.h), [`progs/doomgeneric/r_local.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/r_local.h), [`progs/doomgeneric/v_video.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/v_video.h)
- `HUlib_init` (function) [`progs/doomgeneric/hu_lib.c:36`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/hu_lib.c#L36) `void HUlib_init(void)`
- `HUlib_clearTextLine` (function) [`progs/doomgeneric/hu_lib.c:40`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/hu_lib.c#L40) `void HUlib_clearTextLine(hu_textline_t* t)`
- `HUlib_initTextLine` (function) [`progs/doomgeneric/hu_lib.c:48`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/hu_lib.c#L48) `void
HUlib_initTextLine
( hu_textline_t*	t,
  int			x,
  int			y,
  patch_t**		f,
  int			sc )`
- `HUlib_addCharToTextLine` (function) [`progs/doomgeneric/hu_lib.c:63`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/hu_lib.c#L63) `boolean
HUlib_addCharToTextLine
( hu_textline_t*	t,
  char			ch )`
- `HUlib_delCharFromTextLine` (function) [`progs/doomgeneric/hu_lib.c:80`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/hu_lib.c#L80) `boolean HUlib_delCharFromTextLine(hu_textline_t* t)`
- `HUlib_drawTextLine` (function) [`progs/doomgeneric/hu_lib.c:94`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/hu_lib.c#L94) `void
HUlib_drawTextLine
( hu_textline_t*	l,
  boolean		drawcursor )`
- `HUlib_eraseTextLine` (function) [`progs/doomgeneric/hu_lib.c:137`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/hu_lib.c#L137) `void HUlib_eraseTextLine(hu_textline_t* l)` -- sorta called by HU_Erase and just better darn get things straight
- `HUlib_initSText` (function) [`progs/doomgeneric/hu_lib.c:169`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/hu_lib.c#L169) `void
HUlib_initSText
( hu_stext_t*	s,
  int		x,
  int		y,
  int		h,
  patch_t**	font,
  int		star...`
- `HUlib_addLineToSText` (function) [`progs/doomgeneric/hu_lib.c:192`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/hu_lib.c#L192) `void HUlib_addLineToSText(hu_stext_t* s)`
- `HUlib_addMessageToSText` (function) [`progs/doomgeneric/hu_lib.c:209`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/hu_lib.c#L209) `void
HUlib_addMessageToSText
( hu_stext_t*	s,
  char*		prefix,
  char*		msg )`
- `HUlib_drawSText` (function) [`progs/doomgeneric/hu_lib.c:223`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/hu_lib.c#L223) `void HUlib_drawSText(hu_stext_t* s)`
- `HUlib_eraseSText` (function) [`progs/doomgeneric/hu_lib.c:246`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/hu_lib.c#L246) `void HUlib_eraseSText(hu_stext_t* s)`
- `HUlib_initIText` (function) [`progs/doomgeneric/hu_lib.c:262`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/hu_lib.c#L262) `void
HUlib_initIText
( hu_itext_t*	it,
  int		x,
  int		y,
  patch_t**	font,
  int		startchar,
  ...`
- `HUlib_delCharFromIText` (function) [`progs/doomgeneric/hu_lib.c:278`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/hu_lib.c#L278) `void HUlib_delCharFromIText(hu_itext_t* it)` -- The following deletion routines adhere to the left margin restriction
- `HUlib_eraseLineFromIText` (function) [`progs/doomgeneric/hu_lib.c:284`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/hu_lib.c#L284) `void HUlib_eraseLineFromIText(hu_itext_t* it)`
- `HUlib_resetIText` (function) [`progs/doomgeneric/hu_lib.c:291`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/hu_lib.c#L291) `void HUlib_resetIText(hu_itext_t* it)` -- Resets left margin as well
- `HUlib_addPrefixToIText` (function) [`progs/doomgeneric/hu_lib.c:298`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/hu_lib.c#L298) `void
HUlib_addPrefixToIText
( hu_itext_t*	it,
  char*		str )`
- `HUlib_keyInIText` (function) [`progs/doomgeneric/hu_lib.c:310`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/hu_lib.c#L310) `boolean
HUlib_keyInIText
( hu_itext_t*	it,
  unsigned char ch )`
- `HUlib_drawIText` (function) [`progs/doomgeneric/hu_lib.c:329`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/hu_lib.c#L329) `void HUlib_drawIText(hu_itext_t* it)`
- `HUlib_eraseIText` (function) [`progs/doomgeneric/hu_lib.c:340`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/hu_lib.c#L340) `void HUlib_eraseIText(hu_itext_t* it)`

## progs/doomgeneric/hu_lib.h
Depends on: [`progs/doomgeneric/r_defs.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/r_defs.h)
Imported by: [`progs/doomgeneric/hu_lib.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/hu_lib.c), [`progs/doomgeneric/hu_stuff.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/hu_stuff.c)
- `HUlib_init` (function) [`progs/doomgeneric/hu_lib.h:91`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/hu_lib.h#L91) `void HUlib_init(void);` -- initializes heads-up widget library
- `HUlib_clearTextLine` (function) [`progs/doomgeneric/hu_lib.h:98`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/hu_lib.h#L98) `void HUlib_clearTextLine(hu_textline_t *t);` -- clear a line of text
- `HUlib_initTextLine` (function) [`progs/doomgeneric/hu_lib.h:100`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/hu_lib.h#L100) `void HUlib_initTextLine(hu_textline_t *t, int x, int y, patch_t **f, int sc);`
- `HUlib_drawTextLine` (function) [`progs/doomgeneric/hu_lib.h:109`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/hu_lib.h#L109) `void HUlib_drawTextLine(hu_textline_t *l, boolean drawcursor);` -- draws tline
- `HUlib_eraseTextLine` (function) [`progs/doomgeneric/hu_lib.h:112`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/hu_lib.h#L112) `void HUlib_eraseTextLine(hu_textline_t *l);` -- erases text line
- `HUlib_initSText` (function) [`progs/doomgeneric/hu_lib.h:121`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/hu_lib.h#L121) `void HUlib_initSText ( hu_stext_t* s, int x, int y, int h, patch_t** font, int startchar, boolean* on );`
- `HUlib_addLineToSText` (function) [`progs/doomgeneric/hu_lib.h:131`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/hu_lib.h#L131) `void HUlib_addLineToSText(hu_stext_t* s);` -- add a new line
- `HUlib_addMessageToSText` (function) [`progs/doomgeneric/hu_lib.h:135`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/hu_lib.h#L135) `void HUlib_addMessageToSText ( hu_stext_t* s, char* prefix, char* msg );`
- `HUlib_drawSText` (function) [`progs/doomgeneric/hu_lib.h:141`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/hu_lib.h#L141) `void HUlib_drawSText(hu_stext_t* s);` -- draws stext
- `HUlib_eraseSText` (function) [`progs/doomgeneric/hu_lib.h:144`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/hu_lib.h#L144) `void HUlib_eraseSText(hu_stext_t* s);` -- erases all stext lines
- `HUlib_initIText` (function) [`progs/doomgeneric/hu_lib.h:148`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/hu_lib.h#L148) `void HUlib_initIText ( hu_itext_t* it, int x, int y, patch_t** font, int startchar, boolean* on );`
- `HUlib_delCharFromIText` (function) [`progs/doomgeneric/hu_lib.h:157`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/hu_lib.h#L157) `void HUlib_delCharFromIText(hu_itext_t* it);` -- enforces left margin
- `HUlib_eraseLineFromIText` (function) [`progs/doomgeneric/hu_lib.h:160`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/hu_lib.h#L160) `void HUlib_eraseLineFromIText(hu_itext_t* it);` -- enforces left margin
- `HUlib_resetIText` (function) [`progs/doomgeneric/hu_lib.h:163`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/hu_lib.h#L163) `void HUlib_resetIText(hu_itext_t* it);` -- resets line and left margin
- `HUlib_addPrefixToIText` (function) [`progs/doomgeneric/hu_lib.h:167`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/hu_lib.h#L167) `void HUlib_addPrefixToIText ( hu_itext_t* it, char* str );`
- `HUlib_drawIText` (function) [`progs/doomgeneric/hu_lib.h:177`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/hu_lib.h#L177) `void HUlib_drawIText(hu_itext_t* it);`
- `HUlib_eraseIText` (function) [`progs/doomgeneric/hu_lib.h:180`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/hu_lib.h#L180) `void HUlib_eraseIText(hu_itext_t* it);` -- erases all itext lines

## progs/doomgeneric/hu_stuff.c
Depends on: [`progs/doomgeneric/deh_main.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/deh_main.h), [`progs/doomgeneric/doomdef.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/doomdef.h), [`progs/doomgeneric/doomkeys.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/doomkeys.h), [`progs/doomgeneric/doomstat.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/doomstat.h), [`progs/doomgeneric/dstrings.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/dstrings.h), [`progs/doomgeneric/hu_lib.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/hu_lib.h), [`progs/doomgeneric/hu_stuff.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/hu_stuff.h), [`progs/doomgeneric/i_swap.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_swap.h), [`progs/doomgeneric/i_video.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_video.h), [`progs/doomgeneric/m_controls.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/m_controls.h), [`progs/doomgeneric/m_misc.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/m_misc.h), [`progs/doomgeneric/s_sound.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/s_sound.h), [`progs/doomgeneric/sounds.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/sounds.h), [`progs/doomgeneric/w_wad.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/w_wad.h), [`progs/doomgeneric/z_zone.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/z_zone.h)
- `HU_Init` (function) [`progs/doomgeneric/hu_stuff.c:286`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/hu_stuff.c#L286) `void HU_Init(void)`
- `HU_Stop` (function) [`progs/doomgeneric/hu_stuff.c:303`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/hu_stuff.c#L303) `void HU_Stop(void)`
- `HU_Start` (function) [`progs/doomgeneric/hu_stuff.c:308`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/hu_stuff.c#L308) `void HU_Start(void)`
- `HU_Drawer` (function) [`progs/doomgeneric/hu_stuff.c:383`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/hu_stuff.c#L383) `void HU_Drawer(void)`
- `HU_Erase` (function) [`progs/doomgeneric/hu_stuff.c:393`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/hu_stuff.c#L393) `void HU_Erase(void)`
- `HU_Ticker` (function) [`progs/doomgeneric/hu_stuff.c:402`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/hu_stuff.c#L402) `void HU_Ticker(void)`
- `HU_queueChatChar` (function) [`progs/doomgeneric/hu_stuff.c:482`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/hu_stuff.c#L482) `void HU_queueChatChar(char c)`
- `HU_dequeueChatChar` (function) [`progs/doomgeneric/hu_stuff.c:495`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/hu_stuff.c#L495) `char HU_dequeueChatChar(void)`
- `HU_Responder` (function) [`progs/doomgeneric/hu_stuff.c:512`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/hu_stuff.c#L512) `boolean HU_Responder(event_t *ev)`

## progs/doomgeneric/hu_stuff.h
Depends on: [`progs/doomgeneric/d_event.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/d_event.h)
Imported by: [`progs/doomgeneric/d_main.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/d_main.c), [`progs/doomgeneric/f_finale.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/f_finale.c), [`progs/doomgeneric/g_game.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/g_game.c), [`progs/doomgeneric/hu_stuff.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/hu_stuff.c), [`progs/doomgeneric/m_menu.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/m_menu.c), [`progs/doomgeneric/p_mobj.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_mobj.c)
- `HU_Init` (function) [`progs/doomgeneric/hu_stuff.h:46`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/hu_stuff.h#L46) `void HU_Init(void);`
- `HU_Start` (function) [`progs/doomgeneric/hu_stuff.h:47`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/hu_stuff.h#L47) `void HU_Start(void);`
- `HU_Ticker` (function) [`progs/doomgeneric/hu_stuff.h:51`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/hu_stuff.h#L51) `void HU_Ticker(void);`
- `HU_Drawer` (function) [`progs/doomgeneric/hu_stuff.h:52`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/hu_stuff.h#L52) `void HU_Drawer(void);`
- `HU_dequeueChatChar` (function) [`progs/doomgeneric/hu_stuff.h:53`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/hu_stuff.h#L53) `char HU_dequeueChatChar(void);`
- `HU_Erase` (function) [`progs/doomgeneric/hu_stuff.h:54`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/hu_stuff.h#L54) `void HU_Erase(void);`

## progs/doomgeneric/i_cdmus.c
Depends on: [`progs/doomgeneric/doomtype.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/doomtype.h), [`progs/doomgeneric/i_cdmus.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_cdmus.h), [`progs/pokemon/minios_stubs/SDL.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/pokemon/minios_stubs/SDL.h)
- `I_CDMusInit` (function) [`progs/doomgeneric/i_cdmus.c:38`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_cdmus.c#L38) `int I_CDMusInit(void)`
- `I_CDMusPrintStartup` (function) [`progs/doomgeneric/i_cdmus.c:92`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_cdmus.c#L92) `void I_CDMusPrintStartup(void)`
- `I_CDMusPlay` (function) [`progs/doomgeneric/i_cdmus.c:107`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_cdmus.c#L107) `int I_CDMusPlay(int track)`
- `I_CDMusStop` (function) [`progs/doomgeneric/i_cdmus.c:130`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_cdmus.c#L130) `int I_CDMusStop(void)`
- `I_CDMusResume` (function) [`progs/doomgeneric/i_cdmus.c:145`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_cdmus.c#L145) `int I_CDMusResume(void)`
- `I_CDMusSetVolume` (function) [`progs/doomgeneric/i_cdmus.c:160`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_cdmus.c#L160) `int I_CDMusSetVolume(int volume)`
- `I_CDMusFirstTrack` (function) [`progs/doomgeneric/i_cdmus.c:169`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_cdmus.c#L169) `int I_CDMusFirstTrack(void)`
- `I_CDMusLastTrack` (function) [`progs/doomgeneric/i_cdmus.c:202`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_cdmus.c#L202) `int I_CDMusLastTrack(void)`
- `I_CDMusTrackLength` (function) [`progs/doomgeneric/i_cdmus.c:219`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_cdmus.c#L219) `int I_CDMusTrackLength(int track_num)`

## progs/doomgeneric/i_cdmus.h
Imported by: [`progs/doomgeneric/i_cdmus.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_cdmus.c)
- `I_CDMusInit` (function) [`progs/doomgeneric/i_cdmus.h:31`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_cdmus.h#L31) `int I_CDMusInit(void);`
- `I_CDMusPrintStartup` (function) [`progs/doomgeneric/i_cdmus.h:32`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_cdmus.h#L32) `void I_CDMusPrintStartup(void);`
- `I_CDMusPlay` (function) [`progs/doomgeneric/i_cdmus.h:33`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_cdmus.h#L33) `int I_CDMusPlay(int track);`
- `I_CDMusStop` (function) [`progs/doomgeneric/i_cdmus.h:34`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_cdmus.h#L34) `int I_CDMusStop(void);`
- `I_CDMusResume` (function) [`progs/doomgeneric/i_cdmus.h:35`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_cdmus.h#L35) `int I_CDMusResume(void);`
- `I_CDMusSetVolume` (function) [`progs/doomgeneric/i_cdmus.h:36`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_cdmus.h#L36) `int I_CDMusSetVolume(int volume);`
- `I_CDMusFirstTrack` (function) [`progs/doomgeneric/i_cdmus.h:37`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_cdmus.h#L37) `int I_CDMusFirstTrack(void);`
- `I_CDMusLastTrack` (function) [`progs/doomgeneric/i_cdmus.h:38`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_cdmus.h#L38) `int I_CDMusLastTrack(void);`
- `I_CDMusTrackLength` (function) [`progs/doomgeneric/i_cdmus.h:39`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_cdmus.h#L39) `int I_CDMusTrackLength(int track);`

## progs/doomgeneric/i_endoom.c
Depends on: [`kernel/string.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/kernel/string.c), [`progs/doomgeneric/config.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/config.h), [`progs/doomgeneric/doomtype.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/doomtype.h), [`progs/doomgeneric/i_video.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_video.h)
- `I_Endoom` (function) [`progs/doomgeneric/i_endoom.c:36`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_endoom.c#L36) `void I_Endoom(byte *endoom_data)`

## progs/doomgeneric/i_endoom.h
Imported by: [`progs/doomgeneric/d_main.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/d_main.c)
- `I_Endoom` (function) [`progs/doomgeneric/i_endoom.h:26`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_endoom.h#L26) `void I_Endoom(byte *data);`

## progs/doomgeneric/i_input.c
Depends on: [`kernel/string.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/kernel/string.c), [`progs/doomgeneric/config.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/config.h), [`progs/doomgeneric/deh_str.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/deh_str.h), [`progs/doomgeneric/doomgeneric.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/doomgeneric.h), [`progs/doomgeneric/doomkeys.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/doomkeys.h), [`progs/doomgeneric/doomtype.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/doomtype.h), [`progs/doomgeneric/i_joystick.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_joystick.h), [`progs/doomgeneric/i_scale.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_scale.h), [`progs/doomgeneric/i_swap.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_swap.h), [`progs/doomgeneric/i_system.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_system.h), [`progs/doomgeneric/i_timer.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_timer.h), [`progs/doomgeneric/i_video.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_video.h), [`progs/doomgeneric/m_argv.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/m_argv.h), [`progs/doomgeneric/m_config.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/m_config.h), [`progs/doomgeneric/m_misc.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/m_misc.h), [`progs/doomgeneric/tables.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/tables.h), [`progs/doomgeneric/v_video.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/v_video.h), [`progs/doomgeneric/w_wad.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/w_wad.h), [`progs/doomgeneric/z_zone.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/z_zone.h)
- `TranslateKey` (function) [`progs/doomgeneric/i_input.c:225`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_input.c#L225) `static unsigned char TranslateKey(unsigned char key)`
- `GetTypedChar` (function) [`progs/doomgeneric/i_input.c:242`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_input.c#L242) `static unsigned char GetTypedChar(unsigned char key)`
- `UpdateShiftStatus` (function) [`progs/doomgeneric/i_input.c:263`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_input.c#L263) `static void UpdateShiftStatus(int pressed, unsigned char key)`
- `I_GetEvent` (function) [`progs/doomgeneric/i_input.c:279`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_input.c#L279) `void I_GetEvent(void)`
- `I_InitInput` (function) [`progs/doomgeneric/i_input.c:338`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_input.c#L338) `void I_InitInput(void)`

## progs/doomgeneric/i_joystick.c
Depends on: [`kernel/string.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/kernel/string.c), [`progs/doomgeneric/d_event.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/d_event.h), [`progs/doomgeneric/doomtype.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/doomtype.h), [`progs/doomgeneric/i_joystick.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_joystick.h), [`progs/doomgeneric/i_system.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_system.h), [`progs/doomgeneric/m_config.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/m_config.h), [`progs/doomgeneric/m_misc.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/m_misc.h), [`progs/pokemon/minios_stubs/SDL.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/pokemon/minios_stubs/SDL.h)
- `I_ShutdownJoystick` (function) [`progs/doomgeneric/i_joystick.c:77`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_joystick.c#L77) `void I_ShutdownJoystick(void)`
- `IsValidAxis` (function) [`progs/doomgeneric/i_joystick.c:90`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_joystick.c#L90) `static boolean IsValidAxis(int axis)` -- ifdef ORIGCODE
- `I_InitJoystick` (function) [`progs/doomgeneric/i_joystick.c:115`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_joystick.c#L115) `void I_InitJoystick(void)`
- `IsAxisButton` (function) [`progs/doomgeneric/i_joystick.c:171`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_joystick.c#L171) `static boolean IsAxisButton(int physbutton)` -- ifdef ORIGCODE
- `ReadButtonState` (function) [`progs/doomgeneric/i_joystick.c:203`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_joystick.c#L203) `static int ReadButtonState(int vbutton)`
- `GetButtonsState` (function) [`progs/doomgeneric/i_joystick.c:228`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_joystick.c#L228) `static int GetButtonsState(void)`
- `GetAxisState` (function) [`progs/doomgeneric/i_joystick.c:248`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_joystick.c#L248) `static int GetAxisState(int axis, int invert)`
- `I_UpdateJoystick` (function) [`progs/doomgeneric/i_joystick.c:321`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_joystick.c#L321) `void I_UpdateJoystick(void)` -- endif
- `I_BindJoystickVariables` (function) [`progs/doomgeneric/i_joystick.c:339`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_joystick.c#L339) `void I_BindJoystickVariables(void)`

## progs/doomgeneric/i_joystick.h
Imported by: [`progs/doomgeneric/d_main.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/d_main.c), [`progs/doomgeneric/i_input.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_input.c), [`progs/doomgeneric/i_joystick.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_joystick.c), [`progs/doomgeneric/i_system.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_system.c)
- `I_InitJoystick` (function) [`progs/doomgeneric/i_joystick.h:63`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_joystick.h#L63) `void I_InitJoystick(void);`
- `I_ShutdownJoystick` (function) [`progs/doomgeneric/i_joystick.h:64`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_joystick.h#L64) `void I_ShutdownJoystick(void);`
- `I_UpdateJoystick` (function) [`progs/doomgeneric/i_joystick.h:65`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_joystick.h#L65) `void I_UpdateJoystick(void);`
- `I_BindJoystickVariables` (function) [`progs/doomgeneric/i_joystick.h:67`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_joystick.h#L67) `void I_BindJoystickVariables(void);`

## progs/doomgeneric/i_main.c
Depends on: [`progs/doomgeneric/m_argv.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/m_argv.h)
- `D_DoomMain` (function) [`progs/doomgeneric/i_main.c:33`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_main.c#L33) `void D_DoomMain (void);`
- `M_FindResponseFile` (function) [`progs/doomgeneric/i_main.c:35`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_main.c#L35) `void M_FindResponseFile(void);`
- `dg_Create` (function) [`progs/doomgeneric/i_main.c:37`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_main.c#L37) `void dg_Create();`
- `main` (function) [`progs/doomgeneric/i_main.c:40`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_main.c#L40) `int main(int argc, char **argv)`

## progs/doomgeneric/i_minios_sound.c
Depends on: [`kernel/string.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/kernel/string.c), [`progs/doomgeneric/doomfeatures.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/doomfeatures.h), [`progs/doomgeneric/doomgeneric.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/doomgeneric.h), [`progs/doomgeneric/doomtype.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/doomtype.h), [`progs/doomgeneric/i_sound.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_sound.h), [`progs/doomgeneric/w_wad.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/w_wad.h), [`progs/doomgeneric/z_zone.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/z_zone.h), [`progs/minios_abi.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/minios_abi.h)
- `sys_tone_hw` (function) [`progs/doomgeneric/i_minios_sound.c:32`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_minios_sound.c#L32) `static long sys_tone_hw(unsigned f)`
- `sys_time` (function) [`progs/doomgeneric/i_minios_sound.c:35`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_minios_sound.c#L35) `static long sys_time(void)`
- `sys_pcm2_open` (function) [`progs/doomgeneric/i_minios_sound.c:38`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_minios_sound.c#L38) `static long sys_pcm2_open(long flags)`
- `sys_pcm2_write` (function) [`progs/doomgeneric/i_minios_sound.c:41`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_minios_sound.c#L41) `static long sys_pcm2_write(const void *buf, long len)`
- `sys_pcm2_close` (function) [`progs/doomgeneric/i_minios_sound.c:44`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_minios_sound.c#L44) `static void sys_pcm2_close(void)`
- `muted` (function) [`progs/doomgeneric/i_minios_sound.c:51`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_minios_sound.c#L51) `* pcm2 while sfx stay muted (effect tones ruined the melody);`
- `audio_ensure` (function) [`progs/doomgeneric/i_minios_sound.c:68`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_minios_sound.c#L68) `static void audio_ensure(void)`
- `audio_pump` (function) [`progs/doomgeneric/i_minios_sound.c:77`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_minios_sound.c#L77) `static void audio_pump(void)` -- SFX are muted on pcm2 (music only): effect tones ruined the melody, so audio_pump below only advances the shared...
- `audio_tone` (function) [`progs/doomgeneric/i_minios_sound.c:85`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_minios_sound.c#L85) `static void audio_tone(unsigned freq)`
- `audio_close` (function) [`progs/doomgeneric/i_minios_sound.c:92`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_minios_sound.c#L92) `static void audio_close(void)`
- `mus_read_varlen` (function) [`progs/doomgeneric/i_minios_sound.c:169`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_minios_sound.c#L169) `static int mus_read_varlen(mus_player_t *m, unsigned long *out)`
- `mus_next_block` (function) [`progs/doomgeneric/i_minios_sound.c:183`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_minios_sound.c#L183) `static int mus_next_block(mus_player_t *m, unsigned long *out)` -- Process one full block of events at the current tick and advance pos past * its delta.
- `mus_note_cmp` (function) [`progs/doomgeneric/i_minios_sound.c:228`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_minios_sound.c#L228) `static int mus_note_cmp(const void *a, const void *b)`
- `mus_build_chord` (function) [`progs/doomgeneric/i_minios_sound.c:236`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_minios_sound.c#L236) `static void mus_build_chord(mus_player_t *m)` -- Split the sounding notes into a bass pedal (the lowest note below the bass line) and the melody arpeggio (the...
- `mus_hold_tone` (function) [`progs/doomgeneric/i_minios_sound.c:261`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_minios_sound.c#L261) `static void mus_hold_tone(unsigned freq, unsigned long ms)` -- Hold a tone for the given number of milliseconds.
- `mus_play_chord` (function) [`progs/doomgeneric/i_minios_sound.c:274`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_minios_sound.c#L274) `static void mus_play_chord(mus_player_t *m)` -- Play one full cycle of the pseudo-polyphony: the bass pedal first, held long like the NES triangle voice, then the...
- `mus_advance` (function) [`progs/doomgeneric/i_minios_sound.c:288`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_minios_sound.c#L288) `static void mus_advance(mus_player_t *m, unsigned long ms)`
- `mus_render_pcm` (function) [`progs/doomgeneric/i_minios_sound.c:320`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_minios_sound.c#L320) `static void mus_render_pcm(mus_player_t *m, unsigned char *out, unsigned n)` -- Polyphonic pcm2 music: every sounding voice at once, as the score has it.
- `mus_render_push` (function) [`progs/doomgeneric/i_minios_sound.c:359`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_minios_sound.c#L359) `static void mus_render_push(mus_player_t *m, unsigned n)`
- `mus_advance_pcm` (function) [`progs/doomgeneric/i_minios_sound.c:369`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_minios_sound.c#L369) `static void mus_advance_pcm(mus_player_t *m)`
- `MUS_Init` (function) [`progs/doomgeneric/i_minios_sound.c:410`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_minios_sound.c#L410) `static boolean MUS_Init(void)`
- `MUS_Shutdown` (function) [`progs/doomgeneric/i_minios_sound.c:415`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_minios_sound.c#L415) `static void MUS_Shutdown(void)`
- `MUS_SetMusicVolume` (function) [`progs/doomgeneric/i_minios_sound.c:422`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_minios_sound.c#L422) `static void MUS_SetMusicVolume(int volume)`
- `MUS_Pause` (function) [`progs/doomgeneric/i_minios_sound.c:424`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_minios_sound.c#L424) `static void MUS_Pause(void)`
- `MUS_Resume` (function) [`progs/doomgeneric/i_minios_sound.c:425`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_minios_sound.c#L425) `static void MUS_Resume(void)`
- `MUS_RegisterSong` (function) [`progs/doomgeneric/i_minios_sound.c:427`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_minios_sound.c#L427) `static void *MUS_RegisterSong(void *data, int len)`
- `MUS_UnRegisterSong` (function) [`progs/doomgeneric/i_minios_sound.c:442`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_minios_sound.c#L442) `static void MUS_UnRegisterSong(void *handle)`
- `MUS_PlaySong` (function) [`progs/doomgeneric/i_minios_sound.c:448`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_minios_sound.c#L448) `static void MUS_PlaySong(void *handle, boolean looping)`
- `MUS_StopSong` (function) [`progs/doomgeneric/i_minios_sound.c:469`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_minios_sound.c#L469) `static void MUS_StopSong(void)`
- `MUS_MusicIsPlaying` (function) [`progs/doomgeneric/i_minios_sound.c:474`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_minios_sound.c#L474) `static boolean MUS_MusicIsPlaying(void)`
- `MUS_Poll` (function) [`progs/doomgeneric/i_minios_sound.c:478`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_minios_sound.c#L478) `static void MUS_Poll(void)`
- `PCSPK_Init` (function) [`progs/doomgeneric/i_minios_sound.c:512`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_minios_sound.c#L512) `static boolean PCSPK_Init(boolean use_sfx_prefix)`
- `PCSPK_Shutdown` (function) [`progs/doomgeneric/i_minios_sound.c:519`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_minios_sound.c#L519) `static void PCSPK_Shutdown(void)`
- `PCSPK_GetSfxLumpNum` (function) [`progs/doomgeneric/i_minios_sound.c:529`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_minios_sound.c#L529) `static int PCSPK_GetSfxLumpNum(sfxinfo_t *sfx)`
- `free_channel` (function) [`progs/doomgeneric/i_minios_sound.c:540`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_minios_sound.c#L540) `static void free_channel(int i)`
- `PCSPK_Update` (function) [`progs/doomgeneric/i_minios_sound.c:549`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_minios_sound.c#L549) `static void PCSPK_Update(void)`
- `PCSPK_UpdateSoundParams` (function) [`progs/doomgeneric/i_minios_sound.c:587`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_minios_sound.c#L587) `static void PCSPK_UpdateSoundParams(int ch, int v, int s)`
- `PCSPK_StartSound` (function) [`progs/doomgeneric/i_minios_sound.c:591`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_minios_sound.c#L591) `static int PCSPK_StartSound(sfxinfo_t *sfx, int channel, int vol, int sep)`
- `PCSPK_StopSound` (function) [`progs/doomgeneric/i_minios_sound.c:641`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_minios_sound.c#L641) `static void PCSPK_StopSound(int channel)`
- `PCSPK_SoundIsPlaying` (function) [`progs/doomgeneric/i_minios_sound.c:647`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_minios_sound.c#L647) `static boolean PCSPK_SoundIsPlaying(int channel)`
- `PCSPK_CacheSounds` (function) [`progs/doomgeneric/i_minios_sound.c:653`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_minios_sound.c#L653) `static void PCSPK_CacheSounds(sfxinfo_t *s, int n)`

## progs/doomgeneric/i_scale.c
Depends on: [`kernel/string.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/kernel/string.c), [`progs/doomgeneric/doomtype.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/doomtype.h), [`progs/doomgeneric/i_video.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_video.h), [`progs/doomgeneric/m_argv.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/m_argv.h), [`progs/doomgeneric/z_zone.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/z_zone.h)
- `I_InitScale` (function) [`progs/doomgeneric/i_scale.c:61`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_scale.c#L61) `void I_InitScale(byte *_src_buffer, byte *_dest_buffer, int _dest_pitch)`
- `I_Scale1x` (function) [`progs/doomgeneric/i_scale.c:75`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_scale.c#L75) `static boolean I_Scale1x(int x1, int y1, int x2, int y2)`
- `I_Scale2x` (function) [`progs/doomgeneric/i_scale.c:105`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_scale.c#L105) `static boolean I_Scale2x(int x1, int y1, int x2, int y2)`
- `I_Scale3x` (function) [`progs/doomgeneric/i_scale.c:146`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_scale.c#L146) `static boolean I_Scale3x(int x1, int y1, int x2, int y2)`
- `I_Scale4x` (function) [`progs/doomgeneric/i_scale.c:191`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_scale.c#L191) `static boolean I_Scale4x(int x1, int y1, int x2, int y2)`
- `I_Scale5x` (function) [`progs/doomgeneric/i_scale.c:240`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_scale.c#L240) `static boolean I_Scale5x(int x1, int y1, int x2, int y2)`
- `FindNearestColor` (function) [`progs/doomgeneric/i_scale.c:295`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_scale.c#L295) `static int FindNearestColor(byte *palette, int r, int g, int b)`
- `GenerateStretchTable` (function) [`progs/doomgeneric/i_scale.c:332`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_scale.c#L332) `static byte *GenerateStretchTable(byte *palette, int pct)`
- `I_InitStretchTables` (function) [`progs/doomgeneric/i_scale.c:361`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_scale.c#L361) `static void I_InitStretchTables(byte *palette)`
- `I_InitSquashTable` (function) [`progs/doomgeneric/i_scale.c:387`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_scale.c#L387) `static void I_InitSquashTable(byte *palette)`
- `I_ResetScaleTables` (function) [`progs/doomgeneric/i_scale.c:404`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_scale.c#L404) `void I_ResetScaleTables(byte *palette)`
- `WriteBlendedLine1x` (function) [`progs/doomgeneric/i_scale.c:434`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_scale.c#L434) `static inline void WriteBlendedLine1x(byte *dest, byte *src1, byte *src2, 
                      ...`
- `I_Stretch1x` (function) [`progs/doomgeneric/i_scale.c:450`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_scale.c#L450) `static boolean I_Stretch1x(int x1, int y1, int x2, int y2)`
- `WriteLine2x` (function) [`progs/doomgeneric/i_scale.c:507`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_scale.c#L507) `static inline void WriteLine2x(byte *dest, byte *src)`
- `WriteBlendedLine2x` (function) [`progs/doomgeneric/i_scale.c:520`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_scale.c#L520) `static inline void WriteBlendedLine2x(byte *dest, byte *src1, byte *src2, 
                      ...`
- `I_Stretch2x` (function) [`progs/doomgeneric/i_scale.c:539`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_scale.c#L539) `static boolean I_Stretch2x(int x1, int y1, int x2, int y2)`
- `WriteLine3x` (function) [`progs/doomgeneric/i_scale.c:620`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_scale.c#L620) `static inline void WriteLine3x(byte *dest, byte *src)`
- `WriteBlendedLine3x` (function) [`progs/doomgeneric/i_scale.c:634`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_scale.c#L634) `static inline void WriteBlendedLine3x(byte *dest, byte *src1, byte *src2, 
                      ...`
- `I_Stretch3x` (function) [`progs/doomgeneric/i_scale.c:654`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_scale.c#L654) `static boolean I_Stretch3x(int x1, int y1, int x2, int y2)`
- `WriteLine4x` (function) [`progs/doomgeneric/i_scale.c:759`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_scale.c#L759) `static inline void WriteLine4x(byte *dest, byte *src)`
- `WriteBlendedLine4x` (function) [`progs/doomgeneric/i_scale.c:774`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_scale.c#L774) `static inline void WriteBlendedLine4x(byte *dest, byte *src1, byte *src2, 
                      ...`
- `I_Stretch4x` (function) [`progs/doomgeneric/i_scale.c:795`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_scale.c#L795) `static boolean I_Stretch4x(int x1, int y1, int x2, int y2)`
- `WriteLine5x` (function) [`progs/doomgeneric/i_scale.c:924`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_scale.c#L924) `static inline void WriteLine5x(byte *dest, byte *src)`
- `I_Stretch5x` (function) [`progs/doomgeneric/i_scale.c:942`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_scale.c#L942) `static boolean I_Stretch5x(int x1, int y1, int x2, int y2)`
- `WriteSquashedLine1x` (function) [`progs/doomgeneric/i_scale.c:1030`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_scale.c#L1030) `static inline void WriteSquashedLine1x(byte *dest, byte *src)`
- `I_Squash1x` (function) [`progs/doomgeneric/i_scale.c:1061`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_scale.c#L1061) `static boolean I_Squash1x(int x1, int y1, int x2, int y2)`
- `WriteSquashedLine2x` (function) [`progs/doomgeneric/i_scale.c:1102`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_scale.c#L1102) `static inline void WriteSquashedLine2x(byte *dest, byte *src)`
- `I_Squash2x` (function) [`progs/doomgeneric/i_scale.c:1160`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_scale.c#L1160) `static boolean I_Squash2x(int x1, int y1, int x2, int y2)`
- `WriteSquashedLine3x` (function) [`progs/doomgeneric/i_scale.c:1197`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_scale.c#L1197) `static inline void WriteSquashedLine3x(byte *dest, byte *src)`
- `I_Squash3x` (function) [`progs/doomgeneric/i_scale.c:1243`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_scale.c#L1243) `static boolean I_Squash3x(int x1, int y1, int x2, int y2)`
- `WriteSquashedLine4x` (function) [`progs/doomgeneric/i_scale.c:1279`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_scale.c#L1279) `static inline void WriteSquashedLine4x(byte *dest, byte *src)`
- `I_Squash4x` (function) [`progs/doomgeneric/i_scale.c:1354`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_scale.c#L1354) `static boolean I_Squash4x(int x1, int y1, int x2, int y2)`
- `WriteSquashedLine5x` (function) [`progs/doomgeneric/i_scale.c:1390`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_scale.c#L1390) `static inline void WriteSquashedLine5x(byte *dest, byte *src)`
- `I_Squash5x` (function) [`progs/doomgeneric/i_scale.c:1419`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_scale.c#L1419) `static boolean I_Squash5x(int x1, int y1, int x2, int y2)`

## progs/doomgeneric/i_scale.h
Depends on: [`progs/doomgeneric/doomtype.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/doomtype.h)
Imported by: [`progs/doomgeneric/i_input.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_input.c)
- `I_InitScale` (function) [`progs/doomgeneric/i_scale.h:25`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_scale.h#L25) `void I_InitScale(byte *_src_buffer, byte *_dest_buffer, int _dest_pitch);`
- `I_ResetScaleTables` (function) [`progs/doomgeneric/i_scale.h:26`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_scale.h#L26) `void I_ResetScaleTables(byte *palette);`

## progs/doomgeneric/i_sound.c
Depends on: [`progs/doomgeneric/config.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/config.h), [`progs/doomgeneric/doomfeatures.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/doomfeatures.h), [`progs/doomgeneric/doomtype.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/doomtype.h), [`progs/doomgeneric/gusconf.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/gusconf.h), [`progs/doomgeneric/i_sound.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_sound.h), [`progs/doomgeneric/i_video.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_video.h), [`progs/doomgeneric/m_argv.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/m_argv.h), [`progs/doomgeneric/m_config.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/m_config.h)
- `I_InitTimidityConfig` (function) [`progs/doomgeneric/i_sound.c:65`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_sound.c#L65) `extern void I_InitTimidityConfig(void);`
- `SndDeviceInList` (function) [`progs/doomgeneric/i_sound.c:116`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_sound.c#L116) `static boolean SndDeviceInList(snddevice_t device, snddevice_t *list,
                           ...`
- `InitSfxModule` (function) [`progs/doomgeneric/i_sound.c:135`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_sound.c#L135) `static void InitSfxModule(boolean use_sfx_prefix)`
- `InitMusicModule` (function) [`progs/doomgeneric/i_sound.c:163`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_sound.c#L163) `static void InitMusicModule(void)`
- `I_InitSound` (function) [`progs/doomgeneric/i_sound.c:195`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_sound.c#L195) `void I_InitSound(boolean use_sfx_prefix)`
- `I_ShutdownSound` (function) [`progs/doomgeneric/i_sound.c:250`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_sound.c#L250) `void I_ShutdownSound(void)`
- `I_GetSfxLumpNum` (function) [`progs/doomgeneric/i_sound.c:263`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_sound.c#L263) `int I_GetSfxLumpNum(sfxinfo_t *sfxinfo)`
- `I_UpdateSound` (function) [`progs/doomgeneric/i_sound.c:275`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_sound.c#L275) `void I_UpdateSound(void)`
- `CheckVolumeSeparation` (function) [`progs/doomgeneric/i_sound.c:288`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_sound.c#L288) `static void CheckVolumeSeparation(int *vol, int *sep)`
- `I_UpdateSoundParams` (function) [`progs/doomgeneric/i_sound.c:309`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_sound.c#L309) `void I_UpdateSoundParams(int channel, int vol, int sep)`
- `I_StartSound` (function) [`progs/doomgeneric/i_sound.c:318`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_sound.c#L318) `int I_StartSound(sfxinfo_t *sfxinfo, int channel, int vol, int sep)`
- `I_StopSound` (function) [`progs/doomgeneric/i_sound.c:331`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_sound.c#L331) `void I_StopSound(int channel)`
- `I_SoundIsPlaying` (function) [`progs/doomgeneric/i_sound.c:339`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_sound.c#L339) `boolean I_SoundIsPlaying(int channel)`
- `I_PrecacheSounds` (function) [`progs/doomgeneric/i_sound.c:351`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_sound.c#L351) `void I_PrecacheSounds(sfxinfo_t *sounds, int num_sounds)`
- `I_InitMusic` (function) [`progs/doomgeneric/i_sound.c:359`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_sound.c#L359) `void I_InitMusic(void)`
- `I_ShutdownMusic` (function) [`progs/doomgeneric/i_sound.c:363`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_sound.c#L363) `void I_ShutdownMusic(void)`
- `I_SetMusicVolume` (function) [`progs/doomgeneric/i_sound.c:368`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_sound.c#L368) `void I_SetMusicVolume(int volume)`
- `I_PauseSong` (function) [`progs/doomgeneric/i_sound.c:376`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_sound.c#L376) `void I_PauseSong(void)`
- `I_ResumeSong` (function) [`progs/doomgeneric/i_sound.c:384`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_sound.c#L384) `void I_ResumeSong(void)`
- `I_RegisterSong` (function) [`progs/doomgeneric/i_sound.c:392`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_sound.c#L392) `void *I_RegisterSong(void *data, int len)`
- `I_UnRegisterSong` (function) [`progs/doomgeneric/i_sound.c:404`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_sound.c#L404) `void I_UnRegisterSong(void *handle)`
- `I_PlaySong` (function) [`progs/doomgeneric/i_sound.c:412`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_sound.c#L412) `void I_PlaySong(void *handle, boolean looping)`
- `I_StopSong` (function) [`progs/doomgeneric/i_sound.c:420`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_sound.c#L420) `void I_StopSong(void)`
- `I_MusicIsPlaying` (function) [`progs/doomgeneric/i_sound.c:428`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_sound.c#L428) `boolean I_MusicIsPlaying(void)`
- `I_BindSoundVariables` (function) [`progs/doomgeneric/i_sound.c:440`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_sound.c#L440) `void I_BindSoundVariables(void)`


Next: [API_p11.md](Agent-API_p11)
