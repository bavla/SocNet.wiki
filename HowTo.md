# How to

Open Python (3.6 or 3.7) - IDLE file.  
```
Python 3.7.0 (v3.7.0:1bf9cc5093, Jun 27 2018, 04:59:51) [MSC v.1914 64 bit (AMD64)] on win32
Type "copyright", "credits" or "license()" for more information.
>>> 
```
Then File -- Open -- choose `start.py`
```
==== RESTART: C:\Mail.Ru Cloud\ANR HSE\ANR Projects\Green IT\WK\start.py ====
>>> 
```
Then File -- Open -- choose `MakeTimeWK.py` (or other)
```
== RESTART: C:\Mail.Ru Cloud\ANR HSE\ANR Projects\Green IT\WK\MakeTimeWK.py ==
started:  Thu Jul 18 12:06:28 2019 
```
The codes are: 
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

## Temp

```
>>> net = ddir+"/WAins.json"
>>> net
'C:/Users/batagelj/work/Python/WoS/SocNet/2018/Time/WAt/WAins.json'
>>> WAi = N.loadNetJSON(net)
>>> A = list(WAi.nodesMode(2))
>>> len(A)
93011
>>> wIndeg = [ [WAi._nodes[a][3]['lab'],WAi.TQnetInSum(a)] for a in A ]
>>> wIndeg[2]
['BARTHOLO_L', [(1894, 2007, 0), (2007, 2008, 1), (2008, 2014, 0), (2014, 2015, 1), (2015, 2019, 0)]]
>>> wIndeg[2][-1][-1]
(2015, 2019, 0)
>>> Tot = [ TQ.total(e[1]) for e in wIndeg ]
>>> L = [ i for (i,t) in enumerate(Tot) if t > 80 ]
>>> WAi._info['dim']
[70792, 93011]
>>> for i in L: print(i,Tot[i],WAi._nodes[70793+i][3]['lab'])

86 167 CHEN_L
94 113 PARK_H
103 110 WANG_B
121 81 NEWMAN_M
214 304 LI_Y
433 149 KIM_S
514 130 LATKIN_C
528 97 VALENTE_T
....
14566 81 LIU_Q
23511 81 GUO_L
24610 125 MA_J
>>> wIndeg[121]
['NEWMAN_M', [(1894, 1999, 0), (1999, 2000, 2), (2000, 2001, 4), (2001, 2002, 9), (2002, 2003, 10), (2003, 2004, 9), (2004, 2005, 15), (2005, 2006, 7), (2006, 2007, 13), (2007, 2008, 4), (2008, 2009, 1), (2009, 2010, 2), (2010, 2011, 3), (2011, 2016, 0), (2016, 2017, 2), (2017, 2019, 0)]]
>>> wIndeg[528]
['VALENTE_T', [(1894, 1995, 0), (1995, 1998, 1), (1998, 1999, 2), (1999, 2000, 4), (2000, 2001, 1), (2001, 2002, 3), (2002, 2003, 0), (2003, 2004, 3), (2004, 2005, 4), (2005, 2006, 3), (2006, 2007, 5), (2007, 2008, 7), (2008, 2009, 1), (2009, 2010, 3), (2010, 2011, 5), (2011, 2014, 7), (2014, 2015, 6), (2015, 2016, 9), (2016, 2017, 4), (2017, 2018, 9), (2018, 2019, 4)]]
>>> tq = wIndeg[528][1]
>>> TQ.TqSummary(tq)
(1894, 2019, 0, 9)
>>> TQmax = 16; Tmin = 1990; Tmax = 2019; w = 800; h = 500
>>> tit = wIndeg[528][0]
>>> N.TQshow(tq,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')
>>> tq = wIndeg[121][1]; tit = wIndeg[121][0]
>>> N.TQshow(tq,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')
>>> i = 514; tq = wIndeg[i][1]; tit = wIndeg[i][0]
>>> N.TQshow(tq,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')
>>> i = 1591; tq = wIndeg[i][1]; tit = wIndeg[i][0]
>>> N.TQshow(tq,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')
>>> 
```

## Function to get info on certain nodes: 
```
>>> net = wdir+"/WAins.json"
>>> net
'C:/Mail.Ru Cloud/ANR HSE/ANR Projects/SNA Vlado Batagelj/Final/Temporal analysis/WA/WAins.json'
>>> WAi = N.loadNetJSON(net)
>>> I = WAi.Index()
>>> I["ERDOS_P(1959)6:290"]
776  #node number 
>>> I["ERDOS_P"]
71246
>>> WAi._nodes[776] #node number 
[{}, {}, {71246: [1091], 89670: [214562]}, {'mode': 1, 'lab': 'ERDOS_P(1959)6:290', 'act': [[1959, 2019, 1]]}]

>>> WAi._nodes[71246] #first author 
[{}, {776: [1091], 11539: [25213], 11540: [25214], 15565: [33820], 42898: [129167]}, {}, {'mode': 2, 'lab': 'ERDOS_P', 'act': [[1894, 2019, 1]]}]
>>> WAi._nodes[89670] #2nd author 
[{}, {776: [214562], 15565: [215596]}, {}, {'mode': 2, 'lab': 'RENYI_A', 'act': [[1894, 2019, 1]]}]

>>> WAi._links[1091] #links 1st author 
[776, 71246, True, None, {'tq': [[1959, 1960, 1]]}]
>>> WAi._links[214562] #links 2nd author 
[776, 89670, True, None, {'tq': [[1959, 1960, 1]]}]
```
## Publications for certain authors in certain years or range of years 

```
>>> I["BARABASI_A"]
70999
>>> WAi._nodes[70999]
>>> b = I["BARABASI_A"]
>>> for a in WAi.inStar(b): print (WAi._links[a])
...
[52, 70999, True, None, {'tq': [[1999, 2000, 1]]}]
[111, 70999, True, None, {'tq': [[2002, 2003, 1]]}]
[212, 70999, True, None, {'tq': [[2002, 2003, 1]]}]
...
>>> for a in WAi.inStar(b): #print links for the years that we`ve chosen 
    t = WAi._links[a][4]['tq'][0][0]
    if t == 2016 :
        i = WAi._links[a][0] ; print(i)
...
8469
19214
70742
70743
70744
70745
...
>>> for a in WAi.inStar(b):
    t = WAi._links[a][4]['tq'][0][0]
    if t == 2016 :
        i = WAi._links[a][0] ; print(i)
        print (WAi._nodes[i][3]['lab'])
...
8469
BARABASI_A(2016):1
19214
DEVILLE_P(2016)113:7047
70742
BARABASI_A(2016):VII
70743
BARABASI_A(2016):21
...

>>> def works (a,time) :
   return [ WAi._nodes[WAi._links[p][0]][3]['lab'] for p in WAi.inStar(a)
           if WAi._links[p][4]['tq'][0][0] in time ]

>>> works(I["BARABASI_A"],[2016])	  
['BARABASI_A(2016):1', 'DEVILLE_P(2016)113:7047', 'BARABASI_A(2016):VII', 'BARABASI_A(2016):21', 'BARABASI_A(2016):43', 'BARABASI_A(2016):73', 'BARABASI_A(2016):113', 'BARABASI_A(2016):165', 'BARABASI_A(2016):203', 'BARABASI_A(2016):233', 'BARABASI_A(2016):271', 'BARABASI_A(2016):321', 'BARABASI_A(2016):379']

>>> works(I["BARABASI_A"],range(2010,2019))	  
['BARABASI_A(2016):1', 'ONNELA_J(2011)6:0016939', 'BAGROW_J(2011)6:0017680', 'DEVILLE_P(2016)113:7047', 'WANG_P(2013)12:383', 'GAO_L(2014)4:srep03997', 'PALCHYKO_V(2012)2:srep00370', 'BARABASI_A(2016):VII', 'BARABASI_A(2016):21', 'BARABASI_A(2016):43', 'BARABASI_A(2016):73', 'BARABASI_A(2016):113', 'BARABASI_A(2016):165', 'BARABASI_A(2016):203', 'BARABASI_A(2016):233', 'BARABASI_A(2016):271', 'BARABASI_A(2016):321', 'BARABASI_A(2016):379']
>>> 
```