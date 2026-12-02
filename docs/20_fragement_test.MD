##  Delete 3 fragments (below the minimum of 4)

Goal: show that ec42 cannot rebuild an object when fewer than 4 of its 6 fragments remain.

Object: `AUTH_test/ectest/lost.bin`, a copy of `file100M.bin` (checksum `48b80fa9c298659e80bf1fc9451b2031`).
The object from earier Step (`file100M.bin`) is not touched.

### Create the second object

```bash
cp ~/testdata/file100M.bin ~/testdata/lost.bin
cd ~/testdata && swift upload ectest lost.bin && cd ~
cd ~/testdata/verify-ec && swift download ectest lost.bin && md5sum lost.bin; cd ~
```

The checksum must be `48b80fa9c298659e80bf1fc9451b2031`.

### Pause the reconstructors

```bash
swift-init object-reconstructor stop
swift-init object-reconstructor status
```

The status must say `No object-reconstructor running`.

### Find the 6 fragments

```bash
HASH=$(swift-get-nodes /etc/swift/object-2.ring.gz AUTH_test ectest lost.bin | awk '/^Hash/{print $2}')
echo $HASH
mapfile -t FRAGS < <(find /srv/*/node/*/objects-2 -path "*/$HASH/*" -name "*.data" | sort)
printf '%s\n' "${FRAGS[@]}"
```

There must be 6 lines, one per fragment.

### Delete 3 fragments

The first 3 files in the sorted list are deleted, together with the `hashes.pkl` cache of their partition.

```bash
for f in "${FRAGS[@]:0:3}"; do echo "DELETE $f"; rm -f "$f"; rm -f "$(dirname "$(dirname "$(dirname "$f")")")/hashes.pkl"; done
find /srv/*/node/*/objects-2 -path "*/$HASH/*" -name "*.data" -ls
```

Only 3 lines must remain.

### Try to read the object

```bash
swift download ectest lost.bin -o - 2>~/logs/27-error.txt | md5sum; echo "swift exit code: ${PIPESTATUS[0]}"
cat ~/logs/27-error.txt
```

The checksum `d41d8cd98f00b204e9800998ecf8427e` is the checksum of an empty output, so it means that nothing was returned.

### Start the reconstructors and wait

```bash
date
swift-init object-reconstructor start
sleep 90
date
find /srv/*/node/*/objects-2 -path "*/$HASH/*" -name "*.data" -ls | wc -l
```

The last line must still print `3`.

### Evidence

```bash
sudo journalctl --since "5 min ago" | grep -i "object-reconstructor" | grep -i -E "error|fail|unable|insufficient|warn" | tail -10
swift download ectest lost.bin -o - 2>/dev/null | md5sum
cd ~/testdata/verify-ec && swift download ectest file100M.bin && md5sum -c <(grep file100M ../checksums.txt); cd ~
```


### Notes

- Reed-Solomon needs 4 fragments to calculate the missing ones. With only 3 left there is not enough information, so no repair is possible.
- This is a permanent loss, unlike in earlier implemenation, where one surviving copy was enough to rebuild everything.
- The tolerance is the same as with 3 replicas (2 losses), but ec42 needs half the disk space.
