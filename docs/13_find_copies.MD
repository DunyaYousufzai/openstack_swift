## Find the 3 copies of one file on disk

Swift calculates from the file's name which 3 drives hold it. We ask it directly with `swift-get-nodes` (it reads the ring), and then check the real files on disk with `find`. The two answers should agree. We use the **1 GB file**, because its size makes it easy to spot.


### Inside the VM

This only reads information; **nothing is changed**.

First, ask Swift's ring where the 3 copies should be:

```bash
swift-get-nodes /etc/swift/object.ring.gz AUTH_test replitest file1G.bin | head -20
```

Asks the ring for the 3 primary drives of `AUTH_test/replitest/file1G.bin`. It also shows the "partition" (slot number) and the hash that forms the folder names.

---

Then search the real storage drives for the files:

```bash
find /srv/*/node/*/objects -name "*.data" -size +900M -ls
```

Searches all 8 drives for `.data` files bigger than 900 MB. The `.data` file is the actual object content. `-ls` prints the file size and path.

---