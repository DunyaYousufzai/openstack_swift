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

We made one big file:

```text
/srv/swift-disk
```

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