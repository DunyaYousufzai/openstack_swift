## Fake Disk

Swift wants a real hard disk formatted as XFS (a disk format, like APFS on Mac).

**XFS:** Just as APFS organizes data on a Mac, XFS manages how files are stored, retrieved, and tracked on Linux systems.

We don't have a spare disk, so we create a big empty file and use it as a disk. This is called a **loopback device**.

**Example:** It's like a disk image (`.dmg`) on a Mac. It's just a file, but when you open it, it behaves like a drive.

**Size:** The official guide uses 1 GB, which is too small for us. In Task B, we upload 1 GB files, and Swift stores 3 copies of each.

---

### 1. Create the `/srv` folder

```bash
sudo mkdir -p /srv
```

Creates the folder `/srv`.

---

### 2. Create the fake disk

```bash
sudo truncate -s 20GB /srv/swift-disk
```

Creates a 20 GB empty file called `swift-disk`.

We made one big file: /srv/swift-disk


Swift will store its data inside that file.

---

### 3. Format it as XFS

```bash
sudo mkfs.xfs /srv/swift-disk
```

Formats the file as XFS ("formats the disk").

---

### 4. Add the disk to `/etc/fstab`

```bash
echo "/srv/swift-disk /mnt/sdb1 xfs loop,noatime 0 0" | sudo tee -a /etc/fstab
```

Adds a line to `/etc/fstab`, the list of disks to mount automatically at startup.

We made one big file (`/srv/swift-disk`). Swift will store its data inside that file.

To use it, Linux must connect the file to a folder (`/mnt/sdb1`). After that, whatever goes into the folder lands inside the file.

When the VM restarts, this connection is lost.

`/etc/fstab` is just a text file with a list:

> "Connect these at every start."

We added one line to that list, so the connection comes back automatically.

---

### 5. Create the mount point

```bash
sudo mkdir /mnt/sdb1
```

Creates `/mnt/sdb1`, the place where the disk will appear.

---

### 6. Tell Ubuntu that the disk list changed

```bash
sudo systemctl daemon-reload
```

Tells the system that the disk list changed.

Ubuntu doesn't read the file `/etc/fstab` every time. It reads it once, at startup, and keeps its own copy in memory to work from.

When we added a new line to the file, Ubuntu's copy was still the old one. It didn't know about our new disk yet.

`sudo systemctl daemon-reload` simply means:

> "Ubuntu, read the file again."

---

### 7. Mount the disk

```bash
sudo mount -a
```

Mounts the disk ("plugs it in").

**Mount = plug in.**

On Linux, a disk is invisible until we attach it to a folder. Once mounted, anything we put in `/mnt/sdb1` is actually stored inside the disk file `/srv/swift-disk`.

---

### 8. Check the disk

```bash
df -h /mnt/sdb1
```

Shows the disk with its size, to confirm it worked.

---

## To undo

Unmount the disk:

```bash
sudo umount /mnt/sdb1
```

Remove the last line from `/etc/fstab`:

```text
/srv/swift-disk /mnt/sdb1 xfs loop,noatime 0 0
```

Then remove the fake disk:

```bash
sudo rm /srv/swift-disk
```

---

## Check `/etc/fstab`

This only reads the file and changes nothing:

```bash
cat /etc/fstab
```

---

## Create folders for the 4 fake nodes

```bash
sudo mkdir /mnt/sdb1/1 /mnt/sdb1/2 /mnt/sdb1/3 /mnt/sdb1/4
```

## Make me :blush (ubuntu) their owner
```bash
sudo chown ${USER}:${USER} /mnt/sdb1/*
```

## Create shortcuts /srv/1 … /srv/4 pointing to them
```bash
for x in {1..4}; do sudo ln -s /mnt/sdb1/$x /srv/$x; done
```

## Create 2 "drives" per node (sdb1, sdb5 …). The extra ones are used by erasure coding later.
```bash
sudo mkdir -p /srv/1/node/sdb1 /srv/1/node/sdb5 \
              /srv/2/node/sdb2 /srv/2/node/sdb6 \
              /srv/3/node/sdb3 /srv/3/node/sdb7 \
              /srv/4/node/sdb4 /srv/4/node/sdb8
```

## Create folders where Swift keeps its running info and status
```bash
sudo mkdir -p /var/run/swift
sudo mkdir -p /var/cache/swift /var/cache/swift2 /var/cache/swift3 /var/cache/swift4
sudo chown -R ${USER}:${USER} /var/run/swift
sudo chown -R ${USER}:${USER} /var/cache/swift*
for x in {1..4}; do sudo chown -R ${USER}:${USER} /srv/$x/; done
```

## List
```bash
ls -l /srv/
```

## Make the folders come back after a reboot
We give Ubuntu a small rule file that says "at every startup, create these folders and give them to ubuntu". 
Ubuntu has a built-in feature for this called tmpfiles.
For Example: it works like a "Login Item". Something runs automatically every time the computer starts.
It creates one small text file
d = "make sure this directory exists", 
0755 = normal permissions, then the owner and group (ubuntu). 
The command prints the file back, with ${USER} already replaced by ubuntu.
```bash
cat << EOF | sudo tee /etc/tmpfiles.d/swift.conf
d /var/cache/swift 0755 ${USER} ${USER} - -
d /var/cache/swift2 0755 ${USER} ${USER} - -
d /var/cache/swift3 0755 ${USER} ${USER} - -
d /var/cache/swift4 0755 ${USER} ${USER} - -
d /var/run/swift 0755 ${USER} ${USER} - -
EOF
```

To undo: 
```bash
sudo rm /etc/tmpfiles.d/swift.conf
```
