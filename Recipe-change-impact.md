# Recipe: Change a File Safely

Riskiest file: [`kernel/string.c`](https://github.com/grisuno/miniOS/blob/620275dbc842192181f70fd5c43eabd8a04e7191/kernel/string.c) (85 dependents)

1. Who depends on it: `grep -n -- '-> `<file>`' readmenator-agent/ARCHITECTURE*.md`
2. Its public surface: `grep -n '`<file>:' readmenator-agent/API*.md`
3. Known risks: `grep -n '<file>' readmenator-agent/GOTCHAS.md readmenator-agent/SECURITY.md`
4. Keep signatures stable or update every importer found in step 1
5. Regenerate: `readmenator .`
