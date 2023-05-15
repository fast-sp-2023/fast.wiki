**Vulnerability types**

- `os_command`: OS command injection
- `code_exec`: Arbitrary code execution
- `path_traversal`: Path traversal
- `xss`: Cross site scripting (XSS)
- `pp`: Property pollution*
- `ipt`: Internal property tampering*

*: Control flow guide is not supported.

**Parameters**

- `-t` sets the vulnerability type. It defaults to `os_command`.
- `-C` turns on control flow guided mode.
- `-X` turns on auto exploitation.
- `-m` turns on module mode. It takes the input as a Node.js module and is recommended when analyzing Node.js packages.
- `-p` prints logs into the console.
- `-q` makes the analysis quit after any vulnerability is found.
- `-s` turns on single-branch mode.
- `-i` turns on interactive mode. The analysis pauses after control flow search, auto exploitation, etc.