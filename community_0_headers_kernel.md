# headers: kernel

*Community 0 | 140 files | cohesion 0.84*

## Definition

This community groups 140 file(s) rooted at `headers` with dominant language c (cohesion 0.84). Central symbols: `A20_CONTROL_PORT`, `A20_ENABLE_BIT`, `A20_RESET_CLEAR_MASK`, `ACPI_BOOT_ARCH_8042`, `ACPI_ENABLE_WAIT_MS`, `ACPI_FADT_BOOT_ARCH_OFF`, `ACPI_FADT_DSDT_OFF`, `ACPI_FADT_ENABLE_OFF`. Core file: [`headers/kernel.h`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/headers/kernel.h) (412 symbols). Documented purpose: SMP application-processor bootstrap stub..

## Files

### `headers` (42 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`headers/acpi.h`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/headers/acpi.h) | h | utility | 34 | yes |
| [`headers/acpi_hw.h`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/headers/acpi_hw.h) | h | utility | 8 | yes |

### `kernel` (27 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`kernel/acpi.c`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/kernel/acpi.c) | c | utility | 69 | yes |
| [`kernel/acpi_hw.c`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/kernel/acpi_hw.c) | c | utility | 33 | yes |

### `tests` (26 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/test_acpi.c`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/tests/test_acpi.c) | c | testing | 34 | yes |
| [`tests/test_batch.c`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/tests/test_batch.c) | c | testing | 3 | yes |

### `drivers` (15 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`drivers/ahci.c`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/drivers/ahci.c) | c | infrastructure | 130 | yes |
| [`drivers/block.c`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/drivers/block.c) | c | infrastructure | 19 | yes |

### `headers/drivers` (10 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`headers/drivers/ahci.h`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/headers/drivers/ahci.h) | h | infrastructure | 11 | yes |
| [`headers/drivers/kbd.h`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/headers/drivers/kbd.h) | h | infrastructure | 24 | yes |

### `.` (4 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`kernel.c`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/kernel.c) | c | utility | 15 | yes |
| [`qga.c`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/qga.c) | c | utility | 27 | yes |

### `kernel/mm` (4 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`kernel/mm/cow.c`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/kernel/mm/cow.c) | c | utility | 28 | yes |

### `headers/arch/x86` (3 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`headers/arch/x86/cpu_setup.h`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/headers/arch/x86/cpu_setup.h) | h | infrastructure | 2 | yes |

### `arch/x86` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`arch/x86/ap_entry.S`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/arch/x86/ap_entry.S) | S | utility | 9 | yes |

### `arch/x86/boot` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`arch/x86/boot/stage1.S`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/arch/x86/boot/stage1.S) | S | utility | 11 | yes |

### `fs` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`fs/minifs.c`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/fs/minifs.c) | c | utility | 67 | yes |

### `boot` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`boot/uefi_stub.c`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/boot/uefi_stub.c) | c | testing | 52 | yes |

### `headers/arch/x86/boot` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`headers/arch/x86/boot/bootdefs.h`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/headers/arch/x86/boot/bootdefs.h) | h | utility | 167 | yes |

### `headers/kernel` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`headers/kernel/console_in.h`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/headers/kernel/console_in.h) | h | utility | 12 | yes |

*... and 120 more files in this community.*


## Key Symbols

- `ap_stub_start` (function, [`arch/x86/ap_entry.S:21`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/arch/x86/ap_entry.S#L21))
- `ap_pm` (function, [`arch/x86/ap_entry.S:39`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/arch/x86/ap_entry.S#L39))
- `ap_lm` (function, [`arch/x86/ap_entry.S:62`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/arch/x86/ap_entry.S#L62))
- `ap_patch_slot` (function, [`arch/x86/ap_entry.S:80`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/arch/x86/ap_entry.S#L80))
- `ap_gdt32` (function, [`arch/x86/ap_entry.S:84`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/arch/x86/ap_entry.S#L84))
- `ap_gdt32_ptr` (function, [`arch/x86/ap_entry.S:88`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/arch/x86/ap_entry.S#L88)) - movw %ax, %ss /* Load smp_ap_entry()'s address from the BSP-patched slot and go. mov ap_patch_slot(%
- `ap_gdt32_end` (function, [`arch/x86/ap_entry.S:91`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/arch/x86/ap_entry.S#L91))
- `ap_gdt64_ptr` (function, [`arch/x86/ap_entry.S:93`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/arch/x86/ap_entry.S#L93))
- `ap_stub_end` (function, [`arch/x86/ap_entry.S:98`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/arch/x86/ap_entry.S#L98))
- `main` (function, [`arch/x86/boot/stage1.S:28`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/arch/x86/boot/stage1.S#L28))
- `normalize` (function, [`arch/x86/boot/stage1.S:32`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/arch/x86/boot/stage1.S#L32))
- `no_extensions` (function, [`arch/x86/boot/stage1.S:78`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/arch/x86/boot/stage1.S#L78))
- `read_failed` (function, [`arch/x86/boot/stage1.S:82`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/arch/x86/boot/stage1.S#L82))
- `fail` (function, [`arch/x86/boot/stage1.S:85`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/arch/x86/boot/stage1.S#L85))
- `halt` (function, [`arch/x86/boot/stage1.S:88`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/arch/x86/boot/stage1.S#L88))
- `puts` (function, [`arch/x86/boot/stage1.S:93`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/arch/x86/boot/stage1.S#L93))
- `puts_next` (function, [`arch/x86/boot/stage1.S:97`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/arch/x86/boot/stage1.S#L97))
- `puts_done` (function, [`arch/x86/boot/stage1.S:103`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/arch/x86/boot/stage1.S#L103))
- `msg_no_lba` (function, [`arch/x86/boot/stage1.S:107`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/arch/x86/boot/stage1.S#L107))
- `msg_read` (function, [`arch/x86/boot/stage1.S:109`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/arch/x86/boot/stage1.S#L109))
- `stage2_main` (function, [`arch/x86/boot/stage2.S:39`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/arch/x86/boot/stage2.S#L39))
- `a20_ready` (function, [`arch/x86/boot/stage2.S:54`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/arch/x86/boot/stage2.S#L54))
- `load_chunk` (function, [`arch/x86/boot/stage2.S:69`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/arch/x86/boot/stage2.S#L69))
- `chunk_size_ready` (function, [`arch/x86/boot/stage2.S:74`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/arch/x86/boot/stage2.S#L74))
- `read_piece` (function, [`arch/x86/boot/stage2.S:81`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/arch/x86/boot/stage2.S#L81))
- `piece_size_ready` (function, [`arch/x86/boot/stage2.S:86`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/arch/x86/boot/stage2.S#L86))
- `chunk_copy` (function, [`arch/x86/boot/stage2.S:118`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/arch/x86/boot/stage2.S#L118))
- `chunk_leave_pm` (function, [`arch/x86/boot/stage2.S:131`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/arch/x86/boot/stage2.S#L131))
- `chunk_resume` (function, [`arch/x86/boot/stage2.S:141`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/arch/x86/boot/stage2.S#L141))
- `enter_long_mode` (function, [`arch/x86/boot/stage2.S:162`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/arch/x86/boot/stage2.S#L162))

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 293
- Cross-boundary resolved imports (EXTRACTED): 56

## Connections

- [EXTRACTED] depends_on community 0 <-> 8 (strength 0.9): Extracted import edge crosses communities: drivers/block.c imports headers/block.h.
- [EXTRACTED] depends_on community 0 <-> 2 (strength 0.9): Extracted import edge crosses communities: drivers/pcm2.c imports headers/pcm_ring.h.
- [EXTRACTED] depends_on community 6 <-> 0 (strength 0.9): Extracted import edge crosses communities: drivers/virtio_net.c imports headers/drivers/pci.h.
- [EXTRACTED] depends_on community 0 <-> 5 (strength 0.9): Extracted import edge crosses communities: headers/vga_fb.h imports headers/wm_notify.h.
- [EXTRACTED] depends_on community 0 <-> 4 (strength 0.9): Extracted import edge crosses communities: kernel/syscalls.c imports headers/ktime.h.
- [INFERRED] shares_context community 0 <-> 7 (strength 0.5): Inferred shared context (layer utility) with no import path between community 0 (headers: kernel) and community 7 (progs/doomgeneric: net_defs).
- [INFERRED] shares_context community 0 <-> 9 (strength 0.5): Inferred shared context (layer utility) with no import path between community 0 (headers: kernel) and community 9 (tools: doom_pwad).
- [INFERRED] shares_context community 0 <-> 10 (strength 0.5): Inferred shared context (language c and layer utility) with no import path between community 0 (headers: kernel) and community 10 (orphans).

## Risks

- [layer strict] [`tests/test_httpd.c`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/tests/test_httpd.c) (testing) -> [`headers/httpd.h`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/headers/httpd.h) (presentation)
- [dataflow UNCHECKED_ALLOC] [`boot/uefi_stub.c:564`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/boot/uefi_stub.c#L564) `efi_main` `rc`: Result of allocator stored in `rc` is never checked against NULL.
- [dataflow DEAD_STORE] [`drivers/ahci.c:364`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/drivers/ahci.c#L364) `ahc_port_start` `fis`: `fis` assigned at line 364 but never read afterwards.
- [dataflow DEAD_STORE] [`drivers/sb16.c:259`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/drivers/sb16.c#L259) `sb16_pump` `dst`: `dst` assigned at line 259 but never read afterwards.
- [dataflow DEAD_STORE] [`drivers/sb16.c:531`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/drivers/sb16.c#L531) `sb16_init` `major`: `major` assigned at line 531 but never read afterwards.
- [dataflow DEAD_STORE] [`drivers/virtio_blk.c:169`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/drivers/virtio_blk.c#L169) `vblk_desc` `d`: `d` assigned at line 169 but never read afterwards.
- [dataflow DEAD_STORE] [`drivers/virtio_blk.c:189`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/drivers/virtio_blk.c#L189) `vblk_avail_push` `a`: `a` assigned at line 189 but never read afterwards.
- [dataflow UNINIT_USE] [`kernel/loader.c:932`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/kernel/loader.c#L932) `ldso_bind_into` `symname`: `symname` may be read before initialization (declared line 896).
- [dataflow DEAD_STORE] [`kernel/loader.c:1278`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/kernel/loader.c#L1278) `load_exec_elf` `base`: `base` assigned at line 1278 but never read afterwards.
- [dataflow DEAD_STORE] [`kernel/loader.c:1283`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/kernel/loader.c#L1283) `load_exec_elf` `max_end`: `max_end` assigned at line 1283 but never read afterwards.
- [dataflow DEAD_STORE] [`kernel/mm/cow.c:117`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/kernel/mm/cow.c#L117) `cow_rehash` `ref`: `ref` assigned at line 117 but never read afterwards.
- [dataflow DEAD_STORE] [`kernel/mm/paging.c:44`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/kernel/mm/paging.c#L44) `mm_setup_protections` `pd`: `pd` assigned at line 44 but never read afterwards.
- [dataflow DEAD_STORE] [`kernel/mm/paging.c:726`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/kernel/mm/paging.c#L726) `honest` `pt`: `pt` assigned at line 726 but never read afterwards.
- [dataflow DEAD_STORE] [`kernel/sched.c:632`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/kernel/sched.c#L632) `irqstat_report` `txf`: `txf` assigned at line 632 but never read afterwards.
- [dataflow DEAD_STORE] [`kernel/sched.c:1399`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/kernel/sched.c#L1399) `syscall` `wheel`: `wheel` assigned at line 1399 but never read afterwards.

## Open Questions

- Why do 11 file(s) lack file-level docs (e.g. [`arch/x86/syscall_entry.S`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/arch/x86/syscall_entry.S))? What purpose do they serve?
- What would break if the most connected file in headers: kernel changed?
- Should headers: kernel be split, given cohesion 0.84?

## Sources

- [`arch/x86/ap_entry.S`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/arch/x86/ap_entry.S)
- [`arch/x86/boot/stage1.S`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/arch/x86/boot/stage1.S)
- [`arch/x86/boot/stage2.S`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/arch/x86/boot/stage2.S)
- [`arch/x86/syscall_entry.S`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/arch/x86/syscall_entry.S)
- [`boot/uefi_stub.c`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/boot/uefi_stub.c)
- [`drivers/ahci.c`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/drivers/ahci.c)
- [`drivers/block.c`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/drivers/block.c)
- [`drivers/driver.c`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/drivers/driver.c)
- [`drivers/ide.c`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/drivers/ide.c)
- [`drivers/kbd.c`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/drivers/kbd.c)
- [`drivers/mouse.c`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/drivers/mouse.c)
- [`drivers/nvme.c`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/drivers/nvme.c)
- [`drivers/pcm2.c`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/drivers/pcm2.c)
- [`drivers/pcspk.c`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/drivers/pcspk.c)
- [`drivers/rtc.c`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/drivers/rtc.c)
- [`drivers/sb16.c`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/drivers/sb16.c)
- [`drivers/usbblk.c`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/drivers/usbblk.c)
- [`drivers/usbhid.c`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/drivers/usbhid.c)
- [`drivers/virtio_blk.c`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/drivers/virtio_blk.c)
- [`drivers/xhci.c`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/drivers/xhci.c)
- *... and 120 more*
