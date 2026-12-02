##  Upload with ec42 and inspect the fragments

Goal: store `file100M.bin` with the erasure-coding policy `ec42`, find its 6 fragments on disk, and measure how much space they use compared with the 3 copies of the gold policy.

Original checksum of `file100M.bin`: `48b80fa9c298659e80bf1fc9451b2031`

### Start and check Swift

```bash
startmain && startrest
sleep 10
swift-init main status | head -3
```

### Create the container with the EC policy

```bash
swift post -H "X-Storage-Policy: ec42" ectest
swift stat ectest
```

`swift stat` must show `X-Storage-Policy: ec42`.

### Upload and verify the download

```bash
cd ~/testdata
swift upload ectest file100M.bin
mkdir -p ~/testdata/verify-ec && cd ~/testdata/verify-ec
swift download ectest file100M.bin
md5sum -c <(grep file100M ../checksums.txt)
cd ~
```

### Find the fragments

The EC policy stores its files in the folder `objects-2`, not in `objects`.

```bash
swift-get-nodes /etc/swift/object-2.ring.gz AUTH_test ectest file100M.bin | head -20
find /srv/*/node/*/objects-2 -name "*.data" -ls
```



### Measure the used space

```bash
find /srv/*/node/*/objects-2 -name "*.data" -printf '%s\n' | awk '{n++; s+=$1} END {print n " fragments, " s " bytes, " s/104857600 " x object size"}'
find /srv/*/node/*/objects -name "*.data" -size +90M -size -110M -printf '%s\n' | awk '{n++; s+=$1} END {print n " copies, " s " bytes, " s/104857600 " x object size"}'
```

The first line is the ec42 object, the second is the gold object.



### Notes

- Fragments are slightly larger than 25 MB because of per-segment headers.
- Both numbers refer to the same 100 MB file.