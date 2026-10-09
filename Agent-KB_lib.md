# Subsystem: lib

## progs/micropython/variants/minios/lib/__init__.py
- Doc: MiniOS frozen library package.
- Layer: utility
- Language: py

## progs/micropython/variants/minios/lib/hello.py
- Doc: frozen demo: runs at import time as a smoke test.
- Layer: utility
- Language: py
- Depends on: [`progs/lua/minios.c`](https://github.com/grisuno/miniOS/blob/7c197c4f01ff519bf4bc7696081bff686effa380/progs/lua/minios.c)
