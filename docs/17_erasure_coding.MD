## Erasure coding (storage policy ec42)

### Feature

Erasure coding stores an object as fragments instead of full copies. Policy `ec42` uses `liberasurecode_rs_vand` with 4 data fragments and 2 parity fragments. The 6 fragments are spread over 6 of the 8 drives of the object-2 ring. Any 4 fragments are enough to rebuild the object, so up to 2 fragments can be lost.

### Questions

1. Where do the 6 fragments of an object live, and how large are they?
2. How much disk space does a 100 MB object use with ec42 compared to the 3 copies of the gold policy?
3. Can the object still be read while 2 fragments are missing (exactly 4 left)?
4. Does the reconstructor rebuild the 2 missing fragments, and is the data identical afterwards?
5. What happens with 3 missing fragments (3 left, fewer than 4)? Can it still be read, and can the reconstructor repair it?

### Expected outcomes

1. 6 fragment files on 6 different drives, each about 25 MB (slightly more because of per-segment headers).
2. About 150 MB in total (1.5 times the object size) versus 300 MB (3 times) for gold.
3. Yes. The download works and the checksum matches.
4. Yes. The reconstructor restores 6 fragments, and the checksum still matches.
5. No. The read fails, and the reconstructor cannot repair it because 4 fragments are needed to rebuild. The object is lost for good, which is why this is tested with a separate copy.


### Safety

The reconstructor is stopped before every deletion, like the replicator in our task b. The 3-fragment test uses its own object, so the object from test 3 stays intact.

---

### Extra
What "4 data + 2 parity" means

Swift cuts our file into 4 equal data pieces, then calculates 2 extra parity pieces with math (Reed-Solomon). 
The result is 6 pieces, which Swift calls fragments. 
The key rule is that any 4 of the 6 pieces are enough to rebuild the whole file. It doesn't matter which 4.

For our 100 MB file:
| | Replication ("gold") | Erasure coding ("ec42") |
|---|---|---|
| **What is stored** | 3 full copies | 6 pieces of about 25 MB each |
| **Disk space used** | About 300 MB (200% extra) | About 150 MB (50% extra) |
| **Pieces needed to read** | 1 of 3 | 4 of 6 |
| **Losses survived** | 2 | 2 |

So EC survives the same number of losses with half the disk space. The price is more CPU work, and a read or repair has to fetch several pieces. Both numbers are the expected values.


Replication is done by the replicator. Erasure coding is repaired by a different program.