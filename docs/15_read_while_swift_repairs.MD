## Read continuously while Swift repairs

We need **two terminals**. Open a second Mac Terminal window or tab and enter the VM there with:

```bash
multipass shell swift
```

---

### Terminal 2 — Reader

This terminal continuously downloads the 1 GB file, throws the downloaded data away, and logs `OK` or `FAIL` with a timestamp. **Start this first:**

```bash
while true; do if swift download replitest file1G.bin -o /dev/null >/dev/null 2>&1; then echo "$(date +%T) OK"; else echo "$(date +%T) FAIL"; fi; sleep 1; done | tee ~/logs/22-readloop.log
```

The loop tries to download the file once every second. A successful download prints `OK`; a failed download prints `FAIL`. The results are also saved to `~/logs/22-readloop.log`.

---

### Terminal 1 — Repair

Once the reader prints a few `OK` lines, first check that the replicators are still stopped:

```bash
swift-init object-replicator status
```

The status should show that the object replicators are not running.


```bash
date
```

Now start the object replicators:

```bash
swift-init object-replicator start
```

This starts the 4 object replicators so they can detect the missing copies and repair them.

---

### Watch the copies come back

In **Terminal 1**, watch the storage directories for the missing `.data` files:

```bash
watch -n 5 'find /srv/*/node/*/objects -name "*.data" -size +900M -ls'
```

The screen refreshes every 5 seconds. Press **Ctrl+C** to stop watching once we see **3 lines** again.


---

### When 3 copies are back

Press **Ctrl+C** in both terminals to stop the reader loop and the `watch` command.


First, we count how many successful downloads were recorded:

```bash
grep -c OK ~/logs/22-readloop.log
```

Counts the `OK` results from the continuous read loop.

Then count the failed downloads:

```bash
grep -c FAIL ~/logs/22-readloop.log
```


--- 

Next, check the Swift journal for replicator activity:

```bash
sudo journalctl --since "10 min ago" | grep -i -E "object-replicator" | grep -i -E "success|failure|complete" | tail -10
```

Shows recent object-replicator messages that mention success, failure, or completion.

---

Then check the rsync log:

```bash
tail -8 /var/log/rsyncd.log
```

Shows the most recent rsync activity. This provides additional evidence that files were copied between the Swift nodes.

---

Finally, we download the file again and verify its checksum:

```bash
cd ~/testdata/verify2 && swift download replitest file1G.bin && md5sum -c <(grep file1G ../checksums.txt); cd ~
```
