## Delete 2 fragments and read while Swift rebuilds

Goal: show that an ec42 object stays readable with 2 of its 6 fragments missing (exactly 4 left, the minimum), and that the reconstructor rebuilds the missing fragments.

Object: `AUTH_test/ectest/file100M.bin`, partition 661, hash `a571ccc208dd6240ec051adf3dda8d0e`.
Original checksum: `48b80fa9c298659e80bf1fc9451b2031`

Fragments before the test:

| Fragment | Drive | Role |
|---|---|---|
| #0 | sdb6 | data |
| #1 | sdb1 | data |
| #2 | sdb3 | data |
| #3 | sdb4 | data |
| #4 | sdb2 | parity |
| #5 | sdb5 | parity |

Deleted: #4 (sdb2) and #5 (sdb5). Remaining: #0 to #3, which is exactly 4 fragments.

### Terminal 1: pause the reconstructors

The reconstructor is the erasure-coding counterpart of the replicator. It is stopped first, so it cannot repair anything before the read test.

```bash
swift-init object-reconstructor stop
swift-init object-reconstructor status
```

The status must say `No object-reconstructor running`.

### Terminal 1: delete 2 fragments

The `hashes.pkl` cache files of the two partitions are deleted too, so the nodes recount what is really on disk.

```bash
rm -f /srv/2/node/sdb2/objects-2/661/d0e/a571ccc208dd6240ec051adf3dda8d0e/*#4#d.data
rm -f /srv/1/node/sdb5/objects-2/661/d0e/a571ccc208dd6240ec051adf3dda8d0e/*#5#d.data
rm -f /srv/2/node/sdb2/objects-2/661/hashes.pkl /srv/1/node/sdb5/objects-2/661/hashes.pkl
find /srv/*/node/*/objects-2 -name "*.data" -ls | wc -l
```

The last command must print `4`.

### Terminal 2: reader

Open it with `multipass shell swift`. The reader downloads the file every second and compares the checksum with the original. `OK` means the complete file arrived intact.

```bash
while true; do s=$(swift download ectest file100M.bin -o - 2>/dev/null | md5sum | cut -d' ' -f1); if [ "$s" = "48b80fa9c298659e80bf1fc9451b2031" ]; then echo "$(date +%T) OK"; else echo "$(date +%T) FAIL"; fi; sleep 1; done | tee ~/logs/26-readloop.log
```

Wait for about 5 `OK` lines. They show that reading works with only 4 of 6 fragments.

### Terminal 1: start the repair

```bash
date
swift-init object-reconstructor start
until [ "$(find /srv/*/node/*/objects-2 -name '*.data' | wc -l)" -eq 6 ]; do sleep 1; done; date
```


Wait about 15 more seconds, then press Ctrl+C in Terminal 2.

### Evidence (Terminal 1)

```bash
grep -c OK ~/logs/26-readloop.log
grep -c FAIL ~/logs/26-readloop.log
head -3 ~/logs/26-readloop.log
tail -3 ~/logs/26-readloop.log
find /srv/*/node/*/objects-2 -name "*.data" -ls
sudo journalctl --since "10 min ago" | grep -i "object-reconstructor" | tail -12
cd ~/testdata/verify-ec && swift download ectest file100M.bin && md5sum -c <(grep file100M ../checksums.txt); cd ~
```

---
### Results

- Fragments after the deletion: 4 (#0 sdb6, #1 sdb1, #2 sdb3, #3 sdb4)
- Reads during the experiment: 41 OK, 0 FAIL (23:43:01 to 23:43:57)
- Repair: from 23:43:13 to 23:43:14 (about 1 second)
- Fragments after the repair: 6 again, #4 on sdb2 and #5 on sdb5 rebuilt at 23:43, the other four unchanged (23:37)
- Reconstructor journal: reconstruction passes complete, no errors
- Final download after the repair: `file100M.bin: OK`
- Answer: with 2 of 6 fragments missing (exactly 4 left) the object stayed readable and was rebuilt automatically.

--

### Notes

- Reading works with 4 fragments because any 4 of the 6 are enough to rebuild the object.
- The reader returns correct data even though 2 fragments are missing. The proxy recalculates the object from the 4 remaining fragments.
- The repair time is measured from the start command, because the reconstructors were stopped beforehand.
- rsync-style log lines can show UTC (one hour earlier) instead of local time.