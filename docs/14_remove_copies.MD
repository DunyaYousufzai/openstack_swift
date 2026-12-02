## Remove 2 of the 3 copies

**Two things first, so the experiment gives a clear answer:**

1. **The replicator would repair the file within about a minute**, before we could test reading with missing copies. So we **pause the object replicator**, delete the copies, test reading, and only then switch it back on.
2. **Deleting files by hand leaves a stale cache.** Each partition keeps a cache of its folder fingerprints (`hashes.pkl`). If we delete a file without touching it, the node still "remembers" the old fingerprint and tells the other nodes "I'm fine", so the repair might never start. We delete the cache file too, which forces the node to recount what's really on disk. This is what happens to a node after a real disk loss.

We keep the copy on **sdb3** and delete the ones on **sdb1** and **sdb2**.

### Inside the VM

First, note the start time and stop the object replicators:
This notes the start time (write it down for the log filter) and stops the 4 replicators. The status should say none are running.
```bash
date
swift-init object-replicator stop
swift-init object-replicator status
```

---

Next, delete the object folders on **sdb1** and **sdb2**, remove their stale cache files, and check what remains:

```bash
rm -rf /srv/1/node/sdb1/objects/978/85d/f48a039539dcf84fea0fb9b2e3ea285d
rm -rf /srv/2/node/sdb2/objects/978/85d/f48a039539dcf84fea0fb9b2e3ea285d
rm -f /srv/1/node/sdb1/objects/978/hashes.pkl /srv/2/node/sdb2/objects/978/hashes.pkl
find /srv/*/node/*/objects -name "*.data" -size +900M -ls
```

This deletes the object folders on sdb1 and sdb2, deletes their caches (`-f` means no error if a file doesn't exist), and lists what's left.

We should see **only 1 line**, on `/srv/3/node/sdb3/`.

---

### To undo

You can't restore the deleted copies by hand, but starting the replicator again will do it. That's the point of our experiment.

### Check that reading still works

Now test whether Swift can still download the file with only one copy remaining:

```bash
mkdir -p ~/testdata/verify2 && cd ~/testdata/verify2
```

Creates a separate verification folder and moves into it so the downloaded 1 GB file does not overwrite the original test file.

---

```bash
time swift download replitest file1G.bin
```

Downloads the 1 GB file. The proxy has to fetch it from the one node that still has a copy. `time` shows how long the download takes.

---

Compares the downloaded file's checksum with the original checksum from Step 18. You want to see `file1G.bin: OK`.

```bash
md5sum -c <(grep file1G ../checksums.txt)
```

```bash
cd ~
```
