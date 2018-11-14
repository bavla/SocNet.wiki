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

PICTURES: PAIRS 
```
>>> BE = ACA._links[(ai['ROBINS_G'],ai['PATTISON_P'])][4]['tq']	    
>>> TQ.TqSummary(BE)    
(1999, 2018, 1, 61)
>>> TQmax = 65; Tmin = 1970; Tmax = 2019; w = 600; h = 180	    
>>> tit = 'Robins and Pattison'	    
>>> N.TQshow(BE,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')	    
>>> BE = ACA._links[(ai['PATTISON_P'],ai['ROBINS_G'])][4]['tq']	    
>>> N.TQshow(BE,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')	    
>>> tit = 'Pattison and Robins'	    
>>> N.TQshow(BE,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')	    
>>> BE = ACA._links[(ai['PATTISON_P'],ai['WASSERMA_S'])][4]['tq']	    
>>> TQ.TqSummary(BE)	    
(1995, 2017, 1, 13)
>>> tit = 'Pattison and Wasserman'	    
>>> N.TQshow(BE,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')	    
>>> BE = ACA._links[(ai['ROBINS_G'],ai['WASSERMA_S'])][4]['tq']	    
>>> tit = 'Robins and Wasserman'    
>>> N.TQshow(BE,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')	    
>>> BE = ACA._links[(ai['ROBINS_G'],ai['SNIJDERS_T'])][4]['tq']	    
>>> TQ.TqSummary(BE)	    
(2000, 2018, 1, 40)
>>> tit = 'Robins and Snijders'	    
>>> N.TQshow(BE,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')	    
>>> BE = ACA._links[(ai['STEGLICH_C'],ai['SNIJDERS_T'])][4]['tq']    
>>> tit = 'Steglich and Snijders'	    
>>> N.TQshow(BE,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')	    
>>> BE = ACA._links[(ai['NEWMAN_M'],ai['WATTS_D'])][4]['tq']    
>>> TQ.TqSummary(BE)    
(1999, 2009, 1, 25)
>>> BE = ACA._links[(ai['NEWMAN_M'],ai['BARABASI_A'])][4]['tq']    
>>> TQ.TqSummary(BE)	    
(2000, 2009, 2, 36)
>>> tit = 'Newman and Barabasi'	    
>>> N.TQshow(BE,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')	    
>>> BE = ACA._links[(ai['NEWMAN_M'],ai['WATTS_D'])][4]['tq']	    
>>> tit = 'Newman and Watts'	    
>>> N.TQshow(BE,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')	    
>>> BE = ACA._links[(ai['NEWMAN_M'],ai['ALBERT_R'])][4]['tq']	    
>>> tit = 'Newman and Albert'	    
>>> N.TQshow(BE,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')	    
>>> BE = ACA._links[(ai['BARABASI_A'],ai['ALBERT_R'])][4]['tq']	    
>>> tit = 'Barabasi and Albert'	    
>>> N.TQshow(BE,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')	    
>>> BE = ACA._links[(ai['FOWLER_J'],ai['CHRISTAK_N'])][4]['tq']	    
>>> TQ.TqSummary(BE)	    
(2007, 2019, 2, 41)
>>> tit = 'Fowler and Christakis'	    
>>> N.TQshow(BE,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')	    
>>> BE = ACA._links[(ai['CHRISTAK_N'],ai['FOWLER_J'])][4]['tq']	    
>>> tit = 'Christakis and Fowler'	    
>>> N.TQshow(BE,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')	    
>>> BE = ACA._links[(ai['DUNBAR_R'],ai['ROBERTS_S'])][4]['tq']	    
>>> TQ.TqSummary(BE)    
(2009, 2019, 1, 28)
>>> tit = 'Dunbar and Roberts'	    
>>> N.TQshow(BE,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')	    
>>> BE = ACA._links[(ai['ROBERTS_S'],ai['DUNBAR_R'])][4]['tq']	    
>>> tit = 'Roberts and Dunbar'	    
>>> N.TQshow(BE,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')
>>> BE = ACA._links[(ai['FARINE_D'],ai['SHELDON_B'])][4]['tq']	    
>>> TQ.TqSummary(BE)	    
(2013, 2019, 4, 52)
>>> tit = 'Farine and Sheldon'	    
>>> N.TQshow(BE,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')
>>> BE = ACA._links[(ai['SHELDON_B'],ai['FARINE_D'])][4]['tq']	    
>>> tit = 'Sheldon and Farine'	    
>>> N.TQshow(BE,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')	    
>>> BE = ACA._links[(ai['FARINE_D'],ai['JAMES_R'])][4]['tq']	    
>>> tit = 'Farine and James'	    
>>> N.TQshow(BE,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')	    
>>> BE = ACA._links[(ai['KRAUSE_J'],ai['CROFT_D'])][4]['tq']	    
>>> tit = 'Krause and Croft'	    
>>> N.TQshow(BE,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')
>>> BE = ACA._links[(ai['CROFT_D'],ai['KRAUSE_J'])][4]['tq']	    
>>> tit = 'Croft and Krause'	    
>>> N.TQshow(BE,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')	    
>>> BE = ACA._links[(ai['CROFT_D'],ai['JAMES_R'])][4]['tq']	    
>>> tit = 'Croft and James'	    
>>> N.TQshow(BE,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')	    
>>> BE = ACA._links[(ai['JAMES_R'],ai['CROFT_D'])][4]['tq']	    
>>> tit = 'James and Croft'	    
>>> N.TQshow(BE,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')
```
PICTURES _ LOOPS 
```	    
>>> BE = ACA._links[(ai['DUNBAR_R'],ai['DUNBAR_R'])][4]['tq']	    
>>> TQ.TqSummary(BE)	    
(1997, 2019, 1, 89)
>>> TQmax = 100; Tmin = 1970; Tmax = 2019; w = 600; h = 180	    
>>> tit = 'DUNBAR_R'	    
>>> N.TQshow(BE,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')	    
>>> BE = ACA._links[(ai['LATKIN_C'],ai['LATKIN_C'])][4]['tq']	    
>>> tit = 'LATKIN_C'	    
>>> N.TQshow(BE,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')	    
>>> BE = ACA._links[(ai['CHRISTAK_N'],ai['CHRISTAK_N'])][4]['tq']	    
>>> tit = 'CHRISTAK_N'	    
>>> N.TQshow(BE,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')	    
>>> BE = ACA._links[(ai['VALENTE_T'],ai['VALENTE_T'])][4]['tq']	    
>>> tit = 'VALENTE_T'	    
>>> N.TQshow(BE,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')	    
>>> BE = ACA._links[(ai['BURT_R'],ai['BURT_R'])][4]['tq']	    
>>> tit = 'BURT_R'	    
>>> N.TQshow(BE,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')	    
>>> BE = ACA._links[(ai['NEWMAN_M'],ai['NEWMAN_M'])][4]['tq']	    
>>> tit = 'NEWMAN_M'	    
>>> N.TQshow(BE,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')	    
>>> BE = ACA._links[(ai['ROBINS_G'],ai['ROBINS_G'])][4]['tq']	    
>>> tit = 'ROBINS_G'	    
>>> N.TQshow(BE,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')	    
>>> BE = ACA._links[(ai['PATTISON_P'],ai['PATTISON_P'])][4]['tq']	    
>>> tit = 'PATTISON_P'	    
>>> N.TQshow(BE,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')	    
>>> BE = ACA._links[(ai['FOWLER_J'],ai['FOWLER_J'])][4]['tq']	    
>>> tit = 'FOWLER_J'	    
>>> N.TQshow(BE,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')	    
>>> BE = ACA._links[(ai['CROFT_D'],ai['CROFT_D'])][4]['tq']	    
>>> tit = 'CROFT_D'	    
>>> N.TQshow(BE,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')	    
>>> BE = ACA._links[(ai['BARABASI_A'],ai['BARABASI_A'])][4]['tq']	    
>>> tit = 'BARABASI_A'	    
>>> N.TQshow(BE,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')	    
>>> BE = ACA._links[(ai['FARINE_D'],ai['FARINE_D'])][4]['tq']	    
>>> tit = 'FARINE_D'	    
>>> N.TQshow(BE,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')	    
>>> BE = ACA._links[(ai['SNIJDERS_T'],ai['SNIJDERS_T'])][4]['tq']	    
>>> tit = 'SNIJDERS_T'	    
>>> N.TQshow(BE,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')	    
>>> BE = ACA._links[(ai['WELLMAN_B'],ai['WELLMAN_B'])][4]['tq']	    
>>> tit = 'WELLMAN_B'	    
>>> N.TQshow(BE,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')	    
>>> BE = ACA._links[(ai['DOREIAN_P'],ai['DOREIAN_P'])][4]['tq']	    
>>> tit = 'DOREIAN_P'	    
>>> N.TQshow(BE,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')	    
>>> BE = ACA._links[(ai['BORGATTI_S'],ai['BORGATTI_S'])][4]['tq']	    
>>> tit = 'BORGATTI_S'	    
>>> N.TQshow(BE,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')
```
## ACnA
Cite normalized netw   
