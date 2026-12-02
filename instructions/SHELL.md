# Shell

Windows, PowerShell 7. Each rule was reproduced on this machine.

- `$env:X = ""` deletes the variable, so a dotenv loader refills it from `.env`. To unset: `Remove-Item Env:X`. To pass "none": the program's own flag for it, never an empty string.
- Python reads and writes pipes in the ANSI code page (cp1251 here). Set `PYTHONUTF8=1` for any piped Python.
- Text for another program goes through a file: `git commit -F`, `gh --body-file`, `gh api -F body=@file`. Inside double quotes, a backtick is an escape character and `$` expands.
- After a native program in a script, check `$LASTEXITCODE` or chain with `&&`. A failure does not stop the script, and its stderr can be JSON that looks like output.
- Call `pwsh`, never `powershell`. That is Windows PowerShell 5.1: it reads BOM-less UTF-8 files as the ANSI code page, writes a BOM with `-Encoding UTF8`, and writes UTF-16 by default.
- A tool named `bash` can still run PowerShell on Windows. To run bash, call Git Bash explicitly with `--noprofile --norc`, and pass the script as a single-quoted `-c` argument or a file. Never put a multi-line bash script, heredoc or `$var` inside a PowerShell double-quoted string. PowerShell parses it first: `\"` ends the string and leaves a bare `\`, and `\$T` expands `$T` before bash sees it. When a script needs both shells, write it to a file and run the file.
- Recursive delete has no undo, no confirmation and no Recycle Bin: `rm -rf`, `Remove-Item -Recurse`, `del /s`, `rd /s`, `find -delete`, `git clean -xdf`, `rsync --delete`, `robocopy /MIR`. Never run one on a computed path unless it is non-empty and resolves under a directory you created for it. Refuse `/`, `\`, `C:`, `C:\`, the home directory, the cwd and any parent of the cwd. Print the resolved path, preview with `-WhatIf` or a dry run, then delete only that literal path. Prefer no cleanup: a `mktemp -d` or `TemporaryDirectory()` left to the OS.
- In PowerShell, `rm`, `rmdir`, `del`, `rd` and `ri` mean `Remove-Item`: wildcards expand by default (`-LiteralPath` stops that), the bash flags `-rf` and `-r -f` do not work, and `Remove-Item *` empties the current directory; write `-Recurse -Force` in full. In Git Bash, `\` is the root of the current drive and `/` is the MSYS root, not `C:\`; `C:` is drive-relative, not `C:\`.
- A task described as read-only is read-only: no `rm`, `mv`, `find -delete`, `git clean`, `git reset --hard`, `chmod -R`, package installs, or writes outside a private temp directory. If a temp directory is needed, create it and leave it; do not delete it.
- Never `eval` output that contains PR, thread, config or model text; parse a file or structured output instead.
