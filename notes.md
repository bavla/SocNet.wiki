# Notes
  * check data
  * transform to Pajek files
  * basic info: numbers, maximal elements, distributions
  * main paths, islands in citation network

## September 13, 2018
We combined file Clean_jun12 with terminals from 2 files:
- CompleteWoSDataBase
- CompleteRISfinal(2)
Then we made new set of networks via WoS2Pajek - SN17_sep

## NB 
There are 2 Boyd`s work description - make a partition and shrink 2 nodes into 1
```
BOYD_D(2007)13:
BOYD_D(2008)13:210
```
The [work](https://onlinelibrary.wiley.com/doi/full/10.1111/j.1083-6101.2007.00393.x?scrollTo=references) is published in 2007, but there are a lot of cases in complete.WoS.file when it is written as published in 2008. 

### Сite.net 
Partition - Create Identity partition (each node is in separate class) 
Partition - Save (as boyd)
Open the file, and mark that the following nodes belong to the same cluster (replace 238102 by 237556). 
```
238102
237556
``` 
Boyd file: 
Operations - Network - Shrink network. 
However, 
```
237556                475.0000   BOYD_D(2007)13:
197230                1702.0000   BOYD_D(2007)13:210

36101                 344.0000   WASSERMA_S(1994)8:
228                   4903.0000   WASSERMA_S(1994):

120                   4239.0000   GRANOVET_M(1973)78:1360
1702                  122.0000   GRANOVET_M(1973)78:6

566                   753.0000   COLEMAN_J(1988)94:95
186381                987.0000   COLEMAN_J(1988)94:S95
```
Search for poddible matching:
Network - 

There are 2 works of Wasserman published in 1994. 
For the Wasserman we should add a volume 1 in the end (replacement in the WoS clean file), and regard all other nodes names as the same. 
```
WASSERMAN S, 1994, ADV SOCIAL NETWORK A
Wasserman S., 1994, ADV SOCIAL NETWORK A
Wasserman S., 1994, ADV SOCIAL NETWORK A, V171
```
Coleman - join all the nodes which has 94
### 2-mode networks
WA - info: number of rows and columns 
Partition - Create Identity partition [size of columns]
- boyd.clu
- identity.clu 
Partititons - Fuse partitions 
Fusion: Operations - Network + Partition - Shrink network 

### Partitions 
Delete one line in the file (238102) for 
- NP.vec
- DC.clu 
For Year.clu - Vlado has to include some additional rules to WoS2Pajek (checking whether the year is numerical). 

### To be done 
* clean the WoS file 
* generate files
* generate numbers (search) 
* to replace some numbers in R program 

## Analysis 
  * [[Citation network|Cite]]
