## Create the big random files

For the replication experiment, we need files large enough that they are easy to find on disk and take a moment to copy. We create random data because it can't be compressed or confused with other files. Each file also gets a **checksum** (a fingerprint). Later, we use it to prove the repaired copy is identical to the original.


Make sure Swift is running:
Checks that the main Swift services are running.
```bash
swift-init main status | head -3
```



```bash
df -h /mnt/sdb1
```
Checks how much free space is available on the fake Swift disk. Each upload stores 3 copies, so a 1 GB file takes about 3 GB of storage.

---
### Create the files

Creates the `~/testdata` folder and moves into it.

```bash
mkdir -p ~/testdata && cd ~/testdata
```


```bash
head -c 100M /dev/urandom > file100M.bin
```

Creates a **100 MB** file containing random data.

```bash
head -c 1G /dev/urandom > file1G.bin
```

Creates a **1 GB** file containing random data.

```bash
md5sum file100M.bin file1G.bin | tee checksums.txt
```

Calculates an MD5 checksum for each file and saves the results to `checksums.txt`. These checksums are the fingerprints we'll use later to verify that a repaired copy is identical to the original.

```bash
ls -lh
```

Lists the files and shows their sizes in a readable format.

```bash
cd ~
```
Returns to our home directory.


---

### To undo

```bash
rm -rf ~/testdata
```

Deletes the test files and their checksums.