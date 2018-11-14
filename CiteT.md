# Adding time to Citation network 
We used Pajek to create networks:    
CiteR.net    
yearR.clu   
Constant partition - 70792 of 2019 (2019.clu)      

Choose 
Cite R    
yearR.clu - as 1st partition   
yearR.clu - as 2nd partition  
Operations - Network + Partition - Transform - Add Time intervals determined by partitions 
= CiteRi network 

Choose 
Cite R    
yearR.clu - as 1st partition   
2019.clu - as 2nd partition  
Operations - Network + Partition - Transform - Add Time intervals determined by partitions 
= CiteRc network   

Obtained networks: save without UNICODE BOM, and replace [] (as we had years in [], we used Configure - Block select mode). 

## ACA 

```
>>> ddir = "C:/Mail.Ru Cloud/ANR HSE/ANR Projects/SNA Vlado Batagelj/Final/Temporal analysis/Cite"
>>> net = ddir+"/CiteIns.json"
>>> Ci = N.loadNetJSON(net)
>>> ddir = "C:/Mail.Ru Cloud/ANR HSE/ANR Projects/SNA Vlado Batagelj/Final/Temporal analysis/WA"
>>> net = ddir+"/WAins.json"
>>> WAi = N.loadNetJSON(net)
>>> net = ddir+"/WAcum.json"
>>> WAc = N.loadNetJSON(net)
>>> AWi = WAi.transpose()
>>> Cii = Ci.one2twoMode()
>>> ACA = N.TQmultiply(N.TQmultiply(AWi,Cii),WAc,True)
>>> A = ACA.nodes()
>>> list (A)[:10]
>>> ai = { ACA._nodes[j][3]['lab']:i for i,j in enumerate (A)}

>>> ACA._nodes[1]
[{}, {}, {}, {'mode': 1, 'lab': '#GRANOVET_M', 'act': [[1894, 2019, 1]]}]

>>> ai['#GRANOVET_M']

>>> ai = { ACA._nodes[j][3]['lab']:i for i,j in enumerate (list(A))}
>>> 
```

```
gdir = 'c:/users/batagelj/work/python/graph/Nets'
wdir = "C:/Users/batagelj/work/Python/WoS/SocNet/2018/Time/cite"
ddir = 'C:/Users/batagelj/work/Python/WoS/SocNet/2018/Time/WAt'
cdir = "C:/Users/batagelj/work/Python/WoS/SocNet/2018/Time/work/chart"
import sys, os, re, datetime, json
sys.path = [gdir]+sys.path; os.chdir(wdir)
from TQ import *
from Nets import Network as N

net = wdir+"/CiteIns.json"
Ci = N.loadNetJSON(net)
net = wdir+"/WAIns.json"
WAi = N.loadNetJSON(net)
net = wdir+"/WAcum.json"
WAc = N.loadNetJSON(net)

ACA = N.TQmultiply(N.TQmultiply(WAi.transpose(),Ci.one2twoMode()),WAc,True)

>>> ai = { v[3]['lab']: k for k,v in ACA._nodes.items() }
>>> ai['BATAGELJ_V']
1516
>>> ai['DOREIAN_P']
1911
>>> ACA._links[(ai['BORGATTI_S'],ai['EVERETT_M'])][4]['tq']
[(1988, 1989, 2), (1989, 1990, 4), (1990, 1991, 5), (1992, 1993, 8), (1993, 1994, 5), (1994, 1995, 14), (1996, 1997, 7), (1997, 1998, 2), (2003, 2004, 6), (2005, 2006, 1), (2006, 2007, 4), (2007, 2008, 1), (2009, 2010, 4), (2010, 2011, 6), (2011, 2012, 2), (2012, 2014, 4), (2014, 2015, 5), (2016, 2017, 2), (2017, 2018, 5), (2018, 2019, 1)]
>>> ACA._links[(ai['DOREIAN_P'],ai['BATAGELJ_V'])][4]['tq']
[(1992, 1993, 2), (1994, 1995, 2), (1996, 1997, 4), (2000, 2001, 5), (2004, 2005, 5), (2006, 2008, 1), (2008, 2009, 4), (2009, 2010, 1), (2011, 2012, 1), (2012, 2013, 5), (2013, 2014, 9), (2014, 2015, 10), (2015, 2016, 2), (2016, 2017, 3), (2017, 2018, 1)]
>>> 
```
