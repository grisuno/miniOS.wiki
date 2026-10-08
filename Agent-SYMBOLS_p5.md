# Symbols (page 5 of 24)
Previous: [SYMBOLS_p4.md](Agent-SYMBOLS_p4)

| Symbol | Kind | File:Line | Signature |
|--------|------|-----------|-----------|
| `panic_screen` | function | [`headers/kernel.h:580`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L580) | `void panic_screen(unsigned long vector, unsigned long err, unsigned long rip, unsigned long rsp, unsigned long rbp...` |
| `pcspk_get_volume` | function | [`headers/kernel.h:859`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L859) | `unsigned pcspk_get_volume(void);` |
| `pcspk_init` | function | [`headers/kernel.h:855`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L855) | `void pcspk_init(void);` |
| `pcspk_off` | function | [`headers/kernel.h:857`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L857) | `void pcspk_off(void);` |
| `pcspk_set_volume` | function | [`headers/kernel.h:858`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L858) | `void pcspk_set_volume(unsigned volume);` |
| `pcspk_tone` | function | [`headers/kernel.h:856`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L856) | `void pcspk_tone(unsigned freq);` |
| `pt_clone_user_empty` | function | [`headers/kernel.h:754`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L754) | `unsigned long pt_clone_user_empty(void);` |
| `pt_page_alloc` | function | [`headers/kernel.h:686`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L686) | `void *pt_page_alloc(void);` |
| `pt_page_free` | function | [`headers/kernel.h:687`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L687) | `void pt_page_free(void *ptr);` |
| `ramdisk_count` | function | [`headers/kernel.h:284`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L284) | `int ramdisk_count(void);` |
| `ramdisk_create` | function | [`headers/kernel.h:275`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L275) | `RDFile *ramdisk_create(const char *name, unsigned size);` |
| `ramdisk_delete` | function | [`headers/kernel.h:277`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L277) | `int ramdisk_delete(RDFile *f);` |
| `ramdisk_end` | variable | [`headers/kernel.h:830`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L830) | `extern char ramdisk_end[];` |
| `ramdisk_file_name` | function | [`headers/kernel.h:285`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L285) | `const char *ramdisk_file_name(int idx);` |
| `ramdisk_init` | function | [`headers/kernel.h:271`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L271) | `void ramdisk_init(void);` |
| `ramdisk_list` | function | [`headers/kernel.h:282`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L282) | `int ramdisk_list(RDFile **out, int max);` |
| `ramdisk_open` | function | [`headers/kernel.h:272`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L272) | `RDFile *ramdisk_open(const char *name);` |
| `ramdisk_read` | function | [`headers/kernel.h:273`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L273) | `int ramdisk_read(RDFile *f, void *buf, unsigned offset, unsigned len);` |
| `ramdisk_rename` | function | [`headers/kernel.h:281`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L281) | `int ramdisk_rename(const char *oldname, const char *newname);` |
| `ramdisk_resize` | function | [`headers/kernel.h:276`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L276) | `int ramdisk_resize(RDFile *f, unsigned newsize);` |
| `ramdisk_setup_from` | function | [`headers/kernel.h:283`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L283) | `void ramdisk_setup_from(void *data, unsigned size);` |
| `ramdisk_size` | variable | [`headers/kernel.h:831`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L831) | `extern char ramdisk_size[];` |
| `ramdisk_start` | variable | [`headers/kernel.h:829`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L829) | `extern char ramdisk_start[];` |
| `ramdisk_usage` | function | [`headers/kernel.h:287`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L287) | `void ramdisk_usage(unsigned *used, unsigned *cap, unsigned *max);` |
| `ramdisk_write` | function | [`headers/kernel.h:274`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L274) | `int ramdisk_write(RDFile *f, const void *buf, unsigned offset, unsigned len);` |
| `redirect_active` | function | [`headers/kernel.h:574`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L574) | `int redirect_active(void);` |
| `redirect_begin` | function | [`headers/kernel.h:567`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L567) | `int redirect_begin(void);` |
| `redirect_commit` | function | [`headers/kernel.h:568`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L568) | `int redirect_commit(const char *path, int append_mode);` |
| `redirect_discard` | function | [`headers/kernel.h:573`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L573) | `void redirect_discard(void);` |
| `redirect_pending` | function | [`headers/kernel.h:570`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L570) | `unsigned long redirect_pending(void);` |
| `redirect_resume` | function | [`headers/kernel.h:566`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L566) | `void redirect_resume(int was);` |
| `redirect_suspend` | function | [`headers/kernel.h:565`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L565) | `int redirect_suspend(void);` |
| `redirect_take` | function | [`headers/kernel.h:569`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L569) | `char *redirect_take(unsigned long *len_out);` |
| `redirect_take_into` | function | [`headers/kernel.h:571`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L571) | `unsigned long redirect_take_into(char *dst, unsigned long cap, unsigned long *len_out);` |
| `refused` | function | [`headers/kernel.h:768`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L768) | `* refused (see kernel/mm/paging.c for the fail-closed list). */ unsigned long kmm_map_device(unsigned long phys...` |
| `register_libc_symbols` | function | [`headers/kernel.h:627`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L627) | `void register_libc_symbols(void);` |
| `rtc_read_tod` | function | [`headers/kernel.h:862`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L862) | `int rtc_read_tod(int *hour, int *min, int *sec);` |
| `sb_capture_row0` | function | [`headers/kernel.h:121`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L121) | `void sb_capture_row0(void);` |
| `sb_get_char` | function | [`headers/kernel.h:125`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L125) | `char sb_get_char(int row, int col);` |
| `sb_get_count` | function | [`headers/kernel.h:123`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L123) | `int sb_get_count(void);` |
| `sb_get_head` | function | [`headers/kernel.h:124`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L124) | `int sb_get_head(void);` |
| `sb_init` | function | [`headers/kernel.h:120`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L120) | `void sb_init(void);` |
| `sb_reset` | function | [`headers/kernel.h:122`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L122) | `void sb_reset(void);` |
| `ser_e_cpu` | variable | [`headers/kernel.h:132`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L132) | `extern unsigned long ser_e_ra, ser_e_cpu;` |
| `serial_available` | function | [`headers/kernel.h:133`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L133) | `int serial_available(void);` |
| `serial_e_count` | function | [`headers/kernel.h:131`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L131) | `unsigned long serial_e_count(void);` |
| `serial_getc` | function | [`headers/kernel.h:134`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L134) | `int serial_getc(void);` |
| `serial_init` | function | [`headers/kernel.h:128`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L128) | `void serial_init(void);` |
| `serial_putc` | function | [`headers/kernel.h:129`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L129) | `void serial_putc(char c);` |
| `serial_puts` | function | [`headers/kernel.h:130`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L130) | `void serial_puts(const char *s);` |
| `setup_user_stack` | function | [`headers/kernel.h:644`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L644) | `unsigned long *setup_user_stack(char *sbase, unsigned long ssize, int argc, char **argv);` |
| `shell_exec_builtin` | function | [`headers/kernel.h:590`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L590) | `void shell_exec_builtin(int argc, char **argv);` |
| `shell_fg_active` | variable | [`headers/kernel.h:678`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L678) | `extern volatile int shell_fg_active;` |
| `shell_focus_park` | function | [`headers/kernel.h:675`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L675) | `void shell_focus_park(void);` |
| `shell_focus_restore` | function | [`headers/kernel.h:676`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L676) | `void shell_focus_restore(void);` |
| `shell_init` | function | [`headers/kernel.h:561`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L561) | `void shell_init(void);` |
| `shell_queue_launch` | function | [`headers/kernel.h:652`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L652) | `void shell_queue_launch(const char *cmd);` |
| `shell_readline_active` | function | [`headers/kernel.h:674`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L674) | `int shell_readline_active(void);` |
| `shell_report` | function | [`headers/kernel.h:592`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L592) | `void shell_report(const char *what, const char *detail);` |
| `shell_report_exit` | function | [`headers/kernel.h:591`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L591) | `void shell_report_exit(int code);` |
| `shell_run` | function | [`headers/kernel.h:562`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L562) | `void shell_run(void);` |
| `shell_run_any` | function | [`headers/kernel.h:589`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L589) | `int shell_run_any(const char *name, int argc, char **argv);` |
| `shell_take_redirect` | function | [`headers/kernel.h:588`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L588) | `int shell_take_redirect(int *argc, char **argv, char **path, int *append_mode);` |
| `swap_in` | function | [`headers/kernel.h:693`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L693) | `int swap_in(void);` |
| `swap_out` | function | [`headers/kernel.h:692`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L692) | `int swap_out(unsigned long window_sz);` |
| `syscall_init` | function | [`headers/kernel.h:784`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L784) | `void syscall_init(void);` |
| `syscall_name` | function | [`headers/kernel.h:794`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L794) | `const char *syscall_name(long n);` |
| `syscall_trace_enabled` | function | [`headers/kernel.h:789`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L789) | `long syscall_trace_enabled(void);` |
| `syscall_trace_set` | function | [`headers/kernel.h:790`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L790) | `void syscall_trace_set(int on);` |
| `syscall_trace_shown` | function | [`headers/kernel.h:793`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L793) | `unsigned long syscall_trace_shown(void);` |
| `syscall_trace_verbose_enabled` | function | [`headers/kernel.h:791`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L791) | `long syscall_trace_verbose_enabled(void);` |
| `syscall_trace_verbose_set` | function | [`headers/kernel.h:792`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L792) | `void syscall_trace_verbose_set(int on);` |
| `today` | function | [`headers/kernel.h:478`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L478) | `* cell is correct today (single shared ET_REL window, no miniGCC * threads);` |
| `user_mmap_cur` | variable | [`headers/kernel.h:698`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L698) | `extern unsigned long user_mmap_cur;` |
| `user_range_ok` | function | [`headers/kernel.h:681`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L681) | `int user_range_ok(unsigned long p, unsigned long len);` |
| `user_str_ok` | function | [`headers/kernel.h:682`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L682) | `int user_str_ok(unsigned long p, unsigned long maxlen);` |
| `vfs_close` | function | [`headers/kernel.h:412`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L412) | `int vfs_close(vfs_file_t *f);` |
| `vfs_dirent` | struct | [`headers/kernel.h:367`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L367) | `` |
| `vfs_file` | struct | [`headers/kernel.h:382`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L382) | `` |
| `vfs_fstat` | function | [`headers/kernel.h:413`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L413) | `int vfs_fstat(vfs_file_t *f, unsigned long *size_out);` |
| `vfs_init` | function | [`headers/kernel.h:415`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L415) | `void vfs_init(void);` |
| `vfs_list` | function | [`headers/kernel.h:406`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L406) | `int vfs_list(char prefixes[][VFS_PREFIX_LEN], char drivers[][VFS_DRIVER_LEN], int refs[], int cap);` |
| `vfs_mount_driver` | function | [`headers/kernel.h:408`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L408) | `int vfs_mount_driver(const char *prefix, const char *driver);` |
| `vfs_open` | function | [`headers/kernel.h:409`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L409) | `int vfs_open(const char *path, int mode, vfs_file_t *f);` |
| `vfs_ops` | struct | [`headers/kernel.h:372`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L372) | `` |
| `vfs_read` | function | [`headers/kernel.h:410`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L410) | `int vfs_read(vfs_file_t *f, void *buf, unsigned long len);` |
| `vfs_readdir` | function | [`headers/kernel.h:414`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L414) | `int vfs_readdir(const char *path, vfs_dirent_t *ents, int cap);` |
| `vfs_register` | function | [`headers/kernel.h:401`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L401) | `int vfs_register(const char *prefix, const vfs_ops_t *ops, const char *driver);` |
| `vfs_register_builtins` | function | [`headers/kernel.h:416`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L416) | `void vfs_register_builtins(void);` |
| `vfs_unregister` | function | [`headers/kernel.h:402`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L402) | `int vfs_unregister(const char *prefix);` |
| `vfs_write` | function | [`headers/kernel.h:411`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L411) | `int vfs_write(vfs_file_t *f, const void *buf, unsigned long len);` |
| `vga_clear` | function | [`headers/kernel.h:94`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L94) | `void vga_clear(void);` |
| `vga_cursor_enable` | function | [`headers/kernel.h:100`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L100) | `void vga_cursor_enable(int on);` |
| `vga_fb_act_empty` | function | [`headers/kernel.h:666`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L666) | `int vga_fb_act_empty(void);` |
| `vga_fb_clear_prompt` | function | [`headers/kernel.h:669`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L669) | `void vga_fb_clear_prompt(void);` |
| `vga_fb_focus_get` | function | [`headers/kernel.h:657`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L657) | `int vga_fb_focus_get(void);` |
| `vga_fb_focus_id` | function | [`headers/kernel.h:656`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L656) | `int vga_fb_focus_id(int id);` |
| `vga_fb_focus_next` | function | [`headers/kernel.h:655`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L655) | `void vga_fb_focus_next(void);` |
| `vga_fb_list_windows` | function | [`headers/kernel.h:662`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L662) | `void vga_fb_list_windows(void);` |
| `vga_fb_note_prompt` | function | [`headers/kernel.h:668`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L668) | `void vga_fb_note_prompt(void);` |
| `vga_fb_nterms_get` | function | [`headers/kernel.h:658`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L658) | `int vga_fb_nterms_get(void);` |
| `vga_fb_park_line` | function | [`headers/kernel.h:663`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L663) | `void vga_fb_park_line(const char *b, int p);` |
| `vga_fb_prompt_live` | function | [`headers/kernel.h:667`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L667) | `int vga_fb_prompt_live(void);` |
| `vga_fb_prompted` | function | [`headers/kernel.h:670`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L670) | `int vga_fb_prompted(void);` |
| `vga_fb_set_gfx_program` | function | [`headers/kernel.h:665`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L665) | `void vga_fb_set_gfx_program(const char *name);` |
| `vga_fb_term_close_focused` | function | [`headers/kernel.h:660`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L660) | `int vga_fb_term_close_focused(void);` |
| `vga_fb_term_split` | function | [`headers/kernel.h:659`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L659) | `int vga_fb_term_split(void);` |
| `vga_fb_tile_all` | function | [`headers/kernel.h:661`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L661) | `void vga_fb_tile_all(void);` |
| `vga_fb_unpark_line` | function | [`headers/kernel.h:664`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L664) | `int vga_fb_unpark_line(char *b, int *p);` |
| `vga_get_color` | function | [`headers/kernel.h:111`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L111) | `char vga_get_color(void);` |
| `vga_get_x` | function | [`headers/kernel.h:108`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L108) | `int vga_get_x(void);` |
| `vga_get_y` | function | [`headers/kernel.h:109`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L109) | `int vga_get_y(void);` |
| `vga_gfx_ran_set` | function | [`headers/kernel.h:648`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L648) | `void vga_gfx_ran_set(int on);` |
| `vga_mode_is_active` | function | [`headers/kernel.h:647`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L647) | `int vga_mode_is_active(void);` |
| `vga_mode_set` | function | [`headers/kernel.h:646`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L646) | `void vga_mode_set(int on);` |
| `vga_newline` | function | [`headers/kernel.h:99`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L99) | `void vga_newline(void);` |
| `vga_putc` | function | [`headers/kernel.h:95`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L95) | `void vga_putc(char c);` |
| `vga_puts` | function | [`headers/kernel.h:96`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L96) | `void vga_puts(const char *s);` |
| `vga_scroll` | function | [`headers/kernel.h:97`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L97) | `void vga_scroll(void);` |
| `vga_set_cursor` | function | [`headers/kernel.h:98`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L98) | `void vga_set_cursor(int x, int y);` |
| `vga_set_xy` | function | [`headers/kernel.h:110`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L110) | `void vga_set_xy(int x, int y);` |
| `vnode_t` | type_alias | [`headers/kernel.h:399`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L399) | `typedef vfs_file_t vnode_t;` |
| `waits` | function | [`headers/kernel.h:64`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L64) | `* and mouse_hw_init issues dozens of waits (measured 5 s of boot).  This  * polls the port once p...` |
| `wall_us_now` | function | [`headers/kernel.h:848`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel.h#L848) | `unsigned long wall_us_now(void);` |
| `CONSOLE_IN_H` | macro | [`headers/kernel/console_in.h:2`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel/console_in.h#L2) | `#define CONSOLE_IN_H` |
| `Consumers` | function | [`headers/kernel/console_in.h:7`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel/console_in.h#L7) | `* Consumers (shell prompt, editor, SPAWN waits, GETC_RAW syscall) include * this header instead of reaching into...` |
| `console_job_get` | function | [`headers/kernel/console_in.h:26`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel/console_in.h#L26) | `int console_job_get(void);` |
| `console_job_try` | function | [`headers/kernel/console_in.h:25`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel/console_in.h#L25) | `int console_job_try(void);` |
| `console_peek` | function | [`headers/kernel/console_in.h:17`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel/console_in.h#L17) | `int console_peek(void);` |
| `console_raw_get` | function | [`headers/kernel/console_in.h:22`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel/console_in.h#L22) | `int console_raw_get(void);` |
| `console_raw_try` | function | [`headers/kernel/console_in.h:21`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel/console_in.h#L21) | `int console_raw_try(void);` |
| `console_stdin_active` | function | [`headers/kernel/console_in.h:39`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel/console_in.h#L39) | `int console_stdin_active(void);` |
| `console_stdin_clear` | function | [`headers/kernel/console_in.h:38`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel/console_in.h#L38) | `void console_stdin_clear(void);` |
| `console_stdin_push` | function | [`headers/kernel/console_in.h:37`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel/console_in.h#L37) | `int console_stdin_push(const char *data, unsigned long len);` |
| `console_ungetc` | function | [`headers/kernel/console_in.h:30`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel/console_in.h#L30) | `void console_ungetc(unsigned char c);` |
| `CURSOR_H` | macro | [`headers/kernel/vga_cursor.h:13`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel/vga_cursor.h#L13) | `#define CURSOR_H` |
| `CURSOR_W` | macro | [`headers/kernel/vga_cursor.h:12`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel/vga_cursor.h#L12) | `#define CURSOR_W` |
| `VGA_CURSOR_H` | macro | [`headers/kernel/vga_cursor.h:2`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel/vga_cursor.h#L2) | `#define VGA_CURSOR_H` |
| `cursor_erase` | function | [`headers/kernel/vga_cursor.h:25`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel/vga_cursor.h#L25) | `void cursor_erase(void);` |
| `cursor_invalidate` | function | [`headers/kernel/vga_cursor.h:28`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel/vga_cursor.h#L28) | `void cursor_invalidate(void);` |
| `cursor_move` | function | [`headers/kernel/vga_cursor.h:22`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel/vga_cursor.h#L22) | `void cursor_move(int mx, int my);` |
| `cursor_note_repaint` | function | [`headers/kernel/vga_cursor.h:31`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel/vga_cursor.h#L31) | `void cursor_note_repaint(int x0, int y0, int w, int h);` |
| `cursor_over` | function | [`headers/kernel/vga_cursor.h:16`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel/vga_cursor.h#L16) | `int cursor_over(int x0, int y0, int w, int h);` |
| `cursor_place` | function | [`headers/kernel/vga_cursor.h:19`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/kernel/vga_cursor.h#L19) | `void cursor_place(int mx, int my);` |
| `KTIME_H` | macro | [`headers/ktime.h:2`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/ktime.h#L2) | `#define KTIME_H` |
| `ktime_us_from_delta` | function | [`headers/ktime.h:19`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/ktime.h#L19) | `static inline unsigned long ktime_us_from_delta(unsigned long delta_ticks,                       ...` |
| `wall_us_from_parts` | function | [`headers/ktime.h:30`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/ktime.h#L30) | `static inline unsigned long wall_us_from_parts(unsigned long base_sec,                           ...` |
| `LDSO_DT_HASH` | macro | [`headers/ldso.h:33`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/ldso.h#L33) | `#define LDSO_DT_HASH` |
| `LDSO_DT_NEEDED` | macro | [`headers/ldso.h:32`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/ldso.h#L32) | `#define LDSO_DT_NEEDED` |
| `LDSO_DT_NULL` | macro | [`headers/ldso.h:31`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/ldso.h#L31) | `#define LDSO_DT_NULL` |
| `LDSO_DT_RELA` | macro | [`headers/ldso.h:36`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/ldso.h#L36) | `#define LDSO_DT_RELA` |
| `LDSO_DT_RELAENT` | macro | [`headers/ldso.h:38`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/ldso.h#L38) | `#define LDSO_DT_RELAENT` |
| `LDSO_DT_RELASZ` | macro | [`headers/ldso.h:37`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/ldso.h#L37) | `#define LDSO_DT_RELASZ` |
| `LDSO_DT_SONAME` | macro | [`headers/ldso.h:41`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/ldso.h#L41) | `#define LDSO_DT_SONAME` |
| `LDSO_DT_STRSZ` | macro | [`headers/ldso.h:39`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/ldso.h#L39) | `#define LDSO_DT_STRSZ` |
| `LDSO_DT_STRTAB` | macro | [`headers/ldso.h:34`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/ldso.h#L34) | `#define LDSO_DT_STRTAB` |
| `LDSO_DT_SYMENT` | macro | [`headers/ldso.h:40`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/ldso.h#L40) | `#define LDSO_DT_SYMENT` |
| `LDSO_DT_SYMTAB` | macro | [`headers/ldso.h:35`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/ldso.h#L35) | `#define LDSO_DT_SYMTAB` |
| `LDSO_EM_X86_64` | macro | [`headers/ldso.h:26`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/ldso.h#L26) | `#define LDSO_EM_X86_64` |
| `LDSO_ET_DYN` | macro | [`headers/ldso.h:25`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/ldso.h#L25) | `#define LDSO_ET_DYN` |
| `LDSO_ET_EXEC` | macro | [`headers/ldso.h:24`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/ldso.h#L24) | `#define LDSO_ET_EXEC` |
| `LDSO_FILE_MAX` | macro | [`headers/ldso.h:21`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/ldso.h#L21) | `#define LDSO_FILE_MAX` |
| `LDSO_H` | macro | [`headers/ldso.h:15`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/ldso.h#L15) | `#define LDSO_H` |
| `LDSO_INO_BASE` | macro | [`headers/ldso.h:22`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/ldso.h#L22) | `#define LDSO_INO_BASE` |
| `LDSO_MAX_DYN` | macro | [`headers/ldso.h:20`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/ldso.h#L20) | `#define LDSO_MAX_DYN` |
| `LDSO_MAX_LIBS` | macro | [`headers/ldso.h:17`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/ldso.h#L17) | `#define LDSO_MAX_LIBS` |
| `LDSO_MAX_NEEDED` | macro | [`headers/ldso.h:18`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/ldso.h#L18) | `#define LDSO_MAX_NEEDED` |
| `LDSO_NAME_LEN` | macro | [`headers/ldso.h:19`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/ldso.h#L19) | `#define LDSO_NAME_LEN` |
| `LDSO_PF_X` | macro | [`headers/ldso.h:29`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/ldso.h#L29) | `#define LDSO_PF_X` |
| `LDSO_PT_DYNAMIC` | macro | [`headers/ldso.h:28`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/ldso.h#L28) | `#define LDSO_PT_DYNAMIC` |
| `LDSO_PT_LOAD` | macro | [`headers/ldso.h:27`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/ldso.h#L27) | `#define LDSO_PT_LOAD` |
| `LDSO_RELA_SIZE` | macro | [`headers/ldso.h:51`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/ldso.h#L51) | `#define LDSO_RELA_SIZE` |
| `LDSO_R_GLOB_DAT` | macro | [`headers/ldso.h:43`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/ldso.h#L43) | `#define LDSO_R_GLOB_DAT` |
| `LDSO_R_JUMP_SLOT` | macro | [`headers/ldso.h:44`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/ldso.h#L44) | `#define LDSO_R_JUMP_SLOT` |
| `LDSO_SHN_UNDEF` | macro | [`headers/ldso.h:49`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/ldso.h#L49) | `#define LDSO_SHN_UNDEF` |
| `LDSO_STB_GLOBAL` | macro | [`headers/ldso.h:46`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/ldso.h#L46) | `#define LDSO_STB_GLOBAL` |
| `LDSO_STT_FUNC` | macro | [`headers/ldso.h:48`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/ldso.h#L48) | `#define LDSO_STT_FUNC` |
| `LDSO_STT_NOTYPE` | macro | [`headers/ldso.h:47`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/ldso.h#L47) | `#define LDSO_STT_NOTYPE` |
| `LDSO_SYM_SIZE` | macro | [`headers/ldso.h:50`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/ldso.h#L50) | `#define LDSO_SYM_SIZE` |
| `LdsoDynInfo` | struct | [`headers/ldso.h:61`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/ldso.h#L61) | `` |
| `LdsoRelaRow` | struct | [`headers/ldso.h:77`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/ldso.h#L77) | `` |
| `LdsoSeg` | struct | [`headers/ldso.h:53`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/ldso.h#L53) | `` |
| `ldso_basename` | function | [`headers/ldso.h:144`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/ldso.h#L144) | `void ldso_basename(char *out, const char *src);` |
| `ldso_copy_str` | function | [`headers/ldso.h:116`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/ldso.h#L116) | `int ldso_copy_str(const unsigned char *file, unsigned long long fsize, unsigned long long strtab_off, unsigned long...` |
| `ldso_find_dynamic` | function | [`headers/ldso.h:86`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/ldso.h#L86) | `int ldso_find_dynamic(const unsigned char *file, unsigned long long fsize, unsigned long long *dyn_off, unsigned...` |
| `ldso_read_rela` | function | [`headers/ldso.h:137`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/ldso.h#L137) | `int ldso_read_rela(const unsigned char *file, unsigned long long fsize, unsigned long long rela_off, unsigned nrela...` |
| `ldso_rela_count` | function | [`headers/ldso.h:132`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/ldso.h#L132) | `int ldso_rela_count(const LdsoDynInfo *info, unsigned *nrela);` |
| `ldso_scan_dynamic` | function | [`headers/ldso.h:103`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/ldso.h#L103) | `int ldso_scan_dynamic(const unsigned char *file, unsigned long long fsize, unsigned long long dyn_off, unsigned long...` |
| `ldso_segments` | function | [`headers/ldso.h:97`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/ldso.h#L97) | `int ldso_segments(const unsigned char *file, unsigned long long fsize, LdsoSeg *segs, unsigned ncap, unsigned *nseg);` |
| `ldso_sym_count` | function | [`headers/ldso.h:110`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/ldso.h#L110) | `int ldso_sym_count(const unsigned char *file, unsigned long long fsize, unsigned long long hash_off, unsigned *nsyms);` |
| `ldso_sym_lookup` | function | [`headers/ldso.h:124`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/ldso.h#L124) | `int ldso_sym_lookup(const unsigned char *file, unsigned long long fsize, unsigned long long symtab_off, unsigned...` |
| `ldso_vaddr_to_offset` | function | [`headers/ldso.h:92`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/ldso.h#L92) | `int ldso_vaddr_to_offset(const unsigned char *file, unsigned long long fsize, unsigned long long va, unsigned long...` |
| `MINIOS_LEAKCHECK_H` | macro | [`headers/leakcheck.h:28`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/leakcheck.h#L28) | `#define MINIOS_LEAKCHECK_H` |
| `MINIOS_LK_PIPE` | macro | [`headers/leakcheck.h:42`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/leakcheck.h#L42) | `#define MINIOS_LK_PIPE` |
| `MINIOS_LK_PIPE` | macro | [`headers/leakcheck.h:44`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/leakcheck.h#L44) | `#define MINIOS_LK_PIPE` |
| `MINIOS_LK_RAW_ALLOC` | macro | [`headers/leakcheck.h:82`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/leakcheck.h#L82) | `#define MINIOS_LK_RAW_ALLOC(sz)` |
| `MINIOS_LK_RAW_ALLOC` | macro | [`headers/leakcheck.h:88`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/leakcheck.h#L88) | `#define MINIOS_LK_RAW_ALLOC(sz)` |
| `MINIOS_LK_RAW_FREE` | macro | [`headers/leakcheck.h:83`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/leakcheck.h#L83) | `#define MINIOS_LK_RAW_FREE(p)` |
| `MINIOS_LK_RAW_FREE` | macro | [`headers/leakcheck.h:89`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/leakcheck.h#L89) | `#define MINIOS_LK_RAW_FREE(p)` |
| `free` | macro | [`headers/leakcheck.h:236`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/leakcheck.h#L236) | `#define free(p)` |
| `kfree` | function | [`headers/leakcheck.h:80`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/leakcheck.h#L80) | `extern void kfree(void *ptr);` |
| `kmalloc` | function | [`headers/leakcheck.h:79`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/leakcheck.h#L79) | `extern void *kmalloc(unsigned long size);` |
| `kprintf` | function | [`headers/leakcheck.h:81`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/leakcheck.h#L81) | `extern int kprintf(const char *fmt, ...);` |
| `lk_block` | struct | [`headers/leakcheck.h:50`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/leakcheck.h#L50) | `` |
| `lk_block_t` | type_alias | [`headers/leakcheck.h:49`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/leakcheck.h#L49) | `typedef struct lk_block lk_block_t;` |
| `lk_dumpmem` | function | [`headers/leakcheck.h:197`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/leakcheck.h#L197) | `void lk_dumpmem(void)` |
| `lk_find` | function | [`headers/leakcheck.h:120`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/leakcheck.h#L120) | `static lk_block_t *lk_find(void *ptr)` |
| `lk_free` | function | [`headers/leakcheck.h:130`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/leakcheck.h#L130) | `void lk_free(void *ptr)` |
| `lk_live_bytes` | function | [`headers/leakcheck.h:217`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/leakcheck.h#L217) | `unsigned long lk_live_bytes(void)` |
| `lk_live_count` | function | [`headers/leakcheck.h:206`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/leakcheck.h#L206) | `unsigned long lk_live_count(void)` |
| `lk_malloc` | function | [`headers/leakcheck.h:96`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/leakcheck.h#L96) | `void *lk_malloc(size_t size, const char *file, int line)` |
| `lk_print` | function | [`headers/leakcheck.h:186`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/leakcheck.h#L186) | `static void lk_print(const char *reason, const lk_block_t *b)` |
| `lk_realloc` | function | [`headers/leakcheck.h:143`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/leakcheck.h#L143) | `void *lk_realloc(void *ptr, size_t size, const char *file, int line)` |
| `lk_unlink` | function | [`headers/leakcheck.h:110`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/leakcheck.h#L110) | `static void lk_unlink(lk_block_t *b)` |
| `malloc` | macro | [`headers/leakcheck.h:235`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/leakcheck.h#L235) | `#define malloc(sz)` |
| `realloc` | macro | [`headers/leakcheck.h:237`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/leakcheck.h#L237) | `#define realloc(p, sz)` |
| `LZ4_KERNEL_H` | macro | [`headers/lz4_kernel.h:2`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/lz4_kernel.h#L2) | `#define LZ4_KERNEL_H` |
| `LZ4_compressBound` | function | [`headers/lz4_kernel.h:5`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/lz4_kernel.h#L5) | `int LZ4_compressBound(int inputSize);` |
| `LZ4_compress_default` | function | [`headers/lz4_kernel.h:4`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/lz4_kernel.h#L4) | `int LZ4_compress_default(const char *src, char *dst, int srcSize, int dstCapacity);` |
| `LZ4_decompress_safe` | function | [`headers/lz4_kernel.h:6`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/lz4_kernel.h#L6) | `int LZ4_decompress_safe(const char *src, char *dst, int compressedSize, int dstCapacity);` |
| `MINIFETCH_H` | macro | [`headers/minifetch.h:12`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifetch.h#L12) | `#define MINIFETCH_H` |
| `shell_cmd_minifetch` | function | [`headers/minifetch.h:14`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifetch.h#L14) | `void shell_cmd_minifetch(void);` |
| `MINIFS_BLOCK_SIZE` | macro | [`headers/minifs.h:10`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L10) | `#define MINIFS_BLOCK_SIZE` |
| `MINIFS_DIR_ENTRIES_PER_BLOCK` | macro | [`headers/minifs.h:14`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L14) | `#define MINIFS_DIR_ENTRIES_PER_BLOCK` |
| `MINIFS_DIR_ENTRY_HDR_SIZE` | macro | [`headers/minifs.h:75`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L75) | `#define MINIFS_DIR_ENTRY_HDR_SIZE` |
| `MINIFS_FT_DIR` | macro | [`headers/minifs.h:25`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L25) | `#define MINIFS_FT_DIR` |
| `MINIFS_FT_FILE` | macro | [`headers/minifs.h:24`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L24) | `#define MINIFS_FT_FILE` |
| `MINIFS_FT_SYMLINK` | macro | [`headers/minifs.h:26`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L26) | `#define MINIFS_FT_SYMLINK` |
| `MINIFS_H` | macro | [`headers/minifs.h:2`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L2) | `#define MINIFS_H` |
| `MINIFS_INODES_PER_BLOCK` | macro | [`headers/minifs.h:13`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L13) | `#define MINIFS_INODES_PER_BLOCK` |
| `MINIFS_INODE_COMPRESSED` | macro | [`headers/minifs.h:28`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L28) | `#define MINIFS_INODE_COMPRESSED` |
| `MINIFS_JOP_COMMIT` | macro | [`headers/minifs.h:85`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L85) | `#define MINIFS_JOP_COMMIT` |
| `MINIFS_JOP_CREATE` | macro | [`headers/minifs.h:80`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L80) | `#define MINIFS_JOP_CREATE` |
| `MINIFS_JOP_DELETE` | macro | [`headers/minifs.h:81`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L81) | `#define MINIFS_JOP_DELETE` |
| `MINIFS_JOP_MKDIR` | macro | [`headers/minifs.h:82`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L82) | `#define MINIFS_JOP_MKDIR` |
| `MINIFS_JOP_RMDIR` | macro | [`headers/minifs.h:83`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L83) | `#define MINIFS_JOP_RMDIR` |
| `MINIFS_JOP_TRUNCATE` | macro | [`headers/minifs.h:84`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L84) | `#define MINIFS_JOP_TRUNCATE` |
| `MINIFS_JOP_WRITE` | macro | [`headers/minifs.h:79`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L79) | `#define MINIFS_JOP_WRITE` |
| `MINIFS_JOURNAL_BLOCKS` | macro | [`headers/minifs.h:77`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L77) | `#define MINIFS_JOURNAL_BLOCKS` |
| `MINIFS_JOURNAL_MAX_ENTRIES` | macro | [`headers/minifs.h:78`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L78) | `#define MINIFS_JOURNAL_MAX_ENTRIES` |
| `MINIFS_JSTATE_CLEAN` | macro | [`headers/minifs.h:87`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L87) | `#define MINIFS_JSTATE_CLEAN` |
| `MINIFS_JSTATE_DIRTY` | macro | [`headers/minifs.h:88`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L88) | `#define MINIFS_JSTATE_DIRTY` |
| `MINIFS_MAGIC` | macro | [`headers/minifs.h:8`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L8) | `#define MINIFS_MAGIC` |
| `MINIFS_MAX_FILENAME` | macro | [`headers/minifs.h:11`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L11) | `#define MINIFS_MAX_FILENAME` |
| `MINIFS_ROOT_INODE` | macro | [`headers/minifs.h:12`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L12) | `#define MINIFS_ROOT_INODE` |
| `MINIFS_S_IFDIR` | macro | [`headers/minifs.h:18`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L18) | `#define MINIFS_S_IFDIR` |
| `MINIFS_S_IFLNK` | macro | [`headers/minifs.h:19`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L19) | `#define MINIFS_S_IFLNK` |
| `MINIFS_S_IFMT` | macro | [`headers/minifs.h:16`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L16) | `#define MINIFS_S_IFMT` |
| `MINIFS_S_IFREG` | macro | [`headers/minifs.h:17`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L17) | `#define MINIFS_S_IFREG` |
| `MINIFS_S_IRWXG` | macro | [`headers/minifs.h:21`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L21) | `#define MINIFS_S_IRWXG` |
| `MINIFS_S_IRWXO` | macro | [`headers/minifs.h:22`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L22) | `#define MINIFS_S_IRWXO` |
| `MINIFS_S_IRWXU` | macro | [`headers/minifs.h:20`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L20) | `#define MINIFS_S_IRWXU` |
| `MINIFS_VERSION` | macro | [`headers/minifs.h:9`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L9) | `#define MINIFS_VERSION` |
| `MiniFSDirEntry` | struct | [`headers/minifs.h:68`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L68) | `` |
| `MiniFSFile` | struct | [`headers/minifs.h:110`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L110) | `` |
| `MiniFSInode` | struct | [`headers/minifs.h:52`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L52) | `` |
| `MiniFSJournalEntry` | struct | [`headers/minifs.h:98`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L98) | `` |
| `MiniFSJournalSuper` | struct | [`headers/minifs.h:90`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L90) | `` |
| `MiniFSSuper` | struct | [`headers/minifs.h:33`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L33) | `` |
| `minifs_access` | function | [`headers/minifs.h:136`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L136) | `int minifs_access(const char *path);` |
| `minifs_alloc_block` | function | [`headers/minifs.h:144`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L144) | `int minifs_alloc_block(void);` |
| `minifs_alloc_inode` | function | [`headers/minifs.h:146`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L146) | `int minifs_alloc_inode(void);` |
| `minifs_compress` | function | [`headers/minifs.h:30`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L30) | `unsigned int minifs_compress(const void *src, unsigned int src_len, void *dst, unsigned int dst_cap);` |
| `minifs_create` | function | [`headers/minifs.h:123`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L123) | `int minifs_create(const char *path, unsigned short mode);` |
| `minifs_decompress` | function | [`headers/minifs.h:31`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L31) | `unsigned int minifs_decompress(const void *src, unsigned int src_len, void *dst, unsigned int dst_cap);` |
| `minifs_dir_add_entry` | function | [`headers/minifs.h:140`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L140) | `int minifs_dir_add_entry(int dir_inode, const char *name, int child_inode, unsigned char type);` |
| `minifs_dir_lookup` | function | [`headers/minifs.h:139`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L139) | `int minifs_dir_lookup(int dir_inode, const char *name);` |
| `minifs_dir_read` | function | [`headers/minifs.h:142`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L142) | `int minifs_dir_read(int dir_inode, int index, MiniFSDirEntry *out, char *name_out);` |
| `minifs_dir_remove_entry` | function | [`headers/minifs.h:141`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L141) | `int minifs_dir_remove_entry(int dir_inode, const char *name);` |
| `minifs_file_close` | function | [`headers/minifs.h:160`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L160) | `int minifs_file_close(MiniFSFile *f);` |
| `minifs_file_open` | function | [`headers/minifs.h:159`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L159) | `MiniFSFile *minifs_file_open(int inode_num, int flags);` |
| `minifs_free_block` | function | [`headers/minifs.h:145`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L145) | `void minifs_free_block(unsigned int block);` |
| `minifs_free_inode` | function | [`headers/minifs.h:147`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L147) | `void minifs_free_inode(int inode_num);` |
| `minifs_get_lba_start` | function | [`headers/minifs.h:162`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L162) | `unsigned int minifs_get_lba_start(void);` |
| `minifs_get_total_blocks` | function | [`headers/minifs.h:163`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L163) | `unsigned int minifs_get_total_blocks(void);` |
| `minifs_init` | function | [`headers/minifs.h:117`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L117) | `void minifs_init(void);` |
| `minifs_inode_alloc_block` | function | [`headers/minifs.h:149`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L149) | `int minifs_inode_alloc_block(MiniFSInode *inode, unsigned int logical_block);` |
| `minifs_inode_get_block` | function | [`headers/minifs.h:148`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L148) | `int minifs_inode_get_block(MiniFSInode *inode, unsigned int logical_block, unsigned int *phys_block);` |
| `minifs_is_mounted` | function | [`headers/minifs.h:121`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L121) | `int minifs_is_mounted(void);` |
| `minifs_journal_abort` | function | [`headers/minifs.h:156`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L156) | `void minifs_journal_abort(void);` |
| `minifs_journal_add_block` | function | [`headers/minifs.h:152`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L152) | `void minifs_journal_add_block(unsigned int block);` |
| `minifs_journal_begin` | function | [`headers/minifs.h:151`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L151) | `void minifs_journal_begin(unsigned int txn_id);` |
| `minifs_journal_clear` | function | [`headers/minifs.h:155`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L155) | `void minifs_journal_clear(void);` |
| `minifs_journal_commit` | function | [`headers/minifs.h:154`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L154) | `int minifs_journal_commit(unsigned int txn_id);` |
| `minifs_journal_recover` | function | [`headers/minifs.h:157`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L157) | `void minifs_journal_recover(void);` |
| `minifs_journal_touch` | function | [`headers/minifs.h:153`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L153) | `void minifs_journal_touch(unsigned int phys);` |
| `minifs_mkdir` | function | [`headers/minifs.h:124`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L124) | `int minifs_mkdir(const char *path, unsigned short mode);` |
| `minifs_mkfs` | function | [`headers/minifs.h:119`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L119) | `int minifs_mkfs(unsigned int total_blocks);` |
| `minifs_mount` | function | [`headers/minifs.h:118`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L118) | `int minifs_mount(void);` |
| `minifs_read` | function | [`headers/minifs.h:132`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L132) | `int minifs_read(int inode_num, void *buf, unsigned int offset, unsigned int len);` |
| `minifs_rename` | function | [`headers/minifs.h:131`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L131) | `int minifs_rename(const char *oldpath, const char *newpath);` |
| `minifs_resolve_path` | function | [`headers/minifs.h:138`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L138) | `int minifs_resolve_path(const char *path);` |
| `minifs_rmdir` | function | [`headers/minifs.h:126`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L126) | `int minifs_rmdir(const char *path);` |
| `minifs_stat` | function | [`headers/minifs.h:135`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L135) | `int minifs_stat(int inode_num, MiniFSInode *out);` |
| `minifs_sync` | function | [`headers/minifs.h:120`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L120) | `int minifs_sync(void);` |
| `minifs_truncate` | function | [`headers/minifs.h:134`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L134) | `int minifs_truncate(int inode_num, unsigned int new_size);` |
| `minifs_unlink` | function | [`headers/minifs.h:125`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L125) | `int minifs_unlink(const char *path);` |
| `minifs_usage` | function | [`headers/minifs.h:165`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L165) | `void minifs_usage(unsigned int *free_b, unsigned int *total_b, unsigned int *free_i, unsigned int *total_i);` |
| `minifs_write` | function | [`headers/minifs.h:133`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L133) | `int minifs_write(int inode_num, const void *buf, unsigned int offset, unsigned int len);` |
| `refuses` | function | [`headers/minifs.h:129`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/minifs.h#L129) | `* An existing file dst refuses (no silent overwrite);` |
| `NET_ACCEPT_TMO_MS` | macro | [`headers/net.h:56`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L56) | `#define NET_ACCEPT_TMO_MS` |
| `NET_ARP_CACHE` | macro | [`headers/net.h:38`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L38) | `#define NET_ARP_CACHE` |
| `NET_ARP_REPLY` | macro | [`headers/net.h:40`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L40) | `#define NET_ARP_REPLY` |
| `NET_ARP_REQUEST` | macro | [`headers/net.h:39`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L39) | `#define NET_ARP_REQUEST` |
| `NET_CONNECT_TMO_S` | macro | [`headers/net.h:54`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L54) | `#define NET_CONNECT_TMO_S` |
| `NET_DNS` | macro | [`headers/net.h:8`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L8) | `#define NET_DNS` |
| `NET_DNS_PORT` | macro | [`headers/net.h:50`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L50) | `#define NET_DNS_PORT` |
| `NET_DNS_TMO_MS` | macro | [`headers/net.h:53`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L53) | `#define NET_DNS_TMO_MS` |
| `NET_DNS_TRIES` | macro | [`headers/net.h:52`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L52) | `#define NET_DNS_TRIES` |
| `NET_EPHEMERAL_MIN` | macro | [`headers/net.h:51`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L51) | `#define NET_EPHEMERAL_MIN` |
| `NET_ETHERTYPE_ARP` | macro | [`headers/net.h:29`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L29) | `#define NET_ETHERTYPE_ARP` |
| `NET_ETHERTYPE_IP` | macro | [`headers/net.h:28`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L28) | `#define NET_ETHERTYPE_IP` |
| `NET_ETHERTYPE_IPV6` | macro | [`headers/net.h:30`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L30) | `#define NET_ETHERTYPE_IPV6` |
| `NET_ETH_ALEN` | macro | [`headers/net.h:27`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L27) | `#define NET_ETH_ALEN` |
| `NET_FD_BASE` | macro | [`headers/net.h:60`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L60) | `#define NET_FD_BASE` |
| `NET_GATEWAY` | macro | [`headers/net.h:7`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L7) | `#define NET_GATEWAY` |
| `NET_H` | macro | [`headers/net.h:2`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L2) | `#define NET_H` |
| `NET_IP_ADDR` | macro | [`headers/net.h:5`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L5) | `#define NET_IP_ADDR` |
| `NET_MAX_FRAME` | macro | [`headers/net.h:23`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L23) | `#define NET_MAX_FRAME` |
| `NET_NETMASK` | macro | [`headers/net.h:6`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L6) | `#define NET_NETMASK` |
| `NET_PCI_DEVICE` | macro | [`headers/net.h:12`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L12) | `#define NET_PCI_DEVICE` |
| `NET_PCI_VENDOR` | macro | [`headers/net.h:11`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L11) | `#define NET_PCI_VENDOR` |
| `NET_PROTO_ICMP` | macro | [`headers/net.h:33`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L33) | `#define NET_PROTO_ICMP` |
| `NET_PROTO_TCP` | macro | [`headers/net.h:34`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L34) | `#define NET_PROTO_TCP` |
| `NET_PROTO_UDP` | macro | [`headers/net.h:35`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L35) | `#define NET_PROTO_UDP` |
| `NET_RCR` | macro | [`headers/net.h:22`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L22) | `#define NET_RCR` |
| `NET_RETRY_MS` | macro | [`headers/net.h:55`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L55) | `#define NET_RETRY_MS` |
| `NET_RX_ALIGN` | macro | [`headers/net.h:19`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L19) | `#define NET_RX_ALIGN` |
| `NET_RX_BUF_LEN` | macro | [`headers/net.h:18`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L18) | `#define NET_RX_BUF_LEN` |
| `NET_RX_RING_SIZE` | macro | [`headers/net.h:48`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L48) | `#define NET_RX_RING_SIZE` |
| `NET_SOCKETS` | macro | [`headers/net.h:49`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L49) | `#define NET_SOCKETS` |
| `NET_SOCK_RX_BUF` | macro | [`headers/net.h:47`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L47) | `#define NET_SOCK_RX_BUF` |
| `NET_TCP_MSS` | macro | [`headers/net.h:43`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L43) | `#define NET_TCP_MSS` |
| `NET_TCP_WINDOW` | macro | [`headers/net.h:44`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L44) | `#define NET_TCP_WINDOW` |
| `NET_TX_MAX` | macro | [`headers/net.h:57`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L57) | `#define NET_TX_MAX` |
| `NET_TX_SLOTS` | macro | [`headers/net.h:24`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L24) | `#define NET_TX_SLOTS` |
| `demux` | function | [`headers/net.h:87`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L87) | `* segment through the production demux (httpd selftest). */ int net_listen(unsigned short port);` |
| `net6_rx_dropped` | variable | [`headers/net.h:120`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L120) | `extern unsigned int net6_rx_dropped;` |
| `net_accept` | function | [`headers/net.h:90`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L90) | `int net_accept(int fd, unsigned long timeout_ms);` |
| `net_accept_nb` | function | [`headers/net.h:89`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L89) | `int net_accept_nb(int fd);` |
| `net_close` | function | [`headers/net.h:81`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L81) | `void net_close(int fd);` |
| `net_cmd_dns` | function | [`headers/net.h:72`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L72) | `void net_cmd_dns(const char *host);` |
| `net_cmd_ping` | function | [`headers/net.h:70`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L70) | `void net_cmd_ping(const char *ip_text);` |
| `net_cmd_status` | function | [`headers/net.h:69`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L69) | `void net_cmd_status(void);` |
| `net_connect` | function | [`headers/net.h:76`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L76) | `int net_connect(const char *host, unsigned short port);` |
| `net_get_addrs` | function | [`headers/net.h:71`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L71) | `void net_get_addrs(unsigned char mac_out[NET_ETH_ALEN], unsigned char ip_out[4]);` |
| `net_open` | function | [`headers/net.h:75`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L75) | `int net_open(void);` |
| `net_recv` | function | [`headers/net.h:78`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L78) | `int net_recv(int fd, char *buf, int len);` |
| `net_recv_timeout` | function | [`headers/net.h:80`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L80) | `int net_recv_timeout(int fd, char *buf, int len, unsigned long timeout_ms);` |
| `net_register_symbols` | function | [`headers/net.h:66`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L66) | `void net_register_symbols(void);` |
| `net_rx_dropped` | variable | [`headers/net.h:119`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L119) | `extern unsigned int net_rx_dropped;` |
| `net_rx_handle_frame` | function | [`headers/net.h:115`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L115) | `void net_rx_handle_frame(const unsigned char *frame, unsigned len);` |
| `net_send` | function | [`headers/net.h:77`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L77) | `int net_send(int fd, const char *buf, int len);` |
| `net_sock_seq` | function | [`headers/net.h:92`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L92) | `int net_sock_seq(int fd, unsigned *seq_out, unsigned *ack_out);` |
| `net_sock_state` | function | [`headers/net.h:91`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L91) | `int net_sock_state(int fd);` |
| `net_sys_accept` | function | [`headers/net.h:102`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L102) | `long net_sys_accept(long fd, long sockaddr, long addrlen);` |
| `net_sys_bind` | function | [`headers/net.h:100`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L100) | `long net_sys_bind(long fd, long sockaddr, long addrlen);` |
| `net_sys_close` | function | [`headers/net.h:106`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L106) | `long net_sys_close(long fd);` |
| `net_sys_connect` | function | [`headers/net.h:99`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L99) | `long net_sys_connect(long fd, long sockaddr, long addrlen);` |
| `net_sys_dns` | function | [`headers/net.h:108`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L108) | `long net_sys_dns(long host);` |
| `net_sys_listen` | function | [`headers/net.h:101`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L101) | `long net_sys_listen(long fd, long backlog);` |
| `net_sys_poll` | function | [`headers/net.h:107`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L107) | `long net_sys_poll(long fds, long nfds, long timeout_ms);` |
| `net_sys_recvfrom` | function | [`headers/net.h:104`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L104) | `long net_sys_recvfrom(long fd, long buf, long len, long flags, long from, long fromlen);` |
| `net_sys_sendto` | function | [`headers/net.h:103`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L103) | `long net_sys_sendto(long fd, long buf, long len, long flags, long to, long tolen);` |
| `net_sys_shutdown` | function | [`headers/net.h:105`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L105) | `long net_sys_shutdown(long fd, long how);` |
| `net_sys_socket` | function | [`headers/net.h:98`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L98) | `long net_sys_socket(long a1, long a2, long a3);` |
| `net_test_inject_tcp` | function | [`headers/net.h:93`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L93) | `int net_test_inject_tcp(const unsigned char peer[4], unsigned short pport, unsigned short lport, unsigned char...` |
| `net_time_ms` | function | [`headers/net.h:111`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L111) | `unsigned long net_time_ms(void);` |
| `ring` | function | [`headers/net.h:46`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L46) | `* ring (below) is the rtl8139's 8 KB hardware ring, unrelated. */ #define NET_SOCK_RX_BUF 16384 #define...` |
| `stack` | function | [`headers/net.h:118`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L118) | `* the stack (dropped fragments);` |
| `tls_free_fd` | function | [`headers/net.h:126`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net.h#L126) | `void tls_free_fd(int fd);` |
| `RTL8139_H` | macro | [`headers/net/rtl8139.h:2`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net/rtl8139.h#L2) | `#define RTL8139_H` |
| `net_rx_handle_frame` | function | [`headers/net/rtl8139.h:28`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net/rtl8139.h#L28) | `* net_rx_handle_frame (the protocol demux in net.c). */ void rtl_poll(void);` |
| `rtl_counters` | function | [`headers/net/rtl8139.h:38`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net/rtl8139.h#L38) | `void rtl_counters(unsigned int *tx_frames, unsigned int *rx_frames);` |
| `rtl_get_mac` | function | [`headers/net/rtl8139.h:32`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net/rtl8139.h#L32) | `void rtl_get_mac(unsigned char out[NET_ETH_ALEN]);` |
| `rtl_init` | function | [`headers/net/rtl8139.h:21`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net/rtl8139.h#L21) | `void rtl_init(void);` |
| `rtl_iobase` | function | [`headers/net/rtl8139.h:35`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net/rtl8139.h#L35) | `unsigned short rtl_iobase(void);` |
| `rtl_present` | function | [`headers/net/rtl8139.h:18`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net/rtl8139.h#L18) | `int rtl_present(void);` |
| `rtl_send` | function | [`headers/net/rtl8139.h:25`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/net/rtl8139.h#L25) | `int rtl_send(const unsigned char *frame, unsigned len);` |
| `PANIC_BT_MAX` | macro | [`headers/panic.h:17`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/panic.h#L17) | `#define PANIC_BT_MAX` |
| `PANIC_H` | macro | [`headers/panic.h:15`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/panic.h#L15) | `#define PANIC_H` |
| `panic_backtrace` | function | [`headers/panic.h:25`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/panic.h#L25) | `static inline int panic_backtrace(unsigned long rbp, panic_valid_fn valid,         unsigned long ...` |
| `PCACHE_H` | macro | [`headers/pcache.h:17`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/pcache.h#L17) | `#define PCACHE_H` |
| `PCACHE_PAGE` | macro | [`headers/pcache.h:23`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/pcache.h#L23) | `#define PCACHE_PAGE` |
| `PCACHE_PAGES` | macro | [`headers/pcache.h:20`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/pcache.h#L20) | `#define PCACHE_PAGES` |
| `match` | function | [`headers/pcache.h:75`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/pcache.h#L75) | `* a phys match (owned, ref dropped unless already zero), 0 * otherwise. */ int pcache_put_if(int ino, unsigned...` |
| `pcache_data` | function | [`headers/pcache.h:93`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/pcache.h#L93) | `unsigned char *pcache_data(int slot);` |
| `pcache_get` | function | [`headers/pcache.h:42`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/pcache.h#L42) | `int pcache_get(int ino, unsigned index, int *is_new);` |
| `pcache_init` | function | [`headers/pcache.h:28`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/pcache.h#L28) | `void pcache_init(void);` |
| `pcache_invalidate_ino` | function | [`headers/pcache.h:102`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/pcache.h#L102) | `void pcache_invalidate_ino(int ino);` |
| `pcache_lookup` | function | [`headers/pcache.h:32`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/pcache.h#L32) | `int pcache_lookup(int ino, unsigned index);` |
| `pcache_mark_dirty` | function | [`headers/pcache.h:98`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/pcache.h#L98) | `void pcache_mark_dirty(int slot);` |
| `pcache_owns_phys` | function | [`headers/pcache.h:88`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/pcache.h#L88) | `int pcache_owns_phys(unsigned long phys);` |
| `pcache_publish` | function | [`headers/pcache.h:51`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/pcache.h#L51) | `int pcache_publish(int ino, unsigned index, const unsigned char *data);` |
| `pcache_put` | function | [`headers/pcache.h:55`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/pcache.h#L55) | `void pcache_put(int slot);` |
| `pcache_ref` | function | [`headers/pcache.h:61`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/pcache.h#L61) | `int pcache_ref(int ino, unsigned index);` |
| `pcache_ref_if` | function | [`headers/pcache.h:83`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/pcache.h#L83) | `int pcache_ref_if(int ino, unsigned index, unsigned long phys);` |
| `pcache_stats` | function | [`headers/pcache.h:106`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/pcache.h#L106) | `void pcache_stats(unsigned long *pages_out, unsigned long *hits_out, unsigned long *miss_out, unsigned long...` |
| `pcache_unmap` | function | [`headers/pcache.h:69`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/pcache.h#L69) | `void pcache_unmap(int ino, unsigned index);` |
| `PCM2_DMA_BYTES` | macro | [`headers/pcm2.h:55`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/pcm2.h#L55) | `#define PCM2_DMA_BYTES` |
| `PCM2_ERR_BUSY` | macro | [`headers/pcm2.h:60`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/pcm2.h#L60) | `#define PCM2_ERR_BUSY` |
| `PCM2_ERR_INVAL` | macro | [`headers/pcm2.h:65`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/pcm2.h#L65) | `#define PCM2_ERR_INVAL` |
| `PCM2_ERR_NODEV` | macro | [`headers/pcm2.h:61`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/pcm2.h#L61) | `#define PCM2_ERR_NODEV` |
| `PCM2_ERR_NOMEM` | macro | [`headers/pcm2.h:62`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/pcm2.h#L62) | `#define PCM2_ERR_NOMEM` |
| `PCM2_ERR_PERM` | macro | [`headers/pcm2.h:63`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/pcm2.h#L63) | `#define PCM2_ERR_PERM` |
| `PCM2_ERR_PIPE` | macro | [`headers/pcm2.h:64`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/pcm2.h#L64) | `#define PCM2_ERR_PIPE` |
| `PCM2_FLAG_NONBLOCK` | macro | [`headers/pcm2.h:58`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/pcm2.h#L58) | `#define PCM2_FLAG_NONBLOCK` |
| `PCM2_FRAG` | macro | [`headers/pcm2.h:53`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/pcm2.h#L53) | `#define PCM2_FRAG` |
| `PCM2_FRAGS` | macro | [`headers/pcm2.h:54`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/pcm2.h#L54) | `#define PCM2_FRAGS` |
| `PCM2_H` | macro | [`headers/pcm2.h:2`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/pcm2.h#L2) | `#define PCM2_H` |
| `PCM2_RATE` | macro | [`headers/pcm2.h:52`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/pcm2.h#L52) | `#define PCM2_RATE` |
| `PCM2_RING` | macro | [`headers/pcm2.h:56`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/pcm2.h#L56) | `#define PCM2_RING` |
| `pcm2_active` | function | [`headers/pcm2.h:77`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/pcm2.h#L77) | `int pcm2_active(void);` |
| `pcm2_close` | function | [`headers/pcm2.h:80`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/pcm2.h#L80) | `void pcm2_close(int owner);` |
| `pcm2_counters` | function | [`headers/pcm2.h:83`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/pcm2.h#L83) | `void pcm2_counters(pcm2_counters_t *out);` |
| `pcm2_counters_t` | struct | [`headers/pcm2.h:67`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/pcm2.h#L67) | `` |
| `pcm2_irq` | function | [`headers/pcm2.h:81`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/pcm2.h#L81) | `void pcm2_irq(void);` |
| `pcm2_open` | function | [`headers/pcm2.h:78`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/pcm2.h#L78) | `int pcm2_open(unsigned flags, int owner);` |
| `pcm2_poll` | function | [`headers/pcm2.h:82`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/pcm2.h#L82) | `void pcm2_poll(void);` |
| `pcm2_write` | function | [`headers/pcm2.h:79`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/pcm2.h#L79) | `int pcm2_write(const unsigned char *user, unsigned len, int owner);` |
| `PCM_RING_H` | macro | [`headers/pcm_ring.h:2`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/pcm_ring.h#L2) | `#define PCM_RING_H` |
| `pcm_ring_free` | function | [`headers/pcm_ring.h:51`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/pcm_ring.h#L51) | `static inline unsigned pcm_ring_free(const pcm_ring_t *r)` |
| `pcm_ring_init` | function | [`headers/pcm_ring.h:36`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/pcm_ring.h#L36) | `static inline void pcm_ring_init(pcm_ring_t *r, unsigned char *buf,                              ...` |
| `pcm_ring_read` | function | [`headers/pcm_ring.h:76`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/pcm_ring.h#L76) | `static inline unsigned pcm_ring_read(pcm_ring_t *r, unsigned char *dst,                          ...` |
| `pcm_ring_t` | struct | [`headers/pcm_ring.h:26`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/pcm_ring.h#L26) | `` |
| `pcm_ring_used` | function | [`headers/pcm_ring.h:47`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/pcm_ring.h#L47) | `static inline unsigned pcm_ring_used(const pcm_ring_t *r)` |
| `pcm_ring_write` | function | [`headers/pcm_ring.h:55`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/pcm_ring.h#L55) | `static inline unsigned pcm_ring_write(pcm_ring_t *r, const unsigned char *src,                   ...` |
| `PCSPK_H` | macro | [`headers/pcspk.h:2`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/pcspk.h#L2) | `#define PCSPK_H` |
| `PCSPK_VOL_DEFAULT` | macro | [`headers/pcspk.h:6`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/pcspk.h#L6) | `#define PCSPK_VOL_DEFAULT` |
| `PCSPK_VOL_MAX` | macro | [`headers/pcspk.h:5`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/pcspk.h#L5) | `#define PCSPK_VOL_MAX` |
| `PCSPK_VOL_MIN` | macro | [`headers/pcspk.h:4`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/pcspk.h#L4) | `#define PCSPK_VOL_MIN` |
| `pcspk_get_volume` | function | [`headers/pcspk.h:12`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/pcspk.h#L12) | `unsigned pcspk_get_volume(void);` |
| `pcspk_init` | function | [`headers/pcspk.h:8`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/pcspk.h#L8) | `void pcspk_init(void);` |
| `pcspk_off` | function | [`headers/pcspk.h:10`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/pcspk.h#L10) | `void pcspk_off(void);` |
| `pcspk_set_volume` | function | [`headers/pcspk.h:11`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/pcspk.h#L11) | `void pcspk_set_volume(unsigned volume);` |
| `pcspk_tone` | function | [`headers/pcspk.h:9`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/pcspk.h#L9) | `void pcspk_tone(unsigned freq);` |
| `PERCPU_RQ_H` | macro | [`headers/percpu_rq.h:2`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/percpu_rq.h#L2) | `#define PERCPU_RQ_H` |
| `RQ_DEPTH` | macro | [`headers/percpu_rq.h:45`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/percpu_rq.h#L45) | `#define RQ_DEPTH` |
| `RQ_RESCAN_PERIOD` | macro | [`headers/percpu_rq.h:46`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/percpu_rq.h#L46) | `#define RQ_RESCAN_PERIOD` |
| `RQ_VALIDATE_ATTEMPTS` | macro | [`headers/percpu_rq.h:47`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/percpu_rq.h#L47) | `#define RQ_VALIDATE_ATTEMPTS` |
| `WQ_NONE_HINT` | macro | [`headers/percpu_rq.h:48`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/percpu_rq.h#L48) | `#define WQ_NONE_HINT` |
| `percpu_rq_t` | struct | [`headers/percpu_rq.h:50`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/percpu_rq.h#L50) | `` |
| `rq_empty` | function | [`headers/percpu_rq.h:65`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/percpu_rq.h#L65) | `int rq_empty(int cpu);` |
| `rq_enqueue` | function | [`headers/percpu_rq.h:62`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/percpu_rq.h#L62) | `void rq_enqueue(int cpu, int pid);` |
| `rq_init` | function | [`headers/percpu_rq.h:61`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/percpu_rq.h#L61) | `void rq_init(void);` |
| `rq_note_poll` | function | [`headers/percpu_rq.h:67`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/percpu_rq.h#L67) | `void rq_note_poll(int cpu);` |
| `rq_pop_local` | function | [`headers/percpu_rq.h:63`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/percpu_rq.h#L63) | `int rq_pop_local(int cpu);` |
| `rq_should_rescan` | function | [`headers/percpu_rq.h:66`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/percpu_rq.h#L66) | `int rq_should_rescan(int cpu);` |
| `rq_stats` | function | [`headers/percpu_rq.h:68`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/percpu_rq.h#L68) | `void rq_stats(int cpu, unsigned long *hits, unsigned long *steals, unsigned long *drops);` |
| `rq_steal_once` | function | [`headers/percpu_rq.h:64`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/percpu_rq.h#L64) | `int rq_steal_once(int self_cpu, int *from_cpu);` |
| `PIPE_CAP_DEFAULT` | macro | [`headers/pipe.h:21`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/pipe.h#L21) | `#define PIPE_CAP_DEFAULT` |
| `PIPE_CAP_MAX` | macro | [`headers/pipe.h:22`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/pipe.h#L22) | `#define PIPE_CAP_MAX` |
| `PIPE_CFG_DEFAULT` | macro | [`headers/pipe.h:42`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/pipe.h#L42) | `#define PIPE_CFG_DEFAULT` |
| `PIPE_EMPTY` | macro | [`headers/pipe.h:25`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/pipe.h#L25) | `#define PIPE_EMPTY` |
| `PIPE_ERR_BOUND` | macro | [`headers/pipe.h:24`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/pipe.h#L24) | `#define PIPE_ERR_BOUND` |
| `PIPE_H` | macro | [`headers/pipe.h:19`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/pipe.h#L19) | `#define PIPE_H` |
| `ends` | function | [`headers/pipe.h:4`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/pipe.h#L4) | `* * Single source of truth for the pipe byte ring shared by the kernel * pipe ends (fs/kfile.c), the pipe/dup/dup2...` |
| `pipe_cfg_t` | struct | [`headers/pipe.h:36`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/pipe.h#L36) | `` |
| `pipe_ring_avail` | function | [`headers/pipe.h:62`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/pipe.h#L62) | `static inline unsigned pipe_ring_avail(const pipe_ring_t *r)` |
| `pipe_ring_close_writer` | function | [`headers/pipe.h:116`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/pipe.h#L116) | `static inline int pipe_ring_close_writer(pipe_ring_t *r)` |
| `pipe_ring_init` | function | [`headers/pipe.h:46`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/pipe.h#L46) | `static inline int pipe_ring_init(pipe_ring_t *r, unsigned char *buf,         unsigned cap)` |
| `pipe_ring_space` | function | [`headers/pipe.h:69`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/pipe.h#L69) | `static inline unsigned pipe_ring_space(const pipe_ring_t *r)` |
| `pipe_ring_stat` | function | [`headers/pipe.h:125`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/pipe.h#L125) | `static inline int pipe_ring_stat(const pipe_ring_t *r, pipe_cfg_t *out)` |
| `pipe_ring_t` | struct | [`headers/pipe.h:27`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/pipe.h#L27) | `` |
| `pipe_ring_write` | function | [`headers/pipe.h:77`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/pipe.h#L77) | `static inline unsigned pipe_ring_write(pipe_ring_t *r,         const unsigned char *src, unsigned...` |
| `QGA_BAUD_DIVISOR` | macro | [`headers/qga.h:25`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/qga.h#L25) | `#define QGA_BAUD_DIVISOR` |
| `QGA_COM2_BASE` | macro | [`headers/qga.h:5`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/qga.h#L5) | `#define QGA_COM2_BASE` |
| `QGA_COM2_IRQ` | macro | [`headers/qga.h:6`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/qga.h#L6) | `#define QGA_COM2_IRQ` |
| `QGA_FILE_MAX` | macro | [`headers/qga.h:46`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/qga.h#L46) | `#define QGA_FILE_MAX` |
| `QGA_FILE_READ_MAX` | macro | [`headers/qga.h:34`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/qga.h#L34) | `#define QGA_FILE_READ_MAX` |
| `QGA_H` | macro | [`headers/qga.h:2`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/qga.h#L2) | `#define QGA_H` |
| `QGA_KEY_MAX` | macro | [`headers/qga.h:38`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/qga.h#L38) | `#define QGA_KEY_MAX` |
| `QGA_LINE_MAX` | macro | [`headers/qga.h:30`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/qga.h#L30) | `#define QGA_LINE_MAX` |
| `QGA_MAX_DEPTH` | macro | [`headers/qga.h:42`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/qga.h#L42) | `#define QGA_MAX_DEPTH` |
| `QGA_MAX_PAIRS` | macro | [`headers/qga.h:37`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/qga.h#L37) | `#define QGA_MAX_PAIRS` |
| `QGA_RESP_MAX` | macro | [`headers/qga.h:31`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/qga.h#L31) | `#define QGA_RESP_MAX` |
| `QGA_STR_MAX` | macro | [`headers/qga.h:39`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/qga.h#L39) | `#define QGA_STR_MAX` |
| `QGA_UART_DLL` | macro | [`headers/qga.h:11`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/qga.h#L11) | `#define QGA_UART_DLL` |
| `QGA_UART_DLM` | macro | [`headers/qga.h:12`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/qga.h#L12) | `#define QGA_UART_DLM` |
| `QGA_UART_FCR` | macro | [`headers/qga.h:14`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/qga.h#L14) | `#define QGA_UART_FCR` |
| `QGA_UART_FCR_CFG` | macro | [`headers/qga.h:22`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/qga.h#L22) | `#define QGA_UART_FCR_CFG` |
| `QGA_UART_IER` | macro | [`headers/qga.h:13`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/qga.h#L13) | `#define QGA_UART_IER` |
| `QGA_UART_LCR` | macro | [`headers/qga.h:15`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/qga.h#L15) | `#define QGA_UART_LCR` |
| `QGA_UART_LCR_8N1` | macro | [`headers/qga.h:21`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/qga.h#L21) | `#define QGA_UART_LCR_8N1` |
| `QGA_UART_LCR_DLAB` | macro | [`headers/qga.h:20`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/qga.h#L20) | `#define QGA_UART_LCR_DLAB` |
| `QGA_UART_LSR` | macro | [`headers/qga.h:16`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/qga.h#L16) | `#define QGA_UART_LSR` |
| `QGA_UART_LSR_RX_RDY` | macro | [`headers/qga.h:19`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/qga.h#L19) | `#define QGA_UART_LSR_RX_RDY` |
| `QGA_UART_LSR_TX_RDY` | macro | [`headers/qga.h:18`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/qga.h#L18) | `#define QGA_UART_LSR_TX_RDY` |
| `QGA_UART_MCR` | macro | [`headers/qga.h:17`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/qga.h#L17) | `#define QGA_UART_MCR` |
| `QGA_UART_MCR_CFG` | macro | [`headers/qga.h:23`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/qga.h#L23) | `#define QGA_UART_MCR_CFG` |
| `QGA_UART_RBR` | macro | [`headers/qga.h:10`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/qga.h#L10) | `#define QGA_UART_RBR` |
| `QGA_UART_THR` | macro | [`headers/qga.h:9`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/qga.h#L9) | `#define QGA_UART_THR` |
| `qga_init` | function | [`headers/qga.h:48`](https://github.com/grisuno/miniOS/blob/f352c8e674526e14546caced1e68d8254c6bce72/headers/qga.h#L48) | `void qga_init(void);` |

Next: [SYMBOLS_p6.md](Agent-SYMBOLS_p6)
