# SUID PrivEsc: nmap

# 1. Discovery
**Command used to find the SUID bit:**
```bash
find / -perm -4000 2>/dev/null | grep nmap
```

Expected output:

```text
/usr/bin/nmap
```

2. Exploitation
the exploit command chain:

```bash
[FILL IN THE EXPLOIT COMMAND HERE]
```

command output:

NO OUTPUT! SHELL SHOULD TURN ROOT:

```bash
normalwww-datashell:/$ [EXPLOIT COMMAND]      <-- shell change

rootshell# whoami             <-- shell change

root

rootshell#
```

3. Why it works
Breaking down the command: [EXPLOIT COMMAND]

nmap -> [Explain what the SUID bit allows nmap to do]

[flag/argument] -> [Explain the specific feature being abused]

[flag/argument] -> [Explain how this results in code execution as root]

4. Mitigation (How to fix it)
Remove the SUID bit:

```bash
chmod u-s /usr/bin/nmap
```
