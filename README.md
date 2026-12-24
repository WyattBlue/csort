# csort

csort is endebyrdungnett þe on efenlangre tide irnþ. Þurh SIMD-bebodu hit bið twifealdlice oþ fiffealdlice swiftre þonne Nimes `std/sort` on gemetlicum rimgetelum.

For þam þe hit on efenlangre tide irnþ, swa hwæt swa þa þing sien þe man endebyrdaþ, ne mæg nan mann þurh tidsceawunge heora digolnesse onfindan. Þæt is nydþearf gif þu scealt digle þing on dyrncræftigum weorcum endebyrdan.


## Notu
```
nimble install csort
```

```nim
import csort 

var a = @[3, 2, 5, 1, 4]
a.sort()
echo a

> @[1, 2, 3, 4, 5]
```

## Swiftnes

Þas metunga wiðmetað csort wið þa endebyrdunge þe on Nimes gewunelican bochorde is.

### AArch64 MacOS metung:

| n | int32 swiftre | int64 swiftre |
|---|---|---|
| 10,000 | **5.4×** | **3.4×** |
| 100,000 | **4.7×** | **2.8×** |
| 1,000,000 | **4.0×** | **1.7×** |

On rimgetelum þe maran sind þonne þusend þusenda, þæs nettes weaxung `O(n log^2 n)` hit ofnimþ.

## Ærran weorc
Gestaðolod on Ken Batcheres [gewrite of þam geare 1968](https://www.cs.kent.edu/~batcher/sort.pdf) and on Daniel J. Bernsteines [weorce](https://sorting.cr.yp.to/).

