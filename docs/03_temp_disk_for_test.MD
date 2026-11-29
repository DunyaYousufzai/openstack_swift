## Small XFS Disk for `/tmp`

A small XFS disk for `/tmp` (needed for the tests).

### The idea

Swift's tests write temporary files to `/tmp` and expect it to be XFS, but my VM's main disk uses a different format (ext4).

So, just like step 1, we create a small fake disk (1 GB) and put it on top of `/tmp`.


### Inside the VM

#### 1. Create the fake disk

```bash
sudo truncate -s 1GB /srv/swift-tmp
```

Creates a 1 GB empty file.

#### 2. Format it as XFS

```bash
sudo mkfs.xfs /srv/swift-tmp
```

Formats it as XFS.

#### 3. Mount it on `/tmp`

```bash
sudo mount -o loop,noatime /srv/swift-tmp /tmp
```

Mounts it on `/tmp`.

#### 4. Set the permissions for `/tmp`

```bash
sudo chmod -R 1777 /tmp
```

Lets every user write there (normal for `/tmp`).

#### 5. Add it to the startup disk list

```bash
echo "/srv/swift-tmp /tmp xfs loop,rw,noatime,attr2,inode64,noquota 0 0" | sudo tee -a /etc/fstab
```

Adds it to the startup disk list, so it survives a reboot.

#### 6. Tell the system the list changed

```bash
sudo systemctl daemon-reload
```

Tells the system that the `/etc/fstab` list changed.

#### 7. Check `/tmp`

```bash
df -hT /tmp
```

Shows `/tmp`.

The `-T` adds the disk type, which should say `xfs`.