# Recipe: Reduce File Complexity

Target hotspot: [`kernel/syscalls.c`](https://github.com/grisuno/miniOS/blob/7c197c4f01ff519bf4bc7696081bff686effa380/kernel/syscalls.c)
(complexity 0.5, centrality 0.7)

1. Read dependents: `grep -n 'kernel/syscalls.c' readmenator-agent/ARCHITECTURE*.md`
2. Extract functions/classes into new files in the same subsystem
3. Update imports
4. Regenerate: `readmenator .`
