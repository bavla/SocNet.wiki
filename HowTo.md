# How to

`start.py`
```
gdir = 'c:/users/batagelj/work/python/graph/Nets'
wdir = "C:/Users/batagelj/work/Python/WoS/SocNet/2018/Time/work"
ddir = 'C:/Users/batagelj/work/Python/WoS/SocNet/2018/Time/WAt'
cdir = "C:/Users/batagelj/work/Python/WoS/SocNet/2018/Time/work/chart"
import sys, os, re, datetime, json
sys.path = [gdir]+sys.path; os.chdir(wdir)
from TQ import *
from Nets import Network as N
```

```
net = ddir+"/WAcum.json"
net
WAc = N.loadNetJSON(net)
A = list(WAc.nodesMode(2))
wIndeg = [ [WAc._nodes[a][3]['lab'],WAc.TQnetInSum(a)] for a in A ]
mDeg = [ d[100][-1][-1][2] for d in wIndeg ]
max(mDeg)
> 410
L = [ i for (i,m) in enumerate(mDeg) if m > 80 ]
for i in L: print(i,mDeg[i],WAc._nodes[i+70793][3]['lab'])
>
86 167 CHEN_L
94 113 PARK_H
103 110 WANG_B
121 81 NEWMAN_M
214 304 LI_Y
433 149 KIM_S
514 130 LATKIN_C
528 97 VALENTE_T
609 81 WU_Z
770 252 WANG_J
...
1579 90 WANG_F
1591 91 DUNBAR_R
1671 124 LI_L
...
2038 410 WANG_Y
...
...
23512 81 GUO_L
24611 125 MA_J
>>> wIndeg[528]
['VALENTE_T', [(1894, 1995, 0), (1995, 1996, 1), (1996, 1997, 2), (1997, 1998, 3),
 (1998, 1999, 5), (1999, 2000, 9), (2000, 2001, 10), (2001, 2003, 13), (2003, 2004, 16),
 (2004, 2005, 20), (2005, 2006, 23), (2006, 2007, 28), (2007, 2008, 35), (2008, 2009, 36),
 (2009, 2010, 39), (2010, 2011, 44), (2011, 2012, 51), (2012, 2013, 58), (2013, 2014, 65),
 (2014, 2015, 71), (2015, 2016, 80), (2016, 2017, 84), (2017, 2018, 93),
 (2018, 2019, 97)]]
>>> 
```
```
>>> net = ddir+"/WAins.json"
>>> WAi = N.loadNetJSON(net)
>>> A = list(WAi.nodesMode(2))
>>> wInDeg = [ [WAi._nodes[a][3]['lab'],WAi.TQnetInSum(a)] for a in A ]
>>> wInDeg[528]
['VALENTE_T', [(1894, 1995, 0), (1995, 1998, 1), (1998, 1999, 2), (1999, 2000, 4),
 (2000, 2001, 1), (2001, 2002, 3), (2002, 2003, 0), (2003, 2004, 3), (2004, 2005, 4),
 (2005, 2006, 3), (2006, 2007, 5), (2007, 2008, 7), (2008, 2009, 1), (2009, 2010, 3),
 (2010, 2011, 5), (2011, 2014, 7), (2014, 2015, 6), (2015, 2016, 9), (2016, 2017, 4),
 (2017, 2018, 9), (2018, 2019, 4)]]
>>> Tot = [ TQ.total(e[1]) for e in wInDeg ]
>>> Tot[528]
97
>>> tq = wInDeg[528][1]
>>> TQ.TqSummary(tq)
(1894, 2019, 0, 9)
>>> TQmax = 12; Tmin = 1994; Tmax = 2019; w = 800; h = 500
>>> tit = wInDeg[528][0]
>>> N.TQshow(tq,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')
```
