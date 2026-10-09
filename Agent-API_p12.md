# API (page 12 of 19)
Previous: [API_p11.md](Agent-API_p11)

## progs/doomgeneric/net_dedicated.h
Imported by: [`progs/doomgeneric/d_main.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/d_main.c)
- `NET_DedicatedServer` (function) [`progs/doomgeneric/net_dedicated.h:21`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/net_dedicated.h#L21) `void NET_DedicatedServer(void);`

## progs/doomgeneric/net_gui.h
Depends on: [`progs/doomgeneric/doomtype.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/doomtype.h)
Imported by: [`progs/doomgeneric/d_loop.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/d_loop.c)
- `NET_WaitForLaunch` (function) [`progs/doomgeneric/net_gui.h:26`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/net_gui.h#L26) `extern void NET_WaitForLaunch(void);`

## progs/doomgeneric/net_io.h
Depends on: [`progs/doomgeneric/net_defs.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/net_defs.h)
Imported by: [`progs/doomgeneric/d_loop.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/d_loop.c)
- `NET_NewContext` (function) [`progs/doomgeneric/net_io.h:25`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/net_io.h#L25) `net_context_t *NET_NewContext(void);`
- `NET_AddModule` (function) [`progs/doomgeneric/net_io.h:26`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/net_io.h#L26) `void NET_AddModule(net_context_t *context, net_module_t *module);`
- `NET_SendPacket` (function) [`progs/doomgeneric/net_io.h:27`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/net_io.h#L27) `void NET_SendPacket(net_addr_t *addr, net_packet_t *packet);`
- `NET_SendBroadcast` (function) [`progs/doomgeneric/net_io.h:28`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/net_io.h#L28) `void NET_SendBroadcast(net_context_t *context, net_packet_t *packet);`
- `NET_AddrToString` (function) [`progs/doomgeneric/net_io.h:31`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/net_io.h#L31) `char *NET_AddrToString(net_addr_t *addr);`
- `NET_FreeAddress` (function) [`progs/doomgeneric/net_io.h:32`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/net_io.h#L32) `void NET_FreeAddress(net_addr_t *addr);`
- `NET_ResolveAddress` (function) [`progs/doomgeneric/net_io.h:33`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/net_io.h#L33) `net_addr_t *NET_ResolveAddress(net_context_t *context, char *address);`

## progs/doomgeneric/net_packet.h
Depends on: [`progs/doomgeneric/net_defs.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/net_defs.h)
- `NET_NewPacket` (function) [`progs/doomgeneric/net_packet.h:23`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/net_packet.h#L23) `net_packet_t *NET_NewPacket(int initial_size);`
- `NET_PacketDup` (function) [`progs/doomgeneric/net_packet.h:24`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/net_packet.h#L24) `net_packet_t *NET_PacketDup(net_packet_t *packet);`
- `NET_FreePacket` (function) [`progs/doomgeneric/net_packet.h:25`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/net_packet.h#L25) `void NET_FreePacket(net_packet_t *packet);`
- `NET_ReadString` (function) [`progs/doomgeneric/net_packet.h:35`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/net_packet.h#L35) `char *NET_ReadString(net_packet_t *packet);`
- `NET_WriteInt8` (function) [`progs/doomgeneric/net_packet.h:37`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/net_packet.h#L37) `void NET_WriteInt8(net_packet_t *packet, unsigned int i);`
- `NET_WriteInt16` (function) [`progs/doomgeneric/net_packet.h:38`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/net_packet.h#L38) `void NET_WriteInt16(net_packet_t *packet, unsigned int i);`
- `NET_WriteInt32` (function) [`progs/doomgeneric/net_packet.h:39`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/net_packet.h#L39) `void NET_WriteInt32(net_packet_t *packet, unsigned int i);`
- `NET_WriteString` (function) [`progs/doomgeneric/net_packet.h:41`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/net_packet.h#L41) `void NET_WriteString(net_packet_t *packet, char *string);`

## progs/doomgeneric/net_query.h
Depends on: [`progs/doomgeneric/net_defs.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/net_defs.h)
Imported by: [`progs/doomgeneric/d_loop.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/d_loop.c), [`progs/doomgeneric/d_main.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/d_main.c)
- `NET_StartLANQuery` (function) [`progs/doomgeneric/net_query.h:28`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/net_query.h#L28) `extern int NET_StartLANQuery(void);`
- `NET_StartMasterQuery` (function) [`progs/doomgeneric/net_query.h:29`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/net_query.h#L29) `extern int NET_StartMasterQuery(void);`
- `NET_LANQuery` (function) [`progs/doomgeneric/net_query.h:31`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/net_query.h#L31) `extern void NET_LANQuery(void);`
- `NET_MasterQuery` (function) [`progs/doomgeneric/net_query.h:32`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/net_query.h#L32) `extern void NET_MasterQuery(void);`
- `NET_QueryAddress` (function) [`progs/doomgeneric/net_query.h:33`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/net_query.h#L33) `extern void NET_QueryAddress(char *addr);`
- `NET_FindLANServer` (function) [`progs/doomgeneric/net_query.h:34`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/net_query.h#L34) `extern net_addr_t *NET_FindLANServer(void);`
- `NET_Query_Poll` (function) [`progs/doomgeneric/net_query.h:36`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/net_query.h#L36) `extern int NET_Query_Poll(net_query_callback_t callback, void *user_data);`
- `NET_Query_ResolveMaster` (function) [`progs/doomgeneric/net_query.h:38`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/net_query.h#L38) `extern net_addr_t *NET_Query_ResolveMaster(net_context_t *context);`
- `NET_Query_AddToMaster` (function) [`progs/doomgeneric/net_query.h:39`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/net_query.h#L39) `extern void NET_Query_AddToMaster(net_addr_t *master_addr);`
- `NET_Query_CheckAddedToMaster` (function) [`progs/doomgeneric/net_query.h:40`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/net_query.h#L40) `extern boolean NET_Query_CheckAddedToMaster(boolean *result);`
- `NET_Query_MasterResponse` (function) [`progs/doomgeneric/net_query.h:41`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/net_query.h#L41) `extern void NET_Query_MasterResponse(net_packet_t *packet);`

## progs/doomgeneric/net_server.h
Imported by: [`progs/doomgeneric/d_loop.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/d_loop.c)
- `NET_SV_Init` (function) [`progs/doomgeneric/net_server.h:22`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/net_server.h#L22) `void NET_SV_Init(void);`
- `NET_SV_Run` (function) [`progs/doomgeneric/net_server.h:26`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/net_server.h#L26) `void NET_SV_Run(void);`
- `NET_SV_Shutdown` (function) [`progs/doomgeneric/net_server.h:31`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/net_server.h#L31) `void NET_SV_Shutdown(void);`
- `NET_SV_AddModule` (function) [`progs/doomgeneric/net_server.h:35`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/net_server.h#L35) `void NET_SV_AddModule(net_module_t *module);`
- `NET_SV_RegisterWithMaster` (function) [`progs/doomgeneric/net_server.h:39`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/net_server.h#L39) `void NET_SV_RegisterWithMaster(void);`

## progs/doomgeneric/p_ceilng.c
Depends on: [`progs/doomgeneric/doomdef.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/doomdef.h), [`progs/doomgeneric/doomstat.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/doomstat.h), [`progs/doomgeneric/p_local.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_local.h), [`progs/doomgeneric/r_state.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/r_state.h), [`progs/doomgeneric/s_sound.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/s_sound.h), [`progs/doomgeneric/sounds.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/sounds.h), [`progs/doomgeneric/z_zone.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/z_zone.h)
- `T_MoveCeiling` (function) [`progs/doomgeneric/p_ceilng.c:45`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_ceilng.c#L45) `void T_MoveCeiling (ceiling_t* ceiling)`
- `EV_DoCeiling` (function) [`progs/doomgeneric/p_ceilng.c:161`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_ceilng.c#L161) `int
EV_DoCeiling
( line_t*	line,
  ceiling_e	type )`
- `P_AddActiveCeiling` (function) [`progs/doomgeneric/p_ceilng.c:240`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_ceilng.c#L240) `void P_AddActiveCeiling(ceiling_t* c)` -- Add an active ceiling
- `P_RemoveActiveCeiling` (function) [`progs/doomgeneric/p_ceilng.c:259`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_ceilng.c#L259) `void P_RemoveActiveCeiling(ceiling_t* c)` -- Remove a ceiling's thinker
- `P_ActivateInStasisCeiling` (function) [`progs/doomgeneric/p_ceilng.c:280`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_ceilng.c#L280) `void P_ActivateInStasisCeiling(line_t* line)` -- Restart a ceiling that's in-stasis
- `EV_CeilingCrushStop` (function) [`progs/doomgeneric/p_ceilng.c:303`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_ceilng.c#L303) `int	EV_CeilingCrushStop(line_t	*line)` -- EV_CeilingCrushStop Stop a ceiling from crushing!

## progs/doomgeneric/p_doors.c
Depends on: [`progs/doomgeneric/deh_main.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/deh_main.h), [`progs/doomgeneric/doomdef.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/doomdef.h), [`progs/doomgeneric/doomstat.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/doomstat.h), [`progs/doomgeneric/dstrings.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/dstrings.h), [`progs/doomgeneric/p_local.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_local.h), [`progs/doomgeneric/r_state.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/r_state.h), [`progs/doomgeneric/s_sound.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/s_sound.h), [`progs/doomgeneric/sounds.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/sounds.h), [`progs/doomgeneric/z_zone.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/z_zone.h)
- `T_VerticalDoor` (function) [`progs/doomgeneric/p_doors.c:57`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_doors.c#L57) `void T_VerticalDoor (vldoor_t* door)` -- T_VerticalDoor
- `EV_DoLockedDoor` (function) [`progs/doomgeneric/p_doors.c:195`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_doors.c#L195) `int
EV_DoLockedDoor
( line_t*	line,
  vldoor_e	type,
  mobj_t*	thing )`
- `EV_DoDoor` (function) [`progs/doomgeneric/p_doors.c:252`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_doors.c#L252) `int
EV_DoDoor
( line_t*	line,
  vldoor_e	type )`
- `EV_VerticalDoor` (function) [`progs/doomgeneric/p_doors.c:337`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_doors.c#L337) `void
EV_VerticalDoor
( line_t*	line,
  mobj_t*	thing )`
- `P_SpawnDoorCloseIn30` (function) [`progs/doomgeneric/p_doors.c:519`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_doors.c#L519) `void P_SpawnDoorCloseIn30 (sector_t* sec)` -- Spawn a door that closes after 30 seconds
- `P_SpawnDoorRaiseIn5Mins` (function) [`progs/doomgeneric/p_doors.c:542`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_doors.c#L542) `void
P_SpawnDoorRaiseIn5Mins
( sector_t*	sec,
  int		secnum )`
- `P_InitSlidingDoorFrames` (function) [`progs/doomgeneric/p_doors.c:580`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_doors.c#L580) `void P_InitSlidingDoorFrames(void)`
- `P_FindSlidingDoorType` (function) [`progs/doomgeneric/p_doors.c:624`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_doors.c#L624) `int P_FindSlidingDoorType(line_t*	line)` -- Return index into "slideFrames" array for which door type to use
- `T_SlidingDoor` (function) [`progs/doomgeneric/p_doors.c:639`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_doors.c#L639) `void T_SlidingDoor (slidedoor_t*	door)`
- `EV_SlidingDoor` (function) [`progs/doomgeneric/p_doors.c:727`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_doors.c#L727) `void
EV_SlidingDoor
( line_t*	line,
  mobj_t*	thing )`

## progs/doomgeneric/p_enemy.c
Depends on: [`progs/doomgeneric/doomdef.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/doomdef.h), [`progs/doomgeneric/doomstat.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/doomstat.h), [`progs/doomgeneric/g_game.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/g_game.h), [`progs/doomgeneric/i_system.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_system.h), [`progs/doomgeneric/m_random.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/m_random.h), [`progs/doomgeneric/p_local.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_local.h), [`progs/doomgeneric/r_state.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/r_state.h), [`progs/doomgeneric/s_sound.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/s_sound.h), [`progs/doomgeneric/sounds.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/sounds.h)
- `P_RecursiveSound` (function) [`progs/doomgeneric/p_enemy.c:99`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_enemy.c#L99) `void
P_RecursiveSound
( sector_t*	sec,
  int		soundblocks )`
- `P_NoiseAlert` (function) [`progs/doomgeneric/p_enemy.c:152`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_enemy.c#L152) `void
P_NoiseAlert
( mobj_t*	target,
  mobj_t*	emmiter )`
- `P_CheckMeleeRange` (function) [`progs/doomgeneric/p_enemy.c:167`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_enemy.c#L167) `boolean P_CheckMeleeRange (mobj_t*	actor)` -- P_CheckMeleeRange
- `P_CheckMissileRange` (function) [`progs/doomgeneric/p_enemy.c:190`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_enemy.c#L190) `boolean P_CheckMissileRange (mobj_t* actor)` -- P_CheckMissileRange
- `P_Move` (function) [`progs/doomgeneric/p_enemy.c:260`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_enemy.c#L260) `boolean P_Move (mobj_t*	actor)`
- `P_TryWalk` (function) [`progs/doomgeneric/p_enemy.c:337`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_enemy.c#L337) `boolean P_TryWalk (mobj_t* actor)` -- TryWalk Attempts to move actor on in its current (ob->moveangle) direction.
- `P_NewChaseDir` (function) [`progs/doomgeneric/p_enemy.c:351`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_enemy.c#L351) `void P_NewChaseDir (mobj_t*	actor)`
- `P_LookForPlayers` (function) [`progs/doomgeneric/p_enemy.c:487`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_enemy.c#L487) `boolean
P_LookForPlayers
( mobj_t*	actor,
  boolean	allaround )`
- `A_KeenDie` (function) [`progs/doomgeneric/p_enemy.c:551`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_enemy.c#L551) `void A_KeenDie (mobj_t* mo)` -- A_KeenDie DOOM II special, map 32.
- `A_Look` (function) [`progs/doomgeneric/p_enemy.c:589`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_enemy.c#L589) `void A_Look (mobj_t* actor)` -- A_Look Stay in state until a player is sighted.
- `A_Chase` (function) [`progs/doomgeneric/p_enemy.c:657`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_enemy.c#L657) `void A_Chase (mobj_t*	actor)` -- A_Chase Actor has a melee attack, so it tries to close as fast as possible
- `A_FaceTarget` (function) [`progs/doomgeneric/p_enemy.c:767`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_enemy.c#L767) `void A_FaceTarget (mobj_t* actor)` -- A_FaceTarget
- `A_PosAttack` (function) [`progs/doomgeneric/p_enemy.c:787`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_enemy.c#L787) `void A_PosAttack (mobj_t* actor)` -- A_PosAttack
- `A_SPosAttack` (function) [`progs/doomgeneric/p_enemy.c:806`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_enemy.c#L806) `void A_SPosAttack (mobj_t* actor)`
- `A_CPosAttack` (function) [`progs/doomgeneric/p_enemy.c:830`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_enemy.c#L830) `void A_CPosAttack (mobj_t* actor)`
- `A_CPosRefire` (function) [`progs/doomgeneric/p_enemy.c:850`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_enemy.c#L850) `void A_CPosRefire (mobj_t* actor)`
- `A_SpidRefire` (function) [`progs/doomgeneric/p_enemy.c:867`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_enemy.c#L867) `void A_SpidRefire (mobj_t* actor)`
- `A_BspiAttack` (function) [`progs/doomgeneric/p_enemy.c:883`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_enemy.c#L883) `void A_BspiAttack (mobj_t *actor)`
- `A_TroopAttack` (function) [`progs/doomgeneric/p_enemy.c:898`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_enemy.c#L898) `void A_TroopAttack (mobj_t* actor)` -- A_TroopAttack
- `A_SargAttack` (function) [`progs/doomgeneric/p_enemy.c:920`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_enemy.c#L920) `void A_SargAttack (mobj_t* actor)`
- `A_HeadAttack` (function) [`progs/doomgeneric/p_enemy.c:935`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_enemy.c#L935) `void A_HeadAttack (mobj_t* actor)`
- `A_CyberAttack` (function) [`progs/doomgeneric/p_enemy.c:954`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_enemy.c#L954) `void A_CyberAttack (mobj_t* actor)`
- `A_BruisAttack` (function) [`progs/doomgeneric/p_enemy.c:964`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_enemy.c#L964) `void A_BruisAttack (mobj_t* actor)`
- `A_SkelMissile` (function) [`progs/doomgeneric/p_enemy.c:987`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_enemy.c#L987) `void A_SkelMissile (mobj_t* actor)` -- A_SkelMissile
- `A_Tracer` (function) [`progs/doomgeneric/p_enemy.c:1006`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_enemy.c#L1006) `void A_Tracer (mobj_t* actor)`
- `A_SkelWhoosh` (function) [`progs/doomgeneric/p_enemy.c:1078`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_enemy.c#L1078) `void A_SkelWhoosh (mobj_t*	actor)`
- `A_SkelFist` (function) [`progs/doomgeneric/p_enemy.c:1086`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_enemy.c#L1086) `void A_SkelFist (mobj_t*	actor)`
- `PIT_VileCheck` (function) [`progs/doomgeneric/p_enemy.c:1114`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_enemy.c#L1114) `boolean PIT_VileCheck (mobj_t*	thing)`
- `A_VileChase` (function) [`progs/doomgeneric/p_enemy.c:1152`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_enemy.c#L1152) `void A_VileChase (mobj_t* actor)` -- A_VileChase Check for ressurecting a body
- `A_VileStart` (function) [`progs/doomgeneric/p_enemy.c:1218`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_enemy.c#L1218) `void A_VileStart (mobj_t* actor)` -- A_VileStart
- `A_StartFire` (function) [`progs/doomgeneric/p_enemy.c:1230`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_enemy.c#L1230) `void A_StartFire (mobj_t* actor)`
- `A_FireCrackle` (function) [`progs/doomgeneric/p_enemy.c:1236`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_enemy.c#L1236) `void A_FireCrackle (mobj_t* actor)`
- `A_Fire` (function) [`progs/doomgeneric/p_enemy.c:1242`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_enemy.c#L1242) `void A_Fire (mobj_t* actor)`
- `A_VileTarget` (function) [`progs/doomgeneric/p_enemy.c:1273`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_enemy.c#L1273) `void A_VileTarget (mobj_t*	actor)` -- A_VileTarget Spawn the hellfire
- `A_VileAttack` (function) [`progs/doomgeneric/p_enemy.c:1298`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_enemy.c#L1298) `void A_VileAttack (mobj_t* actor)` -- A_VileAttack
- `A_FatRaise` (function) [`progs/doomgeneric/p_enemy.c:1339`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_enemy.c#L1339) `void A_FatRaise (mobj_t *actor)`
- `A_FatAttack1` (function) [`progs/doomgeneric/p_enemy.c:1346`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_enemy.c#L1346) `void A_FatAttack1 (mobj_t* actor)`
- `A_FatAttack2` (function) [`progs/doomgeneric/p_enemy.c:1366`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_enemy.c#L1366) `void A_FatAttack2 (mobj_t* actor)`
- `A_FatAttack3` (function) [`progs/doomgeneric/p_enemy.c:1385`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_enemy.c#L1385) `void A_FatAttack3 (mobj_t*	actor)`
- `A_SkullAttack` (function) [`progs/doomgeneric/p_enemy.c:1415`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_enemy.c#L1415) `void A_SkullAttack (mobj_t* actor)`
- `A_PainShootSkull` (function) [`progs/doomgeneric/p_enemy.c:1446`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_enemy.c#L1446) `void
A_PainShootSkull
( mobj_t*	actor,
  angle_t	angle )`
- `A_PainAttack` (function) [`progs/doomgeneric/p_enemy.c:1508`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_enemy.c#L1508) `void A_PainAttack (mobj_t* actor)` -- A_PainAttack Spawn a lost soul and launch it at the target
- `A_PainDie` (function) [`progs/doomgeneric/p_enemy.c:1518`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_enemy.c#L1518) `void A_PainDie (mobj_t* actor)`
- `A_Scream` (function) [`progs/doomgeneric/p_enemy.c:1531`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_enemy.c#L1531) `void A_Scream (mobj_t* actor)`
- `A_XScream` (function) [`progs/doomgeneric/p_enemy.c:1568`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_enemy.c#L1568) `void A_XScream (mobj_t* actor)`
- `A_Pain` (function) [`progs/doomgeneric/p_enemy.c:1573`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_enemy.c#L1573) `void A_Pain (mobj_t* actor)`
- `A_Fall` (function) [`progs/doomgeneric/p_enemy.c:1581`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_enemy.c#L1581) `void A_Fall (mobj_t *actor)`
- `A_Explode` (function) [`progs/doomgeneric/p_enemy.c:1594`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_enemy.c#L1594) `void A_Explode (mobj_t* thingy)` -- A_Explode
- `CheckBossEnd` (function) [`progs/doomgeneric/p_enemy.c:1605`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_enemy.c#L1605) `static boolean CheckBossEnd(mobjtype_t motype)`
- `A_BossDeath` (function) [`progs/doomgeneric/p_enemy.c:1656`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_enemy.c#L1656) `void A_BossDeath (mobj_t* mo)` -- A_BossDeath Possibly trigger special effects if on first boss level
- `A_Hoof` (function) [`progs/doomgeneric/p_enemy.c:1757`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_enemy.c#L1757) `void A_Hoof (mobj_t* mo)`
- `A_Metal` (function) [`progs/doomgeneric/p_enemy.c:1763`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_enemy.c#L1763) `void A_Metal (mobj_t* mo)`
- `A_BabyMetal` (function) [`progs/doomgeneric/p_enemy.c:1769`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_enemy.c#L1769) `void A_BabyMetal (mobj_t* mo)`
- `A_OpenShotgun2` (function) [`progs/doomgeneric/p_enemy.c:1776`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_enemy.c#L1776) `void
A_OpenShotgun2
( player_t*	player,
  pspdef_t*	psp )`
- `A_LoadShotgun2` (function) [`progs/doomgeneric/p_enemy.c:1784`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_enemy.c#L1784) `void
A_LoadShotgun2
( player_t*	player,
  pspdef_t*	psp )`
- `A_ReFire` (function) [`progs/doomgeneric/p_enemy.c:1792`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_enemy.c#L1792) `void A_ReFire ( player_t* player, pspdef_t* psp );`
- `A_CloseShotgun2` (function) [`progs/doomgeneric/p_enemy.c:1797`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_enemy.c#L1797) `void
A_CloseShotgun2
( player_t*	player,
  pspdef_t*	psp )`
- `A_BrainAwake` (function) [`progs/doomgeneric/p_enemy.c:1811`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_enemy.c#L1811) `void A_BrainAwake (mobj_t* mo)`
- `A_BrainPain` (function) [`progs/doomgeneric/p_enemy.c:1841`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_enemy.c#L1841) `void A_BrainPain (mobj_t*	mo)`
- `A_BrainScream` (function) [`progs/doomgeneric/p_enemy.c:1847`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_enemy.c#L1847) `void A_BrainScream (mobj_t*	mo)`
- `A_BrainExplode` (function) [`progs/doomgeneric/p_enemy.c:1873`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_enemy.c#L1873) `void A_BrainExplode (mobj_t* mo)`
- `A_BrainDie` (function) [`progs/doomgeneric/p_enemy.c:1894`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_enemy.c#L1894) `void A_BrainDie (mobj_t*	mo)`
- `A_BrainSpit` (function) [`progs/doomgeneric/p_enemy.c:1899`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_enemy.c#L1899) `void A_BrainSpit (mobj_t*	mo)`
- `A_SpawnSound` (function) [`progs/doomgeneric/p_enemy.c:1928`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_enemy.c#L1928) `void A_SpawnSound (mobj_t* mo)` -- travelling cube sound
- `A_SpawnFly` (function) [`progs/doomgeneric/p_enemy.c:1934`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_enemy.c#L1934) `void A_SpawnFly (mobj_t* mo)`
- `A_PlayerScream` (function) [`progs/doomgeneric/p_enemy.c:1992`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_enemy.c#L1992) `void A_PlayerScream (mobj_t* mo)`

## progs/doomgeneric/p_floor.c
Depends on: [`progs/doomgeneric/doomdef.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/doomdef.h), [`progs/doomgeneric/doomstat.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/doomstat.h), [`progs/doomgeneric/p_local.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_local.h), [`progs/doomgeneric/r_state.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/r_state.h), [`progs/doomgeneric/s_sound.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/s_sound.h), [`progs/doomgeneric/sounds.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/sounds.h), [`progs/doomgeneric/z_zone.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/z_zone.h)
- `T_MovePlane` (function) [`progs/doomgeneric/p_floor.c:42`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_floor.c#L42) `result_e
T_MovePlane
( sector_t*	sector,
  fixed_t	speed,
  fixed_t	dest,
  boolean	crush,
  int	...`
- `T_MoveFloor` (function) [`progs/doomgeneric/p_floor.c:202`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_floor.c#L202) `void T_MoveFloor(floormove_t* floor)` -- MOVE A FLOOR TO IT'S DESTINATION (UP OR DOWN)
- `EV_DoFloor` (function) [`progs/doomgeneric/p_floor.c:251`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_floor.c#L251) `int
EV_DoFloor
( line_t*	line,
  floor_e	floortype )`
- `EV_BuildStairs` (function) [`progs/doomgeneric/p_floor.c:444`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_floor.c#L444) `int
EV_BuildStairs
( line_t*	line,
  stair_e	type )`

## progs/doomgeneric/p_inter.c
Depends on: [`progs/doomgeneric/am_map.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/am_map.h), [`progs/doomgeneric/deh_main.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/deh_main.h), [`progs/doomgeneric/deh_misc.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/deh_misc.h), [`progs/doomgeneric/doomdef.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/doomdef.h), [`progs/doomgeneric/doomstat.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/doomstat.h), [`progs/doomgeneric/dstrings.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/dstrings.h), [`progs/doomgeneric/i_system.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_system.h), [`progs/doomgeneric/m_random.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/m_random.h), [`progs/doomgeneric/p_inter.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_inter.h), [`progs/doomgeneric/p_local.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_local.h), [`progs/doomgeneric/s_sound.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/s_sound.h), [`progs/doomgeneric/sounds.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/sounds.h)
- `P_GiveAmmo` (function) [`progs/doomgeneric/p_inter.c:66`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_inter.c#L66) `boolean
P_GiveAmmo
( player_t*	player,
  ammotype_t	ammo,
  int		num )`
- `P_GiveWeapon` (function) [`progs/doomgeneric/p_inter.c:160`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_inter.c#L160) `boolean
P_GiveWeapon
( player_t*	player,
  weapontype_t	weapon,
  boolean	dropped )`
- `P_GiveBody` (function) [`progs/doomgeneric/p_inter.c:223`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_inter.c#L223) `boolean
P_GiveBody
( player_t*	player,
  int		num )`
- `P_GiveArmor` (function) [`progs/doomgeneric/p_inter.c:246`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_inter.c#L246) `boolean
P_GiveArmor
( player_t*	player,
  int		armortype )`
- `P_GiveCard` (function) [`progs/doomgeneric/p_inter.c:268`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_inter.c#L268) `void
P_GiveCard
( player_t*	player,
  card_t	card )`
- `P_GivePower` (function) [`progs/doomgeneric/p_inter.c:284`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_inter.c#L284) `boolean
P_GivePower
( player_t*	player,
  int /*powertype_t*/	power )`
- `P_TouchSpecialThing` (function) [`progs/doomgeneric/p_inter.c:333`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_inter.c#L333) `void
P_TouchSpecialThing
( mobj_t*	special,
  mobj_t*	toucher )`
- `P_KillMobj` (function) [`progs/doomgeneric/p_inter.c:666`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_inter.c#L666) `void
P_KillMobj
( mobj_t*	source,
  mobj_t*	target )`
- `P_DamageMobj` (function) [`progs/doomgeneric/p_inter.c:779`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_inter.c#L779) `void
P_DamageMobj
( mobj_t*	target,
  mobj_t*	inflictor,
  mobj_t*	source,
  int 		damage )`

## progs/doomgeneric/p_lights.c
Depends on: [`progs/doomgeneric/doomdef.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/doomdef.h), [`progs/doomgeneric/m_random.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/m_random.h), [`progs/doomgeneric/p_local.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_local.h), [`progs/doomgeneric/r_state.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/r_state.h), [`progs/doomgeneric/z_zone.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/z_zone.h)
- `T_FireFlicker` (function) [`progs/doomgeneric/p_lights.c:39`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_lights.c#L39) `void T_FireFlicker (fireflicker_t* flick)` -- T_FireFlicker
- `P_SpawnFireFlicker` (function) [`progs/doomgeneric/p_lights.c:61`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_lights.c#L61) `void P_SpawnFireFlicker (sector_t*	sector)` -- P_SpawnFireFlicker
- `T_LightFlash` (function) [`progs/doomgeneric/p_lights.c:91`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_lights.c#L91) `void T_LightFlash (lightflash_t* flash)` -- T_LightFlash Do flashing lights.
- `P_SpawnLightFlash` (function) [`progs/doomgeneric/p_lights.c:117`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_lights.c#L117) `void P_SpawnLightFlash (sector_t*	sector)` -- P_SpawnLightFlash After the map has been loaded, scan each sector for specials that spawn thinkers
- `T_StrobeFlash` (function) [`progs/doomgeneric/p_lights.c:148`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_lights.c#L148) `void T_StrobeFlash (strobe_t*		flash)` -- T_StrobeFlash
- `P_SpawnStrobeFlash` (function) [`progs/doomgeneric/p_lights.c:174`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_lights.c#L174) `void
P_SpawnStrobeFlash
( sector_t*	sector,
  int		fastOrSlow,
  int		inSync )`
- `EV_StartLightStrobing` (function) [`progs/doomgeneric/p_lights.c:208`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_lights.c#L208) `void EV_StartLightStrobing(line_t*	line)` -- Start strobing lights (usually from a trigger)
- `EV_TurnTagLightsOff` (function) [`progs/doomgeneric/p_lights.c:229`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_lights.c#L229) `void EV_TurnTagLightsOff(line_t* line)` -- TURN LINE'S TAG LIGHTS OFF
- `EV_LightTurnOn` (function) [`progs/doomgeneric/p_lights.c:264`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_lights.c#L264) `void
EV_LightTurnOn
( line_t*	line,
  int		bright )`
- `T_Glow` (function) [`progs/doomgeneric/p_lights.c:307`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_lights.c#L307) `void T_Glow(glow_t*	g)`
- `P_SpawnGlowingLight` (function) [`progs/doomgeneric/p_lights.c:334`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_lights.c#L334) `void P_SpawnGlowingLight(sector_t*	sector)`

## progs/doomgeneric/p_local.h
Depends on: [`progs/doomgeneric/p_spec.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_spec.h), [`progs/doomgeneric/r_local.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/r_local.h)
Imported by: [`progs/doomgeneric/am_map.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/am_map.c), [`progs/doomgeneric/g_game.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/g_game.c), [`progs/doomgeneric/p_ceilng.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_ceilng.c), [`progs/doomgeneric/p_doors.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_doors.c), [`progs/doomgeneric/p_enemy.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_enemy.c), [`progs/doomgeneric/p_floor.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_floor.c), [`progs/doomgeneric/p_inter.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_inter.c), [`progs/doomgeneric/p_lights.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_lights.c), [`progs/doomgeneric/p_map.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_map.c), [`progs/doomgeneric/p_maputl.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_maputl.c), [`progs/doomgeneric/p_mobj.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_mobj.c), [`progs/doomgeneric/p_plats.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_plats.c), [`progs/doomgeneric/p_pspr.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_pspr.c), [`progs/doomgeneric/p_saveg.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_saveg.c), [`progs/doomgeneric/p_setup.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_setup.c), [`progs/doomgeneric/p_sight.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_sight.c), [`progs/doomgeneric/p_spec.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_spec.c), [`progs/doomgeneric/p_switch.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_switch.c), [`progs/doomgeneric/p_telept.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_telept.c), [`progs/doomgeneric/p_tick.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_tick.c), [`progs/doomgeneric/p_user.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_user.c), [`progs/doomgeneric/r_data.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/r_data.c), [`progs/doomgeneric/s_sound.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/s_sound.c), [`progs/doomgeneric/st_stuff.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/st_stuff.c)
- `P_InitThinkers` (function) [`progs/doomgeneric/p_local.h:70`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_local.h#L70) `void P_InitThinkers (void);`
- `P_AddThinker` (function) [`progs/doomgeneric/p_local.h:71`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_local.h#L71) `void P_AddThinker (thinker_t* thinker);`
- `P_RemoveThinker` (function) [`progs/doomgeneric/p_local.h:72`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_local.h#L72) `void P_RemoveThinker (thinker_t* thinker);`
- `P_SetupPsprites` (function) [`progs/doomgeneric/p_local.h:78`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_local.h#L78) `void P_SetupPsprites (player_t* curplayer);` -- P_PSPR
- `P_MovePsprites` (function) [`progs/doomgeneric/p_local.h:79`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_local.h#L79) `void P_MovePsprites (player_t* curplayer);`
- `P_DropWeapon` (function) [`progs/doomgeneric/p_local.h:80`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_local.h#L80) `void P_DropWeapon (player_t* player);`
- `P_PlayerThink` (function) [`progs/doomgeneric/p_local.h:86`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_local.h#L86) `void P_PlayerThink (player_t* player);` -- P_USER
- `P_RespawnSpecials` (function) [`progs/doomgeneric/p_local.h:104`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_local.h#L104) `void P_RespawnSpecials (void);`
- `P_SpawnMobj` (function) [`progs/doomgeneric/p_local.h:107`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_local.h#L107) `mobj_t* P_SpawnMobj ( fixed_t x, fixed_t y, fixed_t z, mobjtype_t type );`
- `P_RemoveMobj` (function) [`progs/doomgeneric/p_local.h:113`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_local.h#L113) `void P_RemoveMobj (mobj_t* th);`
- `P_SubstNullMobj` (function) [`progs/doomgeneric/p_local.h:114`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_local.h#L114) `mobj_t* P_SubstNullMobj (mobj_t* th);`
- `P_MobjThinker` (function) [`progs/doomgeneric/p_local.h:116`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_local.h#L116) `void P_MobjThinker (mobj_t* mobj);`
- `P_SpawnPuff` (function) [`progs/doomgeneric/p_local.h:118`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_local.h#L118) `void P_SpawnPuff (fixed_t x, fixed_t y, fixed_t z);`
- `P_SpawnBlood` (function) [`progs/doomgeneric/p_local.h:119`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_local.h#L119) `void P_SpawnBlood (fixed_t x, fixed_t y, fixed_t z, int damage);`
- `P_SpawnMissile` (function) [`progs/doomgeneric/p_local.h:120`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_local.h#L120) `mobj_t* P_SpawnMissile (mobj_t* source, mobj_t* dest, mobjtype_t type);`
- `P_SpawnPlayerMissile` (function) [`progs/doomgeneric/p_local.h:121`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_local.h#L121) `void P_SpawnPlayerMissile (mobj_t* source, mobjtype_t type);`
- `P_NoiseAlert` (function) [`progs/doomgeneric/p_local.h:127`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_local.h#L127) `void P_NoiseAlert (mobj_t* target, mobj_t* emmiter);` -- P_ENEMY
- `P_AproxDistance` (function) [`progs/doomgeneric/p_local.h:162`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_local.h#L162) `fixed_t P_AproxDistance (fixed_t dx, fixed_t dy);`
- `P_PointOnLineSide` (function) [`progs/doomgeneric/p_local.h:163`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_local.h#L163) `int P_PointOnLineSide (fixed_t x, fixed_t y, line_t* line);`
- `P_PointOnDivlineSide` (function) [`progs/doomgeneric/p_local.h:164`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_local.h#L164) `int P_PointOnDivlineSide (fixed_t x, fixed_t y, divline_t* line);`
- `P_MakeDivline` (function) [`progs/doomgeneric/p_local.h:165`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_local.h#L165) `void P_MakeDivline (line_t* li, divline_t* dl);`
- `P_InterceptVector` (function) [`progs/doomgeneric/p_local.h:166`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_local.h#L166) `fixed_t P_InterceptVector (divline_t* v2, divline_t* v1);`
- `P_BoxOnLineSide` (function) [`progs/doomgeneric/p_local.h:167`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_local.h#L167) `int P_BoxOnLineSide (fixed_t* tmbox, line_t* ld);`
- `P_LineOpening` (function) [`progs/doomgeneric/p_local.h:174`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_local.h#L174) `void P_LineOpening (line_t* linedef);`
- `P_UnsetThingPosition` (function) [`progs/doomgeneric/p_local.h:194`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_local.h#L194) `void P_UnsetThingPosition (mobj_t* thing);`
- `P_SetThingPosition` (function) [`progs/doomgeneric/p_local.h:195`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_local.h#L195) `void P_SetThingPosition (mobj_t* thing);`
- `P_SlideMove` (function) [`progs/doomgeneric/p_local.h:228`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_local.h#L228) `void P_SlideMove (mobj_t* mo);`
- `P_UseLines` (function) [`progs/doomgeneric/p_local.h:230`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_local.h#L230) `void P_UseLines (player_t* player);`
- `P_AimLineAttack` (function) [`progs/doomgeneric/p_local.h:237`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_local.h#L237) `fixed_t P_AimLineAttack ( mobj_t* t1, angle_t angle, fixed_t distance );`
- `P_LineAttack` (function) [`progs/doomgeneric/p_local.h:243`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_local.h#L243) `void P_LineAttack ( mobj_t* t1, angle_t angle, fixed_t distance, fixed_t slope, int damage );`
- `P_RadiusAttack` (function) [`progs/doomgeneric/p_local.h:251`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_local.h#L251) `void P_RadiusAttack ( mobj_t* spot, mobj_t* source, int damage );`
- `P_TouchSpecialThing` (function) [`progs/doomgeneric/p_local.h:279`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_local.h#L279) `void P_TouchSpecialThing ( mobj_t* special, mobj_t* toucher );`
- `P_DamageMobj` (function) [`progs/doomgeneric/p_local.h:284`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_local.h#L284) `void P_DamageMobj ( mobj_t* target, mobj_t* inflictor, mobj_t* source, int damage );`

## progs/doomgeneric/p_map.c
Depends on: [`progs/doomgeneric/deh_misc.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/deh_misc.h), [`progs/doomgeneric/doomdef.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/doomdef.h), [`progs/doomgeneric/doomstat.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/doomstat.h), [`progs/doomgeneric/i_system.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_system.h), [`progs/doomgeneric/m_argv.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/m_argv.h), [`progs/doomgeneric/m_bbox.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/m_bbox.h), [`progs/doomgeneric/m_misc.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/m_misc.h), [`progs/doomgeneric/m_random.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/m_random.h), [`progs/doomgeneric/p_local.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_local.h), [`progs/doomgeneric/r_state.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/r_state.h), [`progs/doomgeneric/s_sound.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/s_sound.h), [`progs/doomgeneric/sounds.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/sounds.h)
- `PIT_StompThing` (function) [`progs/doomgeneric/p_map.c:97`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_map.c#L97) `boolean PIT_StompThing (mobj_t* thing)` -- PIT_StompThing
- `P_TeleportMove` (function) [`progs/doomgeneric/p_map.c:131`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_map.c#L131) `boolean
P_TeleportMove
( mobj_t*	thing,
  fixed_t	x,
  fixed_t	y )`
- `PIT_CheckLine` (function) [`progs/doomgeneric/p_map.c:206`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_map.c#L206) `boolean PIT_CheckLine (line_t* ld)` -- PIT_CheckLine Adjusts tmfloorz and tmceilingz as lines are contacted
- `PIT_CheckThing` (function) [`progs/doomgeneric/p_map.c:275`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_map.c#L275) `boolean PIT_CheckThing (mobj_t* thing)` -- PIT_CheckThing
- `P_CheckPosition` (function) [`progs/doomgeneric/p_map.c:402`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_map.c#L402) `boolean
P_CheckPosition
( mobj_t*	thing,
  fixed_t	x,
  fixed_t	y )`
- `P_TryMove` (function) [`progs/doomgeneric/p_map.c:478`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_map.c#L478) `boolean
P_TryMove
( mobj_t*	thing,
  fixed_t	x,
  fixed_t	y )`
- `P_ThingHeightClip` (function) [`progs/doomgeneric/p_map.c:557`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_map.c#L557) `boolean P_ThingHeightClip (mobj_t* thing)` -- P_ThingHeightClip Takes a valid thing and adjusts the thing->floorz, thing->ceilingz, and possibly thing->z.
- `P_HitSlideLine` (function) [`progs/doomgeneric/p_map.c:611`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_map.c#L611) `void P_HitSlideLine (line_t* ld)` -- P_HitSlideLine Adjusts the xmove / ymove so that the next move will slide along the wall.
- `PTR_SlideTraverse` (function) [`progs/doomgeneric/p_map.c:663`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_map.c#L663) `boolean PTR_SlideTraverse (intercept_t* in)` -- PTR_SlideTraverse
- `P_SlideMove` (function) [`progs/doomgeneric/p_map.c:722`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_map.c#L722) `void P_SlideMove (mobj_t* mo)` -- P_SlideMove The momx / momy move is bad, so try to slide along a wall.
- `PTR_AimTraverse` (function) [`progs/doomgeneric/p_map.c:843`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_map.c#L843) `boolean
PTR_AimTraverse (intercept_t* in)`
- `PTR_ShootTraverse` (function) [`progs/doomgeneric/p_map.c:928`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_map.c#L928) `boolean PTR_ShootTraverse (intercept_t* in)` -- PTR_ShootTraverse
- `P_AimLineAttack` (function) [`progs/doomgeneric/p_map.c:1068`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_map.c#L1068) `fixed_t
P_AimLineAttack
( mobj_t*	t1,
  angle_t	angle,
  fixed_t	distance )`
- `P_LineAttack` (function) [`progs/doomgeneric/p_map.c:1110`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_map.c#L1110) `void
P_LineAttack
( mobj_t*	t1,
  angle_t	angle,
  fixed_t	distance,
  fixed_t	slope,
  int		dama...`
- `PTR_UseTraverse` (function) [`progs/doomgeneric/p_map.c:1142`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_map.c#L1142) `boolean	PTR_UseTraverse (intercept_t* in)`
- `P_UseLines` (function) [`progs/doomgeneric/p_map.c:1177`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_map.c#L1177) `void P_UseLines (player_t*	player)` -- P_UseLines Looks for special lines in front of the player to activate.
- `PIT_RadiusAttack` (function) [`progs/doomgeneric/p_map.c:1211`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_map.c#L1211) `boolean PIT_RadiusAttack (mobj_t* thing)` -- PIT_RadiusAttack "bombsource" is the creature that caused the explosion at "bombspot".
- `P_RadiusAttack` (function) [`progs/doomgeneric/p_map.c:1253`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_map.c#L1253) `void
P_RadiusAttack
( mobj_t*	spot,
  mobj_t*	source,
  int		damage )`
- `PIT_ChangeSector` (function) [`progs/doomgeneric/p_map.c:1304`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_map.c#L1304) `boolean PIT_ChangeSector (mobj_t*	thing)` -- PIT_ChangeSector
- `P_ChangeSector` (function) [`progs/doomgeneric/p_map.c:1368`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_map.c#L1368) `boolean
P_ChangeSector
( sector_t*	sector,
  boolean	crunch )`
- `SpechitOverrun` (function) [`progs/doomgeneric/p_map.c:1391`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_map.c#L1391) `static void SpechitOverrun(line_t *ld)`

## progs/doomgeneric/p_maputl.c
Depends on: [`progs/doomgeneric/doomdef.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/doomdef.h), [`progs/doomgeneric/doomstat.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/doomstat.h), [`progs/doomgeneric/m_bbox.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/m_bbox.h), [`progs/doomgeneric/p_local.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_local.h), [`progs/doomgeneric/r_state.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/r_state.h)
- `P_AproxDistance` (function) [`progs/doomgeneric/p_maputl.c:44`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_maputl.c#L44) `fixed_t
P_AproxDistance
( fixed_t	dx,
  fixed_t	dy )`
- `P_PointOnLineSide` (function) [`progs/doomgeneric/p_maputl.c:61`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_maputl.c#L61) `int
P_PointOnLineSide
( fixed_t	x,
  fixed_t	y,
  line_t*	line )`
- `P_BoxOnLineSide` (function) [`progs/doomgeneric/p_maputl.c:105`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_maputl.c#L105) `int
P_BoxOnLineSide
( fixed_t*	tmbox,
  line_t*	ld )`
- `P_PointOnDivlineSide` (function) [`progs/doomgeneric/p_maputl.c:156`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_maputl.c#L156) `int
P_PointOnDivlineSide
( fixed_t	x,
  fixed_t	y,
  divline_t*	line )`
- `P_MakeDivline` (function) [`progs/doomgeneric/p_maputl.c:206`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_maputl.c#L206) `void
P_MakeDivline
( line_t*	li,
  divline_t*	dl )`
- `P_InterceptVector` (function) [`progs/doomgeneric/p_maputl.c:226`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_maputl.c#L226) `fixed_t
P_InterceptVector
( divline_t*	v2,
  divline_t*	v1 )`
- `P_LineOpening` (function) [`progs/doomgeneric/p_maputl.c:295`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_maputl.c#L295) `void P_LineOpening (line_t* linedef)`
- `P_UnsetThingPosition` (function) [`progs/doomgeneric/p_maputl.c:342`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_maputl.c#L342) `void P_UnsetThingPosition (mobj_t* thing)` -- P_UnsetThingPosition Unlinks a thing from block map and sectors.
- `P_SetThingPosition` (function) [`progs/doomgeneric/p_maputl.c:391`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_maputl.c#L391) `void
P_SetThingPosition (mobj_t* thing)`
- `P_BlockLinesIterator` (function) [`progs/doomgeneric/p_maputl.c:467`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_maputl.c#L467) `boolean
P_BlockLinesIterator
( int			x,
  int			y,
  boolean(*func)(line_t*) )`
- `P_BlockThingsIterator` (function) [`progs/doomgeneric/p_maputl.c:508`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_maputl.c#L508) `boolean
P_BlockThingsIterator
( int			x,
  int			y,
  boolean(*func)(mobj_t*) )`
- `PIT_AddLineIntercepts` (function) [`progs/doomgeneric/p_maputl.c:559`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_maputl.c#L559) `boolean
PIT_AddLineIntercepts (line_t* ld)`
- `PIT_AddThingIntercepts` (function) [`progs/doomgeneric/p_maputl.c:614`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_maputl.c#L614) `boolean PIT_AddThingIntercepts (mobj_t* thing)` -- PIT_AddThingIntercepts
- `P_TraverseIntercepts` (function) [`progs/doomgeneric/p_maputl.c:682`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_maputl.c#L682) `boolean
P_TraverseIntercepts
( traverser_t	func,
  fixed_t	maxfrac )`
- `InterceptsMemoryOverrun` (function) [`progs/doomgeneric/p_maputl.c:782`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_maputl.c#L782) `static void InterceptsMemoryOverrun(int location, int value)`
- `InterceptsOverrun` (function) [`progs/doomgeneric/p_maputl.c:827`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_maputl.c#L827) `static void InterceptsOverrun(int num_intercepts, intercept_t *intercept)`
- `P_PathTraverse` (function) [`progs/doomgeneric/p_maputl.c:861`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_maputl.c#L861) `boolean
P_PathTraverse
( fixed_t		x1,
  fixed_t		y1,
  fixed_t		x2,
  fixed_t		y2,
  int			flags,...`

## progs/doomgeneric/p_mobj.c
Depends on: [`progs/doomgeneric/doomdef.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/doomdef.h), [`progs/doomgeneric/doomstat.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/doomstat.h), [`progs/doomgeneric/hu_stuff.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/hu_stuff.h), [`progs/doomgeneric/i_system.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_system.h), [`progs/doomgeneric/m_random.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/m_random.h), [`progs/doomgeneric/p_local.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_local.h), [`progs/doomgeneric/s_sound.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/s_sound.h), [`progs/doomgeneric/sounds.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/sounds.h), [`progs/doomgeneric/st_stuff.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/st_stuff.h), [`progs/doomgeneric/z_zone.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/z_zone.h)
- `G_PlayerReborn` (function) [`progs/doomgeneric/p_mobj.c:37`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_mobj.c#L37) `void G_PlayerReborn (int player);`
- `P_SetMobjState` (function) [`progs/doomgeneric/p_mobj.c:48`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_mobj.c#L48) `boolean
P_SetMobjState
( mobj_t*	mobj,
  statenum_t	state )`
- `P_ExplodeMissile` (function) [`progs/doomgeneric/p_mobj.c:84`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_mobj.c#L84) `void P_ExplodeMissile (mobj_t* mo)` -- P_ExplodeMissile
- `P_XYMovement` (function) [`progs/doomgeneric/p_mobj.c:108`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_mobj.c#L108) `void P_XYMovement (mobj_t* mo)`
- `P_ZMovement` (function) [`progs/doomgeneric/p_mobj.c:240`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_mobj.c#L240) `void P_ZMovement (mobj_t* mo)` -- P_ZMovement
- `P_NightmareRespawn` (function) [`progs/doomgeneric/p_mobj.c:383`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_mobj.c#L383) `void
P_NightmareRespawn (mobj_t* mobj)`
- `P_MobjThinker` (function) [`progs/doomgeneric/p_mobj.c:441`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_mobj.c#L441) `void P_MobjThinker (mobj_t* mobj)` -- P_MobjThinker
- `P_SpawnMobj` (function) [`progs/doomgeneric/p_mobj.c:506`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_mobj.c#L506) `mobj_t*
P_SpawnMobj
( fixed_t	x,
  fixed_t	y,
  fixed_t	z,
  mobjtype_t	type )`
- `P_RemoveMobj` (function) [`progs/doomgeneric/p_mobj.c:572`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_mobj.c#L572) `void P_RemoveMobj (mobj_t* mobj)`
- `P_RespawnSpecials` (function) [`progs/doomgeneric/p_mobj.c:604`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_mobj.c#L604) `void P_RespawnSpecials (void)` -- P_RespawnSpecials
- `P_SpawnPlayer` (function) [`progs/doomgeneric/p_mobj.c:668`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_mobj.c#L668) `void P_SpawnPlayer (mapthing_t* mthing)` -- P_SpawnPlayer Called when a player is spawned on the level.
- `P_SpawnMapThing` (function) [`progs/doomgeneric/p_mobj.c:739`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_mobj.c#L739) `void P_SpawnMapThing (mapthing_t* mthing)` -- P_SpawnMapThing The fields of the mapthing should already be in host byte order.
- `P_SpawnPuff` (function) [`progs/doomgeneric/p_mobj.c:851`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_mobj.c#L851) `void
P_SpawnPuff
( fixed_t	x,
  fixed_t	y,
  fixed_t	z )`
- `P_SpawnBlood` (function) [`progs/doomgeneric/p_mobj.c:878`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_mobj.c#L878) `void
P_SpawnBlood
( fixed_t	x,
  fixed_t	y,
  fixed_t	z,
  int		damage )`
- `P_CheckMissileSpawn` (function) [`progs/doomgeneric/p_mobj.c:907`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_mobj.c#L907) `void P_CheckMissileSpawn (mobj_t* th)` -- P_CheckMissileSpawn Moves the missile forward a bit and possibly explodes it right there.
- `P_SubstNullMobj` (function) [`progs/doomgeneric/p_mobj.c:929`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_mobj.c#L929) `mobj_t *P_SubstNullMobj(mobj_t *mobj)`
- `P_SpawnMissile` (function) [`progs/doomgeneric/p_mobj.c:950`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_mobj.c#L950) `mobj_t*
P_SpawnMissile
( mobj_t*	source,
  mobj_t*	dest,
  mobjtype_t	type )`
- `P_SpawnPlayerMissile` (function) [`progs/doomgeneric/p_mobj.c:996`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_mobj.c#L996) `void
P_SpawnPlayerMissile
( mobj_t*	source,
  mobjtype_t	type )`

## progs/doomgeneric/p_plats.c
Depends on: [`progs/doomgeneric/doomdef.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/doomdef.h), [`progs/doomgeneric/doomstat.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/doomstat.h), [`progs/doomgeneric/i_system.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/i_system.h), [`progs/doomgeneric/m_random.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/m_random.h), [`progs/doomgeneric/p_local.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_local.h), [`progs/doomgeneric/r_state.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/r_state.h), [`progs/doomgeneric/s_sound.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/s_sound.h), [`progs/doomgeneric/sounds.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/sounds.h), [`progs/doomgeneric/z_zone.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/z_zone.h)
- `T_PlatRaise` (function) [`progs/doomgeneric/p_plats.c:45`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_plats.c#L45) `void T_PlatRaise(plat_t* plat)` -- Move a plat up and down
- `EV_DoPlat` (function) [`progs/doomgeneric/p_plats.c:129`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_plats.c#L129) `int
EV_DoPlat
( line_t*	line,
  plattype_e	type,
  int		amount )`
- `P_ActivateInStasis` (function) [`progs/doomgeneric/p_plats.c:248`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_plats.c#L248) `void P_ActivateInStasis(int tag)`
- `EV_StopPlat` (function) [`progs/doomgeneric/p_plats.c:263`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_plats.c#L263) `void EV_StopPlat(line_t* line)`
- `P_AddActivePlat` (function) [`progs/doomgeneric/p_plats.c:278`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_plats.c#L278) `void P_AddActivePlat(plat_t* plat)`
- `P_RemoveActivePlat` (function) [`progs/doomgeneric/p_plats.c:291`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/p_plats.c#L291) `void P_RemoveActivePlat(plat_t* plat)`


Next: [API_p13.md](Agent-API_p13)
