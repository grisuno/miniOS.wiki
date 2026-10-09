# tools: lxabi

*Community 4 | 29 files | cohesion 0.78*

## Definition

This community groups 29 file(s) rooted at `tools` with dominant language py (cohesion 0.78). Central symbols: `AddonError`, `AddonState`, `CHECK`, `Client`, `Config`, `DG_DrawFrame`, `DG_GetKey`, `DG_GetTicksMs`. Core file: [`progs/src/lxabi.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxabi.c) (57 symbols). Documented purpose: pure time-conversion helpers shared by the kernel clock.

## Files

### `tools` (18 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tools/boot_wl.py`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/tools/boot_wl.py) | py | utility | 15 | yes |
| [`tools/gdb_repro.py`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/tools/gdb_repro.py) | py | utility | 4 | yes |
| [`tools/minios_cli.py`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/tools/minios_cli.py) | py | utility | 6 | yes |
| [`tools/minios_gui.py`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/tools/minios_gui.py) | py | utility | 9 | yes |
| [`tools/minios_hyper.py`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/tools/minios_hyper.py) | py | utility | 51 | yes |
| [`tools/probe_compute_vga.py`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/tools/probe_compute_vga.py) | py | utility | 6 | yes |
| [`tools/probe_minicraft.py`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/tools/probe_minicraft.py) | py | utility | 6 | yes |
| [`tools/qga_client.py`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/tools/qga_client.py) | py | infrastructure | 4 | yes |
| [`tools/repro_gui.py`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/tools/repro_gui.py) | py | utility | 10 | yes |

### `mcp` (4 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`mcp/mcp_dbg_driver.py`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/mcp/mcp_dbg_driver.py) | py | infrastructure | 6 | yes |
| [`mcp/mcp_dogfood.py`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/mcp/mcp_dogfood.py) | py | utility | 6 | yes |
| [`mcp/minios_addons.py`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/mcp/minios_addons.py) | py | utility | 16 | yes |
| [`mcp/minios_mcp.py`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/mcp/minios_mcp.py) | py | utility | 51 | yes |

### `tests` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/test_ktime.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/tests/test_ktime.c) | c | testing | 2 | yes |
| [`tests/test_vma_bench.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/tests/test_vma_bench.c) | c | testing | 6 | yes |

### `headers` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`headers/ktime.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/headers/ktime.h) | h | utility | 3 | yes |

### `kernel` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`kernel/time.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/kernel/time.c) | c | utility | 4 | yes |

### `progs/doomgeneric` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`progs/doomgeneric/doomgeneric_xlib.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/doomgeneric_xlib.c) | c | utility | 9 | no |

### `progs/src` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`progs/src/lxabi.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxabi.c) | c | utility | 57 | yes |

### `progs/tls_u` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`progs/tls_u/tls_u_port.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/tls_u/tls_u_port.c) | c | utility | 15 | yes |

*... and 9 more files in this community.*


## Key Symbols

- `KTIME_H` (macro, [`headers/ktime.h:2`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/headers/ktime.h#L2)) `#define KTIME_H`
- `ktime_us_from_delta` (function, [`headers/ktime.h:19`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/headers/ktime.h#L19)) `static inline unsigned long ktime_us_from_delta(unsigned long delta_ticks,`
- `wall_us_from_parts` (function, [`headers/ktime.h:30`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/headers/ktime.h#L30)) `static inline unsigned long wall_us_from_parts(unsigned long base_sec,` - wall_us_from_parts: wall-clock microseconds from an RTC-anchored base. base_sec is the last seen RTC
- `ktime_rdtsc` (function, [`kernel/time.c:13`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/kernel/time.c#L13)) `static unsigned long ktime_rdtsc(void)`
- `ktime_init` (function, [`kernel/time.c:19`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/kernel/time.c#L19)) `static void ktime_init(void)`
- `ktime_ms` (function, [`kernel/time.c:33`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/kernel/time.c#L33)) `unsigned long ktime_ms(void)`
- `ktime_us` (function, [`kernel/time.c:41`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/kernel/time.c#L41)) `unsigned long ktime_us(void)` - Microsecond resolution over the same calibrated ratio (Phase 0.2/0.3: clock_gettime nsec and gettime
- `Client` (class, [`mcp/mcp_dbg_driver.py:15`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/mcp/mcp_dbg_driver.py#L15)) `class Client`
- `__init__` (method, [`mcp/mcp_dbg_driver.py:16`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/mcp/mcp_dbg_driver.py#L16)) `def __init__(self)`
- `request` (method, [`mcp/mcp_dbg_driver.py:28`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/mcp/mcp_dbg_driver.py#L28)) `def request(self, method, params)`
- `tool` (method, [`mcp/mcp_dbg_driver.py:46`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/mcp/mcp_dbg_driver.py#L46)) `def tool(self, name, params)`
- `close` (method, [`mcp/mcp_dbg_driver.py:54`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/mcp/mcp_dbg_driver.py#L54)) `def close(self)`
- `main` (method, [`mcp/mcp_dbg_driver.py:64`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/mcp/mcp_dbg_driver.py#L64)) `def main()`
- `Client` (class, [`mcp/mcp_dogfood.py:19`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/mcp/mcp_dogfood.py#L19)) `class Client`
- `__init__` (method, [`mcp/mcp_dogfood.py:20`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/mcp/mcp_dogfood.py#L20)) `def __init__(self, addons_dir)`
- `request` (method, [`mcp/mcp_dogfood.py:40`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/mcp/mcp_dogfood.py#L40)) `def request(self, method, params)`
- `tool` (method, [`mcp/mcp_dogfood.py:58`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/mcp/mcp_dogfood.py#L58)) `def tool(self, name, params)`
- `close` (method, [`mcp/mcp_dogfood.py:68`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/mcp/mcp_dogfood.py#L68)) `def close(self)`
- `main` (method, [`mcp/mcp_dogfood.py:78`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/mcp/mcp_dogfood.py#L78)) `def main()`
- `AddonError` (class, [`mcp/minios_addons.py:56`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/mcp/minios_addons.py#L56)) `class AddonError(Exception)` - Expected marketplace failure, reported to the client as isError.
- `_clean` (method, [`mcp/minios_addons.py:62`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/mcp/minios_addons.py#L62)) `def _clean(s)`
- `_unquote` (method, [`mcp/minios_addons.py:66`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/mcp/minios_addons.py#L66)) `def _unquote(v)`
- `parse_addon_yaml` (method, [`mcp/minios_addons.py:73`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/mcp/minios_addons.py#L73)) `def parse_addon_yaml(text)` - Parse the strict YAML subset. Returns the addon dict.
- `fail` (method, [`mcp/minios_addons.py:85`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/mcp/minios_addons.py#L85)) `def fail(lineno, why)`
- `validate_addon` (method, [`mcp/minios_addons.py:205`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/mcp/minios_addons.py#L205)) `def validate_addon(addon, source)` - Check bounds and character sets. Raises AddonError.
- `validate_addon_path` (method, [`mcp/minios_addons.py:295`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/mcp/minios_addons.py#L295)) `def validate_addon_path(path)` - dst paths live on the ramdisk: relative, no '..', bounded charset.
- `validate_shell_line` (method, [`mcp/minios_addons.py:309`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/mcp/minios_addons.py#L309)) `def validate_shell_line(line)` - Build/verify lines are single printable-ASCII shell commands.
- `load_addons_dir` (method, [`mcp/minios_addons.py:323`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/mcp/minios_addons.py#L323)) `def load_addons_dir(addons_dir)` - Load every addon yaml; each entry is a dict or an error string.
- `split_for_editor` (method, [`mcp/minios_addons.py:347`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/mcp/minios_addons.py#L347)) `def split_for_editor(text)` - Split a source into editor-sized chunks. Raises AddonError.
- `exit_code_of` (method, [`mcp/minios_addons.py:372`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/mcp/minios_addons.py#L372)) `def exit_code_of(text)`

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 34
- Cross-boundary resolved imports (EXTRACTED): 9

## Connections

- [EXTRACTED] depends_on community 6 <-> 4 (strength 0.9): Extracted import edge crosses communities: headers/tls_port.h imports kernel/time.c.
- [EXTRACTED] depends_on community 0 <-> 4 (strength 0.9): Extracted import edge crosses communities: kernel/syscalls.c imports headers/ktime.h.
- [EXTRACTED] depends_on community 4 <-> 1 (strength 0.9): Extracted import edge crosses communities: progs/doomgeneric/doomgeneric_xlib.c imports progs/doomgeneric/doomkeys.h.
- [EXTRACTED] depends_on community 4 <-> 3 (strength 0.9): Extracted import edge crosses communities: progs/doomgeneric/doomgeneric_xlib.c imports kernel/string.c.
- [INFERRED] shares_context community 2 <-> 4 (strength 0.5): Inferred shared context (layer utility) with no import path between community 2 (progs/doomgeneric: p_spec) and community 4 (tools: lxabi).

## Risks

- [taint high] [`mcp/mcp_dbg_driver.py`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/mcp/mcp_dbg_driver.py) -> [`mcp/mcp_dbg_driver.py`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/mcp/mcp_dbg_driver.py) via `subprocess` (0 hops)
- [taint high] [`mcp/mcp_dbg_driver.py`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/mcp/mcp_dbg_driver.py) -> [`kernel/time.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/kernel/time.c) via `subprocess` (1 hops)
- [taint high] [`mcp/mcp_dbg_driver.py`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/mcp/mcp_dbg_driver.py) -> [`headers/ktime.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/headers/ktime.h) via `subprocess` (2 hops)
- [taint high] [`mcp/mcp_dogfood.py`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/mcp/mcp_dogfood.py) -> [`mcp/mcp_dogfood.py`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/mcp/mcp_dogfood.py) via `subprocess` (0 hops)
- [taint high] [`mcp/mcp_dogfood.py`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/mcp/mcp_dogfood.py) -> [`kernel/time.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/kernel/time.c) via `subprocess` (1 hops)
- [taint high] [`mcp/mcp_dogfood.py`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/mcp/mcp_dogfood.py) -> [`headers/ktime.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/headers/ktime.h) via `subprocess` (2 hops)
- [taint high] [`mcp/minios_addons.py`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/mcp/minios_addons.py) -> [`mcp/minios_addons.py`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/mcp/minios_addons.py) via `subprocess` (0 hops)
- [taint high] [`mcp/minios_addons.py`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/mcp/minios_addons.py) -> [`kernel/time.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/kernel/time.c) via `subprocess` (1 hops)
- [taint high] [`mcp/minios_addons.py`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/mcp/minios_addons.py) -> [`headers/ktime.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/headers/ktime.h) via `subprocess` (2 hops)
- [taint high] [`mcp/minios_mcp.py`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/mcp/minios_mcp.py) -> [`mcp/minios_mcp.py`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/mcp/minios_mcp.py) via `subprocess` (0 hops)
- [taint high] [`mcp/minios_mcp.py`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/mcp/minios_mcp.py) -> [`kernel/time.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/kernel/time.c) via `subprocess` (1 hops)
- [taint high] [`mcp/minios_mcp.py`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/mcp/minios_mcp.py) -> [`mcp/minios_addons.py`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/mcp/minios_addons.py) via `subprocess` (1 hops)
- [taint high] [`mcp/minios_mcp.py`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/mcp/minios_mcp.py) -> [`headers/ktime.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/headers/ktime.h) via `subprocess` (2 hops)
- [taint high] [`tools/boot_wl.py`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/tools/boot_wl.py) -> [`tools/boot_wl.py`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/tools/boot_wl.py) via `subprocess` (0 hops)
- [taint high] [`tools/boot_wl.py`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/tools/boot_wl.py) -> [`kernel/time.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/kernel/time.c) via `subprocess` (1 hops)

## Open Questions

- Why do 1 file(s) lack file-level docs (e.g. [`progs/doomgeneric/doomgeneric_xlib.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/doomgeneric_xlib.c))? What purpose do they serve?
- Is the dangerous import `subprocess` in [`mcp/mcp_dbg_driver.py`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/mcp/mcp_dbg_driver.py) still required, or can it be isolated?
- What would break if the most connected file in tools: lxabi changed?
- Should tools: lxabi be split, given cohesion 0.78?

## Sources

- [`headers/ktime.h`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/headers/ktime.h)
- [`kernel/time.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/kernel/time.c)
- [`mcp/mcp_dbg_driver.py`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/mcp/mcp_dbg_driver.py)
- [`mcp/mcp_dogfood.py`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/mcp/mcp_dogfood.py)
- [`mcp/minios_addons.py`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/mcp/minios_addons.py)
- [`mcp/minios_mcp.py`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/mcp/minios_mcp.py)
- [`progs/doomgeneric/doomgeneric_xlib.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/doomgeneric/doomgeneric_xlib.c)
- [`progs/src/lxabi.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/src/lxabi.c)
- [`progs/tls_u/tls_u_port.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/progs/tls_u/tls_u_port.c)
- [`tests/test_ktime.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/tests/test_ktime.c)
- [`tests/test_vma_bench.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/tests/test_vma_bench.c)
- [`tools/boot_wl.py`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/tools/boot_wl.py)
- [`tools/gdb_repro.py`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/tools/gdb_repro.py)
- [`tools/minios_cli.py`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/tools/minios_cli.py)
- [`tools/minios_gui.py`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/tools/minios_gui.py)
- [`tools/minios_hyper.py`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/tools/minios_hyper.py)
- [`tools/probe_compute_vga.py`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/tools/probe_compute_vga.py)
- [`tools/probe_minicraft.py`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/tools/probe_minicraft.py)
- [`tools/qga_client.py`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/tools/qga_client.py)
- [`tools/repro_gui.py`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/tools/repro_gui.py)
- *... and 9 more*
