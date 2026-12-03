### Build the rings

The **ring** is Swift's "map". 
When we upload a file, Swift doesn't ask a central database where to put it. It calculates the answer from the file's name, using the ring. The ring says, "This file belongs on drives X, Y, and Z." Every Swift program reads the same ring files, so they all agree on where each copy lives. Our 3 copies are found through this map.


The script builds 5 rings:

- **object** (policy "gold"): 3 copies across 4 drives.
- **object-1** ("silver"): 2 copies
- **object-2** ("ec42"): erasure coding on all 8 drives
- **container** and **account**: 3 copies each, for the listings

### Inside the VM

```bash
remakerings
```

Runs the script. It deletes old rings (none exist yet), then creates each ring with `create 10 3 1` (2^10 = 1024 "slots", 3 copies, 1 hour minimum between moves). It adds the drives, then runs `rebalance` to assign slots to drives.

```bash
ls -l /etc/swift/*.ring.gz
```

Lists the finished ring files. There should be **5** `.ring.gz` files.


### To undo
Just run `remakerings` again. It starts fresh each time.

