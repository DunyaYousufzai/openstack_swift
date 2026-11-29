# What is Multipass?

It's a small program that creates and runs Ubuntu Linux virtual machines on our Mac.

```bash
brew install --cask multipass
```

**To undo:**

```bash
brew uninstall --cask multipass
```

**What it does:** Downloads and installs the Multipass app.  
**What it does NOT do:** Create a VM or touch our files.

---

# Download Ubuntu

```bash
multipass launch 24.04 --name swift --cpus 4 --memory 8G --disk 60G
```

**To undo:**

```bash
multipass delete swift && multipass purge
```

### What each part means

- `24.04`: Ubuntu 24.04 LTS, a stable Linux version that Swift supports.
- `--name swift`: What we call the VM.
- `--cpus 4`: Uses 4 of my Mac's processor cores.
- `--memory 8G`: 8 GB RAM.
- `--disk 60G`: The VM's maximum disk size. It only uses space on my Mac as it fills up.

**To check:**

```bash
multipass list
```

---

# Enter the Ubuntu VM

```bash
multipass shell swift
```

**What it does:** Opens a terminal inside the Ubuntu VM.

Our prompt will change to something like:

```text
ubuntu@swift:~$
```

To leave, type:

```bash
exit
```

---

# Update Ubuntu

```bash
sudo apt update && sudo apt upgrade -y
```

**What it does:** Refreshes Ubuntu's list of software (`update`) and installs the latest fixes (`upgrade`).

It's like running **"Software Update"** on a Mac, and it only affects the VM.

---

# Installing the Tools Swift Needs

```bash
sudo apt-get install -y curl gcc memcached rsync sqlite3 xfsprogs \
                     git-core libffi-dev python3-setuptools \
                     liberasurecode-dev libssl-dev

sudo apt-get install -y python3-coverage python3-dev python3-pytest \
                     python3-xattr python3-eventlet \
                     python3-greenlet python3-pastedeploy \
                     python3-pip python3-dnspython
```

### What the tools are for

- `memcached`: A fast memory store that Swift uses to remember login tokens.
- `rsync`: Copies files between the fake "servers". This is how replication happens in Task B.
- `xfsprogs`: Tools for the XFS disk format that Swift stores data on.
- `sqlite3`: A tiny database where Swift keeps its lists of containers and objects.
- `liberasurecode`: Math library for erasure coding, a possible feature for Task C.
- `gcc`, `libffi-dev`, `libssl-dev`, `python3-dev`: Build tools needed to compile parts of Swift.
- `python3-…`: Libraries Swift is built on (Swift is written in Python), plus test tools.

**Source:**  
https://docs.openstack.org/swift/latest/development_saio.html

---

# Restarting the VM

### 1. Leave the VM

```bash
exit
```

### 2. Restart the VM

```bash
multipass restart swift
```

### 3. Go back in

```bash
multipass shell swift
```

### 4. Quick check that the tools are installed

```bash
memcached --version && rsync --version | head -1 && mkfs.xfs -V
```