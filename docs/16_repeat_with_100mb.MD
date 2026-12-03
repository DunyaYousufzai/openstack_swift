## Repeat the experiment with the 100 MB file

Goal: check that the result from the 1 GB file also holds for a second object, which lives on a different partition and probably on different drives. This time the surviving copy is chosen automatically, so no paths need to be filled in by hand.

Original checksum of `file100M.bin`: `48b80fa9c298659e80bf1fc9451b2031`

### Setup (Terminal 1)

Find the 3 copies of the 100 MB file. The size filter excludes the 1 GB file.

```bash
find /srv/*/node/*/objects -name "*.data" -size +90M -size -110M -ls
swift-get-nodes /etc/swift/object.ring.gz AUTH_test replitest file100M.bin | head -14
```

Pause the replicators and confirm they are stopped:

```bash
swift-init object-replicator stop
swift-init object-replicator status
```

Store the 3 object folders in a shell variable, then show which one is kept and which two are deleted:

```bash
mapfile -t COPIES < <(find /srv/*/node/*/objects -name "*.data" -size +90M -size -110M -printf '%h\n')
printf 'KEEP:   %s\n' "${COPIES[0]}"
printf 'DELETE: %s\n' "${COPIES[1]}" "${COPIES[2]}"
```

Delete 2 copies, including the `hashes.pkl` cache of their partitions, so the nodes recount what is really on disk:

```bash
rm -rf "${COPIES[1]}" "${COPIES[2]}"
rm -f "$(dirname "$(dirname "${COPIES[1]}")")/hashes.pkl" "$(dirname "$(dirname "${COPIES[2]}")")/hashes.pkl"
find /srv/*/node/*/objects -name "*.data" -size +90M -size -110M -ls
```

Only 1 line should remain. Both `find` commands list `.data` files of about 100 MB only.

### Terminal 2: reader

Open it with `multipass shell swift`. The reader downloads the 100 MB file every second and compares the checksum with the original. `OK` means the complete file arrived intact.

```bash
while true; do s=$(swift download replitest file100M.bin -o - 2>/dev/null | md5sum | cut -d' ' -f1); if [ "$s" = "48b80fa9c298659e80bf1fc9451b2031" ]; then echo "$(date +%T) OK"; else echo "$(date +%T) FAIL"; fi; sleep 1; done | tee ~/logs/23-readloop.log
```

Wait for about 5 `OK` lines. Each should take under a second.

### Terminal 1: repair

Start the replicators and wait until 3 copies exist again:

```bash
date
swift-init object-replicator start
until [ "$(find /srv/*/node/*/objects -name '*.data' -size +90M -size -110M | wc -l)" -eq 3 ]; do sleep 1; done; date
```

Wait about 15 more seconds, then press Ctrl+C in Terminal 2.

### Evidence (Terminal 1)

```bash
grep -c OK ~/logs/23-readloop.log
grep -c FAIL ~/logs/23-readloop.log
head -3 ~/logs/23-readloop.log
tail -3 ~/logs/23-readloop.log
find /srv/*/node/*/objects -name "*.data" -size +90M -size -110M -ls
sudo journalctl --since "10 min ago" | grep -i -E "object-replicator" | grep -i -E "success|failure|complete" | tail -10
tail -8 /var/log/rsyncd.log
cd ~/testdata/verify2 && swift download replitest file100M.bin && md5sum -c <(grep file100M ../checksums.txt); cd ~
```