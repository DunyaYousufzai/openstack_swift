## Read continuously while Swift repairs

Two terminals are needed. The second one is opened with `multipass shell swift`.

### Setup

Object: `AUTH_test/replitest/file1G.bin`, partition 978, hash `f48a039539dcf84fea0fb9b2e3ea285d`.
The three primary copies were on sdb1, sdb2 and sdb3 (sdb4 was a handoff).

Check the state and pause the replicators:

```bash
swift-init object-replicator stop
swift-init object-replicator status
find /srv/*/node/*/objects -name "*.data" -size +900M -ls
```

Delete the copies on sdb2 and sdb3, including their `hashes.pkl` cache files:

```bash
rm -rf /srv/2/node/sdb2/objects/978/85d/f48a039539dcf84fea0fb9b2e3ea285d
rm -rf /srv/3/node/sdb3/objects/978/85d/f48a039539dcf84fea0fb9b2e3ea285d
rm -f /srv/2/node/sdb2/objects/978/hashes.pkl /srv/3/node/sdb3/objects/978/hashes.pkl
find /srv/*/node/*/objects -name "*.data" -size +900M -ls
```

Only the copy on sdb1 should remain.

### Terminal 2: reader

The reader downloads the 1 GB file every second and compares the checksum with the original (`0bb1037ff545635af30daddcdd6d91fb`). `OK` means the complete file arrived intact.

```bash
while true; do s=$(swift download replitest file1G.bin -o - 2>/dev/null | md5sum | cut -d' ' -f1); if [ "$s" = "0bb1037ff545635af30daddcdd6d91fb" ]; then echo "$(date +%T) OK"; else echo "$(date +%T) FAIL"; fi; sleep 1; done | tee ~/logs/22d-readloop.log
```

### Terminal 1: repair

Once the reader prints a few `OK` lines, start the replicators and wait until 3 copies exist again:

```bash
date
swift-init object-replicator start
until [ "$(find /srv/*/node/*/objects -name '*.data' -size +900M | wc -l)" -eq 3 ]; do sleep 2; done; date
```

Wait about 15 more seconds, then press Ctrl+C in Terminal 2.

### Evidence

```bash
grep -c OK ~/logs/22d-readloop.log
grep -c FAIL ~/logs/22d-readloop.log
awk '$1>="23:09:30" && $1<="23:10:00"' ~/logs/22d-readloop.log
find /srv/*/node/*/objects -name "*.data" -size +900M -ls
sudo journalctl --since "10 min ago" | grep -i -E "object-replicator" | grep -i -E "success|failure|complete" | tail -10
tail -8 /var/log/rsyncd.log
cd ~/testdata/verify2 && swift download replitest file1G.bin && md5sum -c <(grep file1G ../checksums.txt); cd ~
```

### Results

- Reads during the experiment: 18 OK, 0 FAIL (23:09:26 to 23:10:27).
- With 1 of 3 copies left, the 1 GB file could still be downloaded, with a matching checksum.
- Repair: from the check at 23:09:44, all 3 copies were back at 23:09:52 (about 8 seconds).
- Replicator journal: `0 failures`. rsync log: transfers of 1,074,006,135 bytes into sdb2 and sdb3.
- Final download after the repair: `file1G.bin: OK`.
- Answer to the question: yes, the file stayed readable the whole time, with 2 of 3 copies missing and while Swift rebuilt them.

### Notes

- The replicators were already running when the last test started, so the 8 seconds is the time from my check to full repair, not from a fresh replicator start.
- Some `rsyncd.log` lines show UTC (one hour earlier) and others local time.
- An earlier reader that used `-o /dev/null` printed FAIL even with 3 copies present. It was a problem of the test command, not of Swift, and I replaced it.