# Recipe: Reduce File Complexity

Target hotspot: [`kernel/syscalls.c`](https://github.com/grisuno/miniOS/blob/abb0d975dd5891645e8254c2b0162e3cbcc3231a/kernel/syscalls.c)
(complexity 0.6, centrality 0.7)

1. Read dependents: `grep -n 'kernel/syscalls.c' readmenator-agent/ARCHITECTURE*.md`
2. Extract functions/classes into new files in the same subsystem
3. Update imports
4. Regenerate: `readmenator .`
