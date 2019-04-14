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
