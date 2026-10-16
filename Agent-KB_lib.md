# Subsystem: lib

## progs/micropython/variants/minios/lib/__init__.py
- Doc: MiniOS frozen library package.
- Layer: utility
- Language: py

## progs/micropython/variants/minios/lib/hello.py
- Doc: frozen demo: runs at import time as a smoke test.
- Layer: utility
- Language: py
- Depends on: [`progs/lua/minios.c`](https://github.com/grisuno/miniOS/blob/6329f2bdfc80b1d9af557cae37be4b720dd1c463/progs/lua/minios.c)
