# Python tools I already use

| Tool | What it does for me | How I proved it is Python |
|---|---|---|
| ansible | Configuration management: sets up many servers the same way from one place | `head -1 "$(which ansible)"` → `#!/usr/bin/python3` |
| ufw | Firewall (Uncomplicated FireWall): decides which network traffic is allowed in and out | `file "$(which ufw)"` → Python script |
| aws | Manages my AWS account (EC2, S3, IAM...) from the terminal | `file -L` → ELF binary (Python bundled inside); github.com/aws/aws-cli language bar = Python |
| add-apt-repository | Adds a new software source (repository) so `apt install` can get packages from it | `file "$(which add-apt-repository)"` → Python script |
| ubuntu-drivers | Detects my laptop's hardware and installs the right drivers (e.g. NVIDIA, Wi-Fi) | `file "$(which ubuntu-drivers)"` → Python script |

Not Python: `lsb_release` (POSIX shell script), `pip3` on this laptop (bash wrapper).
