# headers: kernel

*Community 0 | 157 files | cohesion 0.90*

## Definition

This community groups 157 file(s) rooted at `headers` with dominant language c (cohesion 0.90). Central symbols: `A20_CONTROL_PORT`, `A20_ENABLE_BIT`, `A20_RESET_CLEAR_MASK`, `ACPI_BOOT_ARCH_8042`, `ACPI_ENABLE_WAIT_MS`, `ACPI_FADT_BOOT_ARCH_OFF`, `ACPI_FADT_DSDT_OFF`, `ACPI_FADT_ENABLE_OFF`. Core file: [`headers/kernel.h`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/headers/kernel.h) (419 symbols). Documented purpose: SMP application-processor bootstrap stub..

## Files

### `headers` (47 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`headers/acpi.h`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/headers/acpi.h) | h | utility | 34 | yes |
| [`headers/acpi_hw.h`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/headers/acpi_hw.h) | h | utility | 8 | yes |

### `kernel` (27 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`kernel/acpi.c`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/acpi.c) | c | utility | 69 | yes |
| [`kernel/acpi_hw.c`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/acpi_hw.c) | c | utility | 33 | yes |

### `tests` (27 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/test_acpi.c`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tests/test_acpi.c) | c | testing | 34 | yes |
| [`tests/test_cred.c`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/tests/test_cred.c) | c | testing | 13 | yes |

### `drivers` (16 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`drivers/ahci.c`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/drivers/ahci.c) | c | infrastructure | 130 | yes |

### `headers/drivers` (11 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`headers/drivers/ahci.h`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/headers/drivers/ahci.h) | h | infrastructure | 11 | yes |

### `fs` (7 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`fs/ext4.c`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/fs/ext4.c) | c | utility | 39 | yes |

### `.` (4 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`kernel.c`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel.c) | c | utility | 17 | yes |

### `kernel/mm` (4 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`kernel/mm/cow.c`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/mm/cow.c) | c | utility | 28 | yes |

### `headers/arch/x86` (3 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`headers/arch/x86/cpu_setup.h`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/headers/arch/x86/cpu_setup.h) | h | infrastructure | 2 | yes |

### `arch/x86` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`arch/x86/ap_entry.S`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/arch/x86/ap_entry.S) | S | utility | 9 | yes |

### `arch/x86/boot` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`arch/x86/boot/stage1.S`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/arch/x86/boot/stage1.S) | S | utility | 11 | yes |

### `net` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`net/net.c`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/net/net.c) | c | utility | 157 | yes |

### `boot` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`boot/uefi_stub.c`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/boot/uefi_stub.c) | c | testing | 52 | yes |

### `headers/arch/x86/boot` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`headers/arch/x86/boot/bootdefs.h`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/headers/arch/x86/boot/bootdefs.h) | h | utility | 167 | yes |

### `headers/kernel` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`headers/kernel/console_in.h`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/headers/kernel/console_in.h) | h | utility | 12 | yes |

### `headers/net` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`headers/net/rtl8139.h`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/headers/net/rtl8139.h) | h | utility | 8 | no |

### `progs/src` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`progs/src/lxabi.c`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/progs/src/lxabi.c) | c | utility | 61 | yes |

*... and 137 more files in this community.*


## Key Symbols

- `ap_stub_start` (function, [`arch/x86/ap_entry.S:21`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/arch/x86/ap_entry.S#L21))
- `ap_pm` (function, [`arch/x86/ap_entry.S:39`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/arch/x86/ap_entry.S#L39))
- `ap_lm` (function, [`arch/x86/ap_entry.S:62`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/arch/x86/ap_entry.S#L62))
- `ap_patch_slot` (function, [`arch/x86/ap_entry.S:80`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/arch/x86/ap_entry.S#L80))
- `ap_gdt32` (function, [`arch/x86/ap_entry.S:84`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/arch/x86/ap_entry.S#L84))
- `ap_gdt32_ptr` (function, [`arch/x86/ap_entry.S:88`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/arch/x86/ap_entry.S#L88)) - movw %ax, %ss /* Load smp_ap_entry()'s address from the BSP-patched slot and go. mov ap_patch_slot(%
- `ap_gdt32_end` (function, [`arch/x86/ap_entry.S:91`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/arch/x86/ap_entry.S#L91))
- `ap_gdt64_ptr` (function, [`arch/x86/ap_entry.S:93`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/arch/x86/ap_entry.S#L93))
- `ap_stub_end` (function, [`arch/x86/ap_entry.S:98`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/arch/x86/ap_entry.S#L98))
- `main` (function, [`arch/x86/boot/stage1.S:28`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/arch/x86/boot/stage1.S#L28))
- `normalize` (function, [`arch/x86/boot/stage1.S:32`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/arch/x86/boot/stage1.S#L32))
- `no_extensions` (function, [`arch/x86/boot/stage1.S:78`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/arch/x86/boot/stage1.S#L78))
- `read_failed` (function, [`arch/x86/boot/stage1.S:82`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/arch/x86/boot/stage1.S#L82))
- `fail` (function, [`arch/x86/boot/stage1.S:85`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/arch/x86/boot/stage1.S#L85))
- `halt` (function, [`arch/x86/boot/stage1.S:88`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/arch/x86/boot/stage1.S#L88))
- `puts` (function, [`arch/x86/boot/stage1.S:93`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/arch/x86/boot/stage1.S#L93))
- `puts_next` (function, [`arch/x86/boot/stage1.S:97`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/arch/x86/boot/stage1.S#L97))
- `puts_done` (function, [`arch/x86/boot/stage1.S:103`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/arch/x86/boot/stage1.S#L103))
- `msg_no_lba` (function, [`arch/x86/boot/stage1.S:107`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/arch/x86/boot/stage1.S#L107))
- `msg_read` (function, [`arch/x86/boot/stage1.S:109`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/arch/x86/boot/stage1.S#L109))
- `stage2_main` (function, [`arch/x86/boot/stage2.S:39`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/arch/x86/boot/stage2.S#L39))
- `a20_ready` (function, [`arch/x86/boot/stage2.S:54`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/arch/x86/boot/stage2.S#L54))
- `load_chunk` (function, [`arch/x86/boot/stage2.S:69`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/arch/x86/boot/stage2.S#L69))
- `chunk_size_ready` (function, [`arch/x86/boot/stage2.S:74`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/arch/x86/boot/stage2.S#L74))
- `read_piece` (function, [`arch/x86/boot/stage2.S:81`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/arch/x86/boot/stage2.S#L81))
- `piece_size_ready` (function, [`arch/x86/boot/stage2.S:86`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/arch/x86/boot/stage2.S#L86))
- `chunk_copy` (function, [`arch/x86/boot/stage2.S:118`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/arch/x86/boot/stage2.S#L118))
- `chunk_leave_pm` (function, [`arch/x86/boot/stage2.S:131`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/arch/x86/boot/stage2.S#L131))
- `chunk_resume` (function, [`arch/x86/boot/stage2.S:141`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/arch/x86/boot/stage2.S#L141))
- `enter_long_mode` (function, [`arch/x86/boot/stage2.S:162`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/arch/x86/boot/stage2.S#L162))

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 361
- Cross-boundary resolved imports (EXTRACTED): 42

## Connections

- [EXTRACTED] depends_on community 0 <-> 5 (strength 0.9): Extracted import edge crosses communities: drivers/kbd.c imports headers/wm_events.h.
- [EXTRACTED] depends_on community 0 <-> 2 (strength 0.9): Extracted import edge crosses communities: drivers/pcm2.c imports headers/pcm_ring.h.
- [EXTRACTED] depends_on community 4 <-> 0 (strength 0.9): Extracted import edge crosses communities: headers/tls_port.h imports headers/kernel.h.
- [EXTRACTED] depends_on community 0 <-> 8 (strength 0.9): Extracted import edge crosses communities: kernel/sched.c imports headers/tick.h.
- [EXTRACTED] depends_on community 0 <-> 7 (strength 0.9): Extracted import edge crosses communities: kernel/syscalls.c imports headers/batch.h.
- [INFERRED] shares_context community 0 <-> 6 (strength 0.5): Inferred shared context (layer utility) with no import path between community 0 (headers: kernel) and community 6 (progs/doomgeneric: net_defs).
- [INFERRED] shares_context community 0 <-> 10 (strength 0.5): Inferred shared context (language c and layer utility) with no import path between community 0 (headers: kernel) and community 10 (orphans).

## Risks

- [taint high] [`mcp/minios_mcp.py`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_mcp.py) -> [`kernel/signal.c`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/kernel/signal.c) via `subprocess` (1 hops)
- [taint high] [`mcp/minios_mcp.py`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_mcp.py) -> [`headers/ksignal.h`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/headers/ksignal.h) via `subprocess` (2 hops)
- [taint high] [`mcp/minios_mcp.py`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_mcp.py) -> [`headers/sched.h`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/headers/sched.h) via `subprocess` (2 hops)
- [taint high] [`mcp/minios_mcp.py`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_mcp.py) -> [`headers/sanitize.h`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/headers/sanitize.h) via `subprocess` (2 hops)
- [taint high] [`mcp/minios_mcp.py`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_mcp.py) -> [`headers/vma.h`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/headers/vma.h) via `subprocess` (3 hops)
- [taint high] [`mcp/minios_mcp.py`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_mcp.py) -> [`headers/spinlock.h`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/headers/spinlock.h) via `subprocess` (3 hops)
- [taint high] [`mcp/minios_mcp.py`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/mcp/minios_mcp.py) -> [`headers/cred.h`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/headers/cred.h) via `subprocess` (3 hops)
- [dataflow UNCHECKED_ALLOC] [`boot/uefi_stub.c:564`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/boot/uefi_stub.c#L564) `efi_main` `rc`: Result of allocator stored in `rc` is never checked against NULL.
- [dataflow DEAD_STORE] [`drivers/ahci.c:364`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/drivers/ahci.c#L364) `ahc_port_start` `fis`: `fis` assigned at line 364 but never read afterwards.
- [dataflow DEAD_STORE] [`drivers/sb16.c:259`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/drivers/sb16.c#L259) `sb16_pump` `dst`: `dst` assigned at line 259 but never read afterwards.
- [dataflow DEAD_STORE] [`drivers/sb16.c:531`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/drivers/sb16.c#L531) `sb16_init` `major`: `major` assigned at line 531 but never read afterwards.
- [dataflow DEAD_STORE] [`drivers/virtio_blk.c:169`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/drivers/virtio_blk.c#L169) `vblk_desc` `d`: `d` assigned at line 169 but never read afterwards.
- [dataflow DEAD_STORE] [`drivers/virtio_blk.c:189`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/drivers/virtio_blk.c#L189) `vblk_avail_push` `a`: `a` assigned at line 189 but never read afterwards.
- [dataflow DEAD_STORE] [`drivers/virtio_net.c:146`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/drivers/virtio_net.c#L146) `vnet_desc` `d`: `d` assigned at line 146 but never read afterwards.
- [dataflow DEAD_STORE] [`fs/kfile.c:104`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/fs/kfile.c#L104) `kpipe_pair` `ref`: `ref` assigned at line 104 but never read afterwards.

## Open Questions

- Why do 15 file(s) lack file-level docs (e.g. [`arch/x86/syscall_entry.S`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/arch/x86/syscall_entry.S))? What purpose do they serve?
- What would break if the most connected file in headers: kernel changed?
- Should headers: kernel be split, given cohesion 0.90?

## Sources

- [`arch/x86/ap_entry.S`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/arch/x86/ap_entry.S)
- [`arch/x86/boot/stage1.S`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/arch/x86/boot/stage1.S)
- [`arch/x86/boot/stage2.S`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/arch/x86/boot/stage2.S)
- [`arch/x86/syscall_entry.S`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/arch/x86/syscall_entry.S)
- [`boot/uefi_stub.c`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/boot/uefi_stub.c)
- [`drivers/ahci.c`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/drivers/ahci.c)
- [`drivers/block.c`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/drivers/block.c)
- [`drivers/driver.c`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/drivers/driver.c)
- [`drivers/ide.c`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/drivers/ide.c)
- [`drivers/kbd.c`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/drivers/kbd.c)
- [`drivers/mouse.c`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/drivers/mouse.c)
- [`drivers/nvme.c`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/drivers/nvme.c)
- [`drivers/pcm2.c`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/drivers/pcm2.c)
- [`drivers/pcspk.c`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/drivers/pcspk.c)
- [`drivers/rtc.c`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/drivers/rtc.c)
- [`drivers/sb16.c`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/drivers/sb16.c)
- [`drivers/usbblk.c`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/drivers/usbblk.c)
- [`drivers/usbhid.c`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/drivers/usbhid.c)
- [`drivers/virtio_blk.c`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/drivers/virtio_blk.c)
- [`drivers/virtio_net.c`](https://github.com/grisuno/miniOS/blob/130ce29a8d8f818571c66a52e7aba46fc965b721/drivers/virtio_net.c)
- *... and 137 more*
