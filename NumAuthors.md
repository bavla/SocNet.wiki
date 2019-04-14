# Number of authors

How is the number of authors changing through years? Are authors becoming more collaborative?

At `SocNet/2018/Time/WAt` we have the network file `WAsr.net` and the partition file `yearR.clu`. Using Pajek I created the partition to number of authors `numAuth.clu` (first mode class of the outdegree partition of `WAsr.net`)

## Python exercise - skip
First I tried to get data into Python
```
gdir = 'c:/users/batagelj/work/python/graph/Nets'
wdir = "C:/Users/batagelj/work/Python/WoS/SocNet/2018/Time/work"
ddir = 'C:/Users/batagelj/work/Python/WoS/SocNet/2018/Time/WAt'
import sys, os, re, datetime, json
sys.path = [gdir]+sys.path; os.chdir(wdir)
from TQ import *
from Nets import Network as N
# WAfile = ddir+'/WAr.net'
WAfile = ddir+'/WAsr.net'
WA = N.loadPajek(WAfile)
yearFile = ddir+'/yearR.clu'
G = N()
for i in range(70792): G.addNode(i+1)
G.loadPajekClu('year',yearFile)
numAFile = ddir+'/numAuth.clu'
G.loadPajekClu('numa',numAFile)
```
There were some problems:
  * current version of `loadPajek` does not allow `[`  and `]` in node names - `[ANON]`.
  * if an UTF-8 file starts with `*vertices` insert a comment as the first line - `% UTF-8 file`.

Essentially we only need both partitions.

## Solution with Pajek and R

In Pajek we look to the info on partition `numAuth.clu`
```
==============================================================================
2. C:\Users\batagelj\work\Python\WoS\SocNet\2018\Time\WAt\numAuth.clu (70792)
==============================================================================
Dimension: 70792
The lowest value:    0
The highest value: 126

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0        44    0.0622        44    0.0622     13847
         1     13155   18.5826     13199   18.6448         4
         2     18637   26.3264     31836   44.9712         1
         3     16661   23.5351     48497   68.5063         5
         4     10617   14.9975     59114   83.5038         9
         5      5759    8.1351     64873   91.6389         6
         6      2802    3.9581     67675   95.5970         8
         7      1322    1.8674     68997   97.4644        53
         8       686    0.9690     69683   98.4334         2
         9       384    0.5424     70067   98.9759       174
        10       247    0.3489     70314   99.3248       175
        11       155    0.2190     70469   99.5437       127
        12        90    0.1271     70559   99.6709      1249
        13        70    0.0989     70629   99.7697       315
        14        54    0.0763     70683   99.8460      2128
        15        32    0.0452     70715   99.8912      4563
        16        12    0.0170     70727   99.9082     19675
        17        14    0.0198     70741   99.9280     12623
        18         9    0.0127     70750   99.9407     17462
        19         6    0.0085     70756   99.9491     11599
        20         2    0.0028     70758   99.9520     26034
        21         4    0.0057     70762   99.9576      5418
        22         3    0.0042     70765   99.9619      4017
        23         4    0.0057     70769   99.9675      1590
        24         2    0.0028     70771   99.9703     44536
        25         1    0.0014     70772   99.9717     56911
        26         2    0.0028     70774   99.9746      6028
        27         5    0.0071     70779   99.9816      8443
        28         2    0.0028     70781   99.9845     12090
        29         1    0.0014     70782   99.9859     37370
        31         3    0.0042     70785   99.9901     11564
        36         1    0.0014     70786   99.9915     58533
        41         1    0.0014     70787   99.9929       328
        42         1    0.0014     70788   99.9943       590
        43         1    0.0014     70789   99.9958     36852
        48         1    0.0014     70790   99.9972      1734
        53         1    0.0014     70791   99.9986     65596
       126         1    0.0014     70792  100.0000     39713
 ----------------------------------------------------------------
       Sum     70792  100.0000
```
Using Tools in Pajek