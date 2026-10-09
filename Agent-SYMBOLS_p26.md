# Symbols (page 26 of 26)
Previous: [SYMBOLS_p25.md](Agent-SYMBOLS_p25)

| Symbol | Kind | File:Line | Signature |
|--------|------|-----------|-----------|
| `vma_delete_fixup` | function | [`vma.c:239`](https://github.com/grisuno/miniOS/blob/7c197c4f01ff519bf4bc7696081bff686effa380/vma.c#L239) | `static void vma_delete_fixup(vma_node_t **root, vma_node_t *x)` |
| `vma_insert_fixup` | function | [`vma.c:132`](https://github.com/grisuno/miniOS/blob/7c197c4f01ff519bf4bc7696081bff686effa380/vma.c#L132) | `static void vma_insert_fixup(vma_node_t **root, vma_node_t *z)` |
| `vma_rotate_left` | function | [`vma.c:108`](https://github.com/grisuno/miniOS/blob/7c197c4f01ff519bf4bc7696081bff686effa380/vma.c#L108) | `static void vma_rotate_left(vma_node_t **root, vma_node_t *x)` |
| `vma_rotate_right` | function | [`vma.c:120`](https://github.com/grisuno/miniOS/blob/7c197c4f01ff519bf4bc7696081bff686effa380/vma.c#L120) | `static void vma_rotate_right(vma_node_t **root, vma_node_t *x)` |
| `vma_transplant` | function | [`vma.c:227`](https://github.com/grisuno/miniOS/blob/7c197c4f01ff519bf4bc7696081bff686effa380/vma.c#L227) | `static void vma_transplant(vma_node_t **root, vma_node_t *u, vma_node_t *v)` |
| `vma_tree_delete` | function | [`vma.c:294`](https://github.com/grisuno/miniOS/blob/7c197c4f01ff519bf4bc7696081bff686effa380/vma.c#L294) | `int vma_tree_delete(vma_node_t **root, unsigned long base)` |
| `vma_tree_find` | function | [`vma.c:197`](https://github.com/grisuno/miniOS/blob/7c197c4f01ff519bf4bc7696081bff686effa380/vma.c#L197) | `vma_node_t *vma_tree_find(vma_node_t *root, unsigned long base)` |
| `vma_tree_find_containing` | function | [`vma.c:213`](https://github.com/grisuno/miniOS/blob/7c197c4f01ff519bf4bc7696081bff686effa380/vma.c#L213) | `vma_node_t *vma_tree_find_containing(vma_node_t *root, unsigned long va)` |
| `vma_tree_init` | function | [`vma.c:88`](https://github.com/grisuno/miniOS/blob/7c197c4f01ff519bf4bc7696081bff686effa380/vma.c#L88) | `void vma_tree_init(void)` |
| `vma_tree_insert` | function | [`vma.c:171`](https://github.com/grisuno/miniOS/blob/7c197c4f01ff519bf4bc7696081bff686effa380/vma.c#L171) | `vma_node_t *vma_tree_insert(vma_node_t **root, unsigned long base, unsigned long len)` |
| `vma_tree_minimum` | function | [`vma.c:234`](https://github.com/grisuno/miniOS/blob/7c197c4f01ff519bf4bc7696081bff686effa380/vma.c#L234) | `static vma_node_t *vma_tree_minimum(vma_node_t *x)` |
| `vma_view_load` | function | [`vma.c:77`](https://github.com/grisuno/miniOS/blob/7c197c4f01ff519bf4bc7696081bff686effa380/vma.c#L77) | `void vma_view_load(const vma_view_t *v)` |
| `vma_view_save` | function | [`vma.c:66`](https://github.com/grisuno/miniOS/blob/7c197c4f01ff519bf4bc7696081bff686effa380/vma.c#L66) | `void vma_view_save(vma_view_t *v)` |

