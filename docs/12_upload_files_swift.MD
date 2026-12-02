
## Upload the files to Swift


### Inside the VM

Checks that the main Swift services are running.

```bash
cat ~/testdata/checksums.txt
```

Shows the two checksums (the fingerprints). We will Keep these values because we'll compare them with the downloaded files later.

```bash
date
```

### Upload the files

Go into the `testdata` folder first (containing the two test files), so the object names are just the file names:

```bash
cd ~/testdata
```


```bash
swift upload replitest file100M.bin
```
Uploads the 100 MB file into a container called `replitest`. Swift stores **3 copies** of the object across different nodes.

```bash
swift upload replitest file1G.bin
```

Uploads the 1 GB file.

```bash
swift list replitest
```

Lists the objects in `replitest`.


```bash
swift stat replitest
```

Shows information about the container, including the object count and total bytes. It should show **2 objects** and about **1.1 GB**.

```bash
cd ~
```
Returns to our home directory.

---

### Verify the uploaded data

Download the files into `~/testdata/verify`, **not** `/tmp`, because `/tmp` is only 1 GB:

```bash
mkdir -p ~/testdata/verify && cd ~/testdata/verify
```

Creates the verification folder and moves into it.

```bash
swift download replitest file100M.bin file1G.bin
```

Downloads both files from Swift.

```bash
md5sum file100M.bin file1G.bin
```

Calculates the checksums of the downloaded files.

```bash
cd ~
```


The checksums must match the values in `~/testdata/checksums.txt` **exactly**. If they match, Swift stored and returned our data without changing a single bit.


---

### To undo

```bash
swift delete replitest
```
Removes the `replitest` container and all of its objects.
