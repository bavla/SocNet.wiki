# Adding time to WA network 

These commands are stored in the file MakeTimeWA.py.    
Be sure that file is saved without BOM, and does not have [] (replace them). 
(!) Simplify the network: line values = 1.    
```
cdir = 'C:/Mail.Ru Cloud/ANR HSE/ANR Projects/SNA Vlado Batagelj/Final/Temporal analysis/Charts'
ddir = "C:/Mail.Ru Cloud/ANR HSE/ANR Projects/SNA Vlado Batagelj/Final/Obtained networks/Reduced nets"
wdir = "C:/Mail.Ru Cloud/ANR HSE/ANR Projects/SNA Vlado Batagelj/Final/Temporal analysis/WA"
gdir = 'C:/Nets'
import sys, os, datetime
sys.path = [gdir]+sys.path; os.chdir(wdir)
from TQ import *
from Nets import Network as N
net = ddir+"/WAwr.net"
clu = ddir+"/YearR.clu"
t1 = datetime.datetime.now(); print("started: ",t1.ctime(),"\n")
WAc = N.twoMode2netJSON(clu,net,'WAcum.json',instant=False)
t2 = datetime.datetime.now(); print("\nconverted to cumulative TN: ",t2.ctime(),"\ntime used: ", t2-t1)
WAi = N.twoMode2netJSON(clu,net,'WAins.json',instant=True)
t3 = datetime.datetime.now(); print("\nconverted to instantaneous TN: ",t3.ctime(),"\ntime used: ", t3-t2)
```
Report 
```
RESTART: C:/Mail.Ru Cloud/ANR HSE/ANR Projects/SNA Vlado Batagelj/Final/Temporal analysis/WA/MakeTimeWA.py 
started:  Mon Nov  5 17:36:47 2018 

converted to cumulative TN:  Mon Nov  5 17:38:52 2018 
time used:  0:02:05.261659

converted to instantaneous TN:  Mon Nov  5 17:40:11 2018 
time used:  0:01:18.446390
>>> 
```

**To do:** 
Problem - character [  in
```
3653 "[ANON]_(2005)22:25"
```
in "c:/users/batagelj/work/python/graph/graph\GraphNew.py", line 551, in loadPajek

Implement reading BOM Unicode files. Currently, the files should be saved without BOM.

# Analysis
Read JSON 
```
ddir = "C:/Mail.Ru Cloud/ANR HSE/ANR Projects/SNA Vlado Batagelj/Final/Temporal analysis/WA"
net = ddir+"/WAcum.json"
WAc = N.loadNetJSON(net)
```
```
>>> ddir = "C:/Mail.Ru Cloud/ANR HSE/ANR Projects/SNA Vlado Batagelj/Final/Temporal analysis/WA"
>>> net = ddir+"/WAcum.json"
>>> WAc = N.loadNetJSON(net)
>>> WAc._info
{'simple': False, 'mode': 2, 'multirel': False, 'temporal': True, 'Network': 'test', 'title': 'cumulative', 'meta': [{'date': 'Mon Nov  5 17:37:49 2018', 'title': 'TwoMode2netJSON'}, {'date': 'Mon Nov  5 17:37:50 2018', 'title': 'saved from Graph to netJSON'}], 'legends': {'Tlabs': {'1894': '1894', '1895': '1895', '1896': '1896', '1897': '1897', '1898': '1898', '1899': '1899', '1900': '1900', '1901': '1901', '1902': '1902', '1903': '1903', '1904': '1904', '1905': '1905', ...
'2003', '2004': '2004', '2005': '2005', '2006': '2006', '2007': '2007', '2008': '2008', '2009': '2009', '2010': '2010', '2011': '2011', '2012': '2012', '2013': '2013', '2014': '2014', '2015': '2015', '2016': '2016', '2017': '2017', '2018': '2018'}}, 'required': {'nodes': ['id', 'mode', 'lab', 'act'], 'links': ['n1', 'n2', 'type', 'tq']}, 'dim': [70792, 93012], 'directed': True, 'trace': ['Mon Nov  5 17:37:49 2018', ['N408819', 'C:\\Mail.Ru Cloud\\ANR HSE\\ANR Projects\\SNA Vlado Batagelj\\Final\\Temporal analysis\\WA'], 'Graph', 'twoMode2netJSON', ['C:/Mail.Ru Cloud/ANR HSE/ANR Projects/SNA Vlado Batagelj/Final/Obtained networks/Reduced nets/YearR.clu', 'C:/Mail.Ru Cloud/ANR HSE/ANR Projects/SNA Vlado Batagelj/Final/Obtained networks/Reduced nets/WAwr.net'], ['input', 'input']], 'time': (1894, 2018)}
>>> WAc._info['dim']
[70792, 93012]
>>> WAcN = WAc.TQnormal()
>>> for (k,e) in enumerate (WAcN._links):
   if k > 3: break
   print (k,e,WAcN._links[e])   
0 1 [1, 70797, True, None, {'tq': [(1995, 2019, 1.0)]}]
1 2 [2, 70798, True, None, {'tq': [(2001, 2019, 0.25)]}]
2 3 [3, 70801, True, None, {'tq': [(1985, 2019, 1.0)]}]
3 4 [4, 70801, True, None, {'tq': [(2004, 2019, 2.0)]}]
>>> WAcN._links[7]
[7, 70816, True, None, {'tq': [(1998, 2019, 1.0)]}]
>>> WAcN._links[1000]
[707, 73337, True, None, {'tq': [(2007, 2019, 0.25)]}]
>>> 
```
```
>>> Ct = WAcN.TQtwo2oneCols()
>>> ia = { v[3]['lab']: k for k,v in Ct._nodes.items() }
>>> Ct._links[(ia['BORGATTI_S'],ia['EVERETT_M'])][4]['tq']
[(1988, 1989, 0.25), (1989, 1990, 0.6111111111111112), (1990, 1991, 1.3333333333333333), (1991, 1992, 1.5833333333333335), (1992, 1993, 2.3333333333333335), (1993, 1994, 2.8333333333333335), (1994, 1996, 3.3333333333333335), (1996, 1997, 3.5833333333333335), (1997, 1999, 3.8333333333333335), (1999, 2002, 4.583333333333333), (2002, 2003, 4.694444444444445), (2003, 2005, 4.756944444444445), (2005, 2006, 5.006944444444445), (2006, 2010, 5.256944444444445), (2010, 2012, 5.506944444444445), (2012, 2013, 5.756944444444445), (2013, 2014, 6.006944444444445), (2014, 2017, 6.256944444444445), (2017, 2019, 6.368055555555555)]
>>> BE = Ct._links[(ia['BORGATTI_S'],ia['EVERETT_M'])][4]['tq']
>>> TQ.TqSummary(BE)
(1988, 2019, 0.25, 6.368055555555555)
>>> TQmax = 8; Tmin = 1988; Tmax = 2019; w = 600; h = 180
>>> tit = 'Borgatti and Everett'
>>> N.TQshow(BE,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')
>>> 
```
## WAint analysis 

start.py [link](https://github.com/bavla/SocNet/wiki/HowTo)        
MakeTimeWA - changed names of files (WAsrw, without [])       
```
started:  Fri Nov  9 16:36:40 2018 
converted to cumulative TN:  Fri Nov  9 16:38:42 2018 
time used:  0:02:02.206767
converted to instantaneous TN:  Fri Nov  9 16:40:42 2018 
time used:  0:01:59.906014
>>> 
```
```
>>> net = wdir+"/WAins.json"
>>> net
'C:/Mail.Ru Cloud/ANR HSE/ANR Projects/SNA Vlado Batagelj/Final/Temporal analysis/WA/WAins.json'
>>> WAi = N.loadNetJSON(net)
>>> A = list(WAi.nodesMode(2))
>>> len(A)
93011
>>> wInDeg = [ [WAi._nodes[a][3]['lab'],WAi.TQnetInSum(a)] for a in A ]
>>> Tot = [ TQ.total(e[1]) for e in wInDeg ]
>>> L = [ i for (i,t) in enumerate(Tot) if t > 80 ]
>>> WAi._info['dim']
[70792, 93011]
>>> for i in L: print(i,Tot[i],WAi._nodes[70793+i][3]['lab'])
...
86 167 CHEN_L
94 113 PARK_H
103 110 WANG_B
121 81 NEWMAN_M
214 304 LI_Y
433 149 KIM_S
514 130 LATKIN_C
528 97 VALENTE_T
...
>>> wInDeg[121]
['NEWMAN_M', [(1894, 1999, 0), (1999, 2000, 2), (2000, 2001, 4), (2001, 2002, 9), (2002, 2003, 10), (2003, 2004, 9), (2004, 2005, 15), (2005, 2006, 7), (2006, 2007, 13), (2007, 2008, 4), (2008, 2009, 1), (2009, 2010, 2), (2010, 2011, 3), (2011, 2016, 0), (2016, 2017, 2), (2017, 2019, 0)]]
>>> tq = wInDeg[121][1]
>>> TQ.TqSummary(tq)
(1894, 2019, 0, 15)
>>> TQmax = 16; Tmin = 1990; Tmax = 2019; w = 800; h = 500
>>> i = 121; tq = wIndeg[i][1]; tit = wIndeg[i][0]
>>> N.TQshow(tq,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')
>>> 
```
PICTURES (!) 
```
>>> def picture(i,c="red"):
    tq = wInDeg[i][1]; tit = wInDeg[i][0]
    N.TQshow(tq,cdir,TQmax,Tmin,Tmax,w,h,tit,fill=c)
>>> picture(1521,c="green")
>>> ai = { WAi._nodes[a][3]['lab']:i for i,a in enumerate (A)}
>>> ai['VALENTE_T']
>>> picture(ai['EVERETT_M'],c="blue")
```
Some names
```
>>> picture(1591)
>>> picture(1521,c="green")
>>> picture(30,c="blue")
>>> picture(53,c="blue")
>>> picture(85,c="blue")
>>> picture(24610,c="blue")
>>> TQmax = 30; Tmin = 1970; Tmax = 2019; w = 800; h = 500
>>> picture(24610,c="blue")
>>> TQmax = 50; Tmin = 1970; Tmax = 2019; w = 800; h = 500
>>> picture(24610,c="blue")
>>> picture(2038,c="blue")
>>> TQmax = 80; Tmin = 1970; Tmax = 2019; w = 800; h = 500
>>> picture(2038,c="blue")
>>> TQmax = 16; Tmin = 1970; Tmax = 2019; w = 800; h = 500
>>> picture(ai['EVERETT_M'],c="blue")
>>> picture(ai['BATAGELJ_V'],c="blue")
>>> picture(ai['FERLIGOJ_A'],c="blue")
>>> picture(ai['#GRANOVET_M'],c="blue")
>>> picture(ai['BARABASI_A'],c="blue")
>>> picture(ai['WASSERMA_S'],c="blue")
>>> picture(ai['SNIJDERS_T'],c="red")
>>> picture(ai['PATTISON_P'],c="red")
```

## Collaboration in time: WAint network 
```
RESTART: C:\Mail.Ru Cloud\ANR HSE\ANR Projects\SNA Vlado Batagelj\Final\Temporal analysis\start.py 
>>> net = wdir+"/WAins.json"
>>> net
'C:/Mail.Ru Cloud/ANR HSE/ANR Projects/SNA Vlado Batagelj/Final/Temporal analysis/WA/WAins.json'
>>> WAti = N.loadNetJSON(net)
```

### 4th collaboration net (Newman) 
```
>>> CCtt = WAti.TQtwo2oneNorm(nType="Newman")
>>> A = list(CCtt.nodes())
>>> L = [ [a,CCtt._nodes[a][3]['lab'],CCtt.TQnetInSum(a)] for a in A ]
>>> def takeSecond(elem): return elem[1]
>>> Tot = [(e[0], TQ.total(e[2])) for e in L ]
>>> Tot.sort(key=takeSecond, reverse=True)
>>> for i in range(20): print (i, Tot[i][1],CCtt._nodes[Tot[i][0]][3]['lab'])
>>> ai = { CCtt._nodes[a][3]['lab']:i for i,a in enumerate (A)}
>>> def picture(i,c="red"):
    tq = L[i][2]; tit = L[i][1]
    N.TQshow(tq,cdir,TQmax,Tmin,Tmax,w,h,tit,fill=c)

>>> tq = L[121][2]
>>> tq
>>> TQ.TqSummary(tq)    

>>> TQmax = 10; Tmin = 1970; Tmax = 2019; w = 800; h = 500

>>> picture(121,c="red")
>>> picture(ai['NEWMAN_M'],c="red")
>>> picture(ai['DOREIAN_P'],c="red")
>>> picture(ai['#GRANOVET_M'],c="red")
>>> picture(ai['WELLMAN_B'],c="red")
>>> picture(ai['VALENTE_T'],c="red")
>>> picture(ai['PATTISON_P'],c="red")
>>> picture(ai['BORGATTI_S'],c="red")
>>> picture(ai['EVERETT_M'],c="red")
```

### 3rd collaboration net 
```
>>> CCt = WAti.TQtwo2oneNorm()
>>> Dt = [ CCt.getLink((v,v),'tq') for v in A ]
>>> for v in range(20): print (v,L[v][1],Dt[v])

0 #GRANOVET_M [(1973, 1974, 1.0), (1974, 1975, 2.0), (1978, 1979, 1.0), (1983, 1984, 2.0), (1985, 1986, 1.0), (1995, 1996, 1.0), (2005, 2006, 1.1111111111111112), (2009, 2010, 0.25)]
1 PERSON_B [(2007, 2008, 0.0625), (2012, 2013, 0.027777777777777776)]
2 BARTHOLO_L [(2007, 2008, 0.0625), (2014, 2015, 0.015625)]
3 ADDISS_D [(2007, 2008, 0.0625)]
4 VANDENBO_B [(2007, 2008, 0.06944444444444445)]
5 BAUMEIST_R [(1995, 1996, 0.25), (2016, 2017, 0.3611111111111111)]
6 BRUMMETT_B [(2001, 2002, 0.015625)]
7 CHARMAZ_K [(2006, 2007, 1.0)]
8 CHATTERS_L [(1994, 1995, 0.1111111111111111), (2003, 2004, 0.1111111111111111), (2007, 2008, 0.0625), (2008, 2009, 0.027777777777777776), (2016, 2017, 0.2847222222222222), (2017, 2019, 0.0625)]
9 COHEN_S [(1985, 1986, 0.25), (1997, 1998, 0.04), (1998, 1999, 1.0277777777777777), (2001, 2002, 0.0625), (2002, 2003, 1.1111111111111112), (2003, 2004, 0.04), (2004, 2005, 1.0), (2005, 2006, 0.06777777777777777), (2006, 2007, 0.1388888888888889), (2007, 2008, 0.5), (2009, 2010, 0.25), (2010, 2011, 0.1111111111111111), (2012, 2013, 0.25), (2014, 2015, 0.04), (2015, 2016, 0.29), (2016, 2017, 0.5833333333333333)]
10 CUTRONA_C [(2013, 2014, 0.04)]
11 DEMISSIE_M [(2017, 2018, 0.027777777777777776)]
12 EBRAHIM_S [(2014, 2015, 0.01)]
13 ELLISON_C [(1994, 1995, 0.25), (2013, 2014, 0.1111111111111111)]
14 GONZALEZ_S [(1993, 1994, 0.015625), (2003, 2004, 1.0), (2007, 2008, 0.04), (2008, 2009, 1.0), (2009, 2010, 2.111111111111111), (2010, 2011, 0.1736111111111111), (2011, 2012, 0.0625), (2014, 2015, 0.04), (2015, 2016, 1.1315192743764173), (2016, 2017, 0.29), (2018, 2019, 0.0625)]
15 GOTTLIEB_B [(1985, 1986, 1.0), (2002, 2003, 0.027777777777777776), (2006, 2007, 0.0625), (2007, 2008, 0.1111111111111111), (2010, 2011, 0.25), (2014, 2015, 0.1111111111111111), (2018, 2019, 0.027777777777777776)]
16 HELGESON_V [(1998, 1999, 0.25), (2002, 2003, 0.027777777777777776), (2003, 2004, 1.0), (2007, 2008, 0.25), (2018, 2019, 0.04)]
17 HOLLAND_K [(2013, 2014, 0.25)]
18 HOUSE_J [(1982, 1983, 0.2222222222222222), (1988, 1989, 0.2222222222222222), (2012, 2013, 0.027777777777777776), (2013, 2014, 0.0625), (2014, 2015, 0.027777777777777776)]
19 KROL_B [(1993, 1994, 0.1111111111111111)]
```

### delete loops 
```
>>> CCt.delLoops()
>>> L = [ [a,CCt._nodes[a][3]['lab'],CCt.TQnetInSum(a)] for a in A ]
>>> Tot = [(e[0], TQ.total(e[2])) for e in L ]
>>> Tot.sort(key=takeSecond, reverse=True)
>>> Tot[:10]
>>> for i in range(20): print (i, Tot[i][1],CCtt._nodes[Tot[i][0]][3]['lab'])

0 151.26812535983927 WANG_Y
1 121.00817334341139 ZHANG_Y
2 119.99628872624325 WANG_X
3 118.84574181866085 LIU_Y
4 115.50907799391564 CHEN_Y
5 112.86927848555587 ZHANG_J
6 111.42440079675255 LI_Y
7 109.5344986894539 LI_J
8 106.21695737937952 WANG_H
9 102.43612272911757 LI_X
10 93.72616117924264 WANG_J
11 86.47998785040699 LEE_J
12 84.08946364837846 LIU_J
13 81.77249180799765 WANG_L
14 80.65054862685814 KIM_J
15 77.71236878306875 LEE_S
16 77.22154132023176 CHEN_H
17 75.29581282089104 ZHANG_X
18 68.58676286416004 WANG_C
19 67.05030080235815 LI_H
```

### Second collaboration network Co
```
>>> N1 = WAti.TQnormal()
>>> N2 = WAti.transpose()
>>> CCo = N.TQmultiply(N2,N1,oneMode=True)
>>> Do = [ CCo.getLink((v,v),'tq') for v in A ]
>>> for v in range(20): print (v,L[v][1],Do[v])

0 #GRANOVET_M [(1973, 1974, 1.0), (1974, 1975, 2.0), (1978, 1979, 1.0), (1983, 1984, 2.0), (1985, 1986, 1.0), (1995, 1996, 1.0), (2005, 2006, 1.3333333333333333), (2009, 2010, 0.5)]
1 PERSON_B [(2007, 2008, 0.25), (2012, 2013, 0.16666666666666666)]
2 BARTHOLO_L [(2007, 2008, 0.25), (2014, 2015, 0.125)]
3 ADDISS_D [(2007, 2008, 0.25)]
4 VANDENBO_B [(2007, 2008, 0.3333333333333333)]
5 BAUMEIST_R [(1995, 1996, 0.5), (2016, 2017, 0.8333333333333333)]
6 BRUMMETT_B [(2001, 2002, 0.125)]
7 CHARMAZ_K [(2006, 2007, 1.0)]
8 CHATTERS_L [(1994, 1995, 0.3333333333333333), (2003, 2004, 0.3333333333333333), (2007, 2008, 0.25), (2008, 2009, 0.16666666666666666), (2016, 2017, 0.9166666666666665), (2017, 2019, 0.25)]
9 COHEN_S [(1985, 1986, 0.5), (1997, 1998, 0.2), (1998, 1999, 1.1666666666666667), (2001, 2002, 0.25), (2002, 2003, 1.3333333333333333), (2003, 2004, 0.2), (2004, 2005, 1.0), (2005, 2006, 0.3666666666666667), (2006, 2007, 0.5), (2007, 2008, 1.0), (2009, 2010, 0.5), (2010, 2011, 0.3333333333333333), (2012, 2013, 0.5), (2014, 2015, 0.2), (2015, 2016, 0.7), (2016, 2017, 1.4999999999999998)]
10 CUTRONA_C [(2013, 2014, 0.2)]
11 DEMISSIE_M [(2017, 2018, 0.16666666666666666)]
12 EBRAHIM_S [(2014, 2015, 0.1)]
13 ELLISON_C [(1994, 1995, 0.5), (2013, 2014, 0.3333333333333333)]
14 GONZALEZ_S [(1993, 1994, 0.125), (2003, 2004, 1.0), (2007, 2008, 0.2), (2008, 2009, 1.0), (2009, 2010, 2.333333333333333), (2010, 2011, 0.5833333333333333), (2011, 2012, 0.25), (2014, 2015, 0.2), (2015, 2016, 1.4761904761904763), (2016, 2017, 0.7), (2018, 2019, 0.25)]
15 GOTTLIEB_B [(1985, 1986, 1.0), (2002, 2003, 0.16666666666666666), (2006, 2007, 0.25), (2007, 2008, 0.3333333333333333), (2010, 2011, 0.5), (2014, 2015, 0.3333333333333333), (2018, 2019, 0.16666666666666666)]
16 HELGESON_V [(1998, 1999, 0.5), (2002, 2003, 0.16666666666666666), (2003, 2004, 1.0), (2007, 2008, 0.5), (2018, 2019, 0.2)]
17 HOLLAND_K [(2013, 2014, 0.5)]
18 HOUSE_J [(1982, 1983, 0.6666666666666666), (1988, 1989, 0.6666666666666666), (2012, 2013, 0.16666666666666666), (2013, 2014, 0.25), (2014, 2015, 0.16666666666666666)]
19 KROL_B [(1993, 1994, 0.3333333333333333)]
```
```
>>> Au = list(WAti.nodesMode(2))
>>> Au[:10]
>>> Ind = [ [a-70792,WAti._nodes[a][3]['lab'],WAti.TQnetInDeg(a)] for a in Au ]
>>> Ind[:10]
[[1, '#GRANOVET_M', [(1894, 1973, 0), (1973, 1974, 1), (1974, 1975, 2), (1975, 1978, 0), (1978, 1979, 1), (1979, 1983, 0), (1983, 1984, 2), (1984, 1985, 0), (1985, 1986, 1), (1986, 1995, 0), (1995, 1996, 1), (1996, 2005, 0), (2005, 2006, 2), (2006, 2009, 0), (2009, 2010, 1), (2010, 2019, 0)]], [2, 'PERSON_B', [(1894, 2007, 0), (2007, 2008, 1), (2008, 2012, 0), (2012, 2013, 1), (2013, 2019, 0)]], [3, 'BARTHOLO_L', [(1894, 2007, 0), (2007, 2008, 1), (2008, 2014, 0), (2014, 2015, 1), (2015, 2019, 0)]], [4, 'ADDISS_D', [(1894, 2007, 0), (2007, 2008, 1), (2008, 2019, 0)]], [5, 'VANDENBO_B', [(1894, 2007, 0), (2007, 2008, 2), (2008, 2019, 0)]], [6, 'BAUMEIST_R', [(1894, 1995, 0), (1995, 1996, 1), (1996, 2016, 0), (2016, 2017, 2), (2017, 2019, 0)]], [7, 'BRUMMETT_B', [(1894, 2001, 0), (2001, 2002, 1), (2002, 2019, 0)]], [8, 'CHARMAZ_K', [(1894, 2006, 0), (2006, 2007, 1), (2007, 2019, 0)]], [9, 'CHATTERS_L', [(1894, 1994, 0), (1994, 1995, 1), (1995, 2003, 0), (2003, 2004, 1), (2004, 2007, 0), (2007, 2009, 1), (2009, 2016, 0), (2016, 2017, 3), (2017, 2019, 1)]], [10, 'COHEN_S', [(1894, 1985, 0), (1985, 1986, 1), (1986, 1997, 0), (1997, 1998, 1), (1998, 1999, 2), (1999, 2001, 0), (2001, 2002, 1), (2002, 2003, 2), (2003, 2005, 1), (2005, 2008, 2), (2008, 2009, 0), (2009, 2011, 1), (2011, 2012, 0), (2012, 2013, 1), (2013, 2014, 0), (2014, 2015, 1), (2015, 2016, 2), (2016, 2017, 4), (2017, 2019, 0)]]]
>>> D = Ind[0][2]
>>> D
[(1894, 1973, 0), (1973, 1974, 1), (1974, 1975, 2), (1975, 1978, 0), (1978, 1979, 1), (1979, 1983, 0), (1983, 1984, 2), (1984, 1985, 0), (1985, 1986, 1), (1986, 1995, 0), (1995, 1996, 1), (1996, 2005, 0), (2005, 2006, 2), (2006, 2009, 0), (2009, 2010, 1), (2010, 2019, 0)]
>>> C = Do[0]
>>> C
[(1973, 1974, 1.0), (1974, 1975, 2.0), (1978, 1979, 1.0), (1983, 1984, 2.0), (1985, 1986, 1.0), (1995, 1996, 1.0), (2005, 2006, 1.3333333333333333), (2009, 2010, 0.5)]
>>> S = TQ.proportion(C,D)
>>> S
[(1973, 1975, 1.0), (1978, 1979, 1.0), (1983, 1984, 1.0), (1985, 1986, 1.0), (1995, 1996, 1.0), (2005, 2006, 0.6666666666666666), (2009, 2010, 0.5)]
# >>> S1 = TQ.minus(S)
# >>> S1
#[(1973, 1975, -1.0), (1978, 1979, -1.0), (1983, 1984, -1.0), (1985, 1986, -1.0), (1995, 1996, -1.0), (2005, 2006, -0.6666666666666666), (2009, 2010, -0.5)]
# >>> Col = TQ.sum([(1894,2019,1)],S1)
# >>> Col
# [(1894, 1973, 1), (1973, 1975, 0.0), (1975, 1978, 1), (1978, 1979, 0.0), (1979, 1983, 1), (1983, 1984, 0.0), (1984, 1985, 1), (1985, 1986, 0.0), (1986, 1995, 1), (1995, 1996, 0.0), (1996, 2005, 1), (2005, 2006, 0.33333333333333337), (2006, 2009, 1), (2009, 2010, 0.5), (2010, 2019, 1)]
# >>> E = TQ.binary(S)
# >>> Col = TQ.sum(E,S1)
# >>> Col
# [(1973, 1975, 0.0), (1978, 1979, 0.0), (1983, 1984, 0.0), (1985, 1986, 0.0), (1995, 1996, 0.0), (2005, 2006, 0.33333333333333337), (2009, 2010, 0.5)]
```
```
>>> S = [TQ.proportion(Do[a-1],Ind[a-1][2]) for a in A]
>>> Col = [TQ.sum(TQ.binary(s),TQ.minus(s)) for s in S]
>>> Col[0]
[(1973, 1975, 0.0), (1978, 1979, 0.0), (1983, 1984, 0.0), (1985, 1986, 0.0), (1995, 1996, 0.0), (2005, 2006, 0.33333333333333337), (2009, 2010, 0.5)]
>>> 
```

## Collaboration in time: WAcum network 
### Collaborativeness in Co network 
UPD from 25.11.18: it should be called CCn network (second collab net)
```
 RESTART: C:\Mail.Ru Cloud\ANR HSE\ANR Projects\SNA Vlado Batagelj\Final\Temporal analysis\start.py 
>>> net = wdir+"/WAcum.json"
>>> net
'C:/Mail.Ru Cloud/ANR HSE/ANR Projects/SNA Vlado Batagelj/Final/Temporal analysis/WA/WAcum.json'
```
Network constructin 
```
>>> WAtc = N.loadNetJSON(net)
>>> N1 = WAtc.TQnormal()
>>> N2 = WAtc.transpose()
>>> CCo = N.TQmultiply(N2,N1,oneMode=True)
```
Geet loops
```
>>> A = list(CCo.nodes())
>>> Do = [ CCo.getLink((v,v),'tq') for v in A ]
>>> L = [ [a,CCo._nodes[a][3]['lab'],CCo.TQnetInSum(a)] for a in A ]
>>> for v in range(20): print (v,L[v][1],Do[v])
```
Get Indegree 
```
>>> Au = list(WAtc.nodesMode(2))
>>> Au[:10]
>>> Ind = [ [a-70792,WAtc._nodes[a][3]['lab'],WAtc.TQnetInDeg(a)] for a in Au ]
```
Proportion 
```
>>> D = Ind[0][2]
>>> C = Do[0]
>>> S = TQ.proportion(C,D)
>>> S
>>> S = [TQ.proportion(Do[a-1],Ind[a-1][2]) for a in A]
>>> Col = [TQ.sum(TQ.binary(s),TQ.minus(s)) for s in S]
```
Sort by Contribution (Indegree) - 1st variant 
```
>>> def takeSecond(elem): return elem[1]
```
```
>>> Tot = [(e[0], TQ.TqMax(e[2])) for e in L ] #maximum value 
>>> for i in range(20): print (i, Tot[i][1],CCo._nodes[Tot[i][0]][3]['lab'])

>>> Tot.sort(key=takeSecond, reverse=True)
>>> for i in range(20): print (i, Tot[i][1],CCo._nodes[Tot[i][0]][3]['lab'])
0 409.9999999999995 WANG_Y
1 338.99999999999915 WANG_X
2 331.9999999999986 ZHANG_Y
3 320.9999999999993 LIU_Y
4 316.99999999999864 CHEN_Y
5 309.9999999999991 ZHANG_J
6 304.9999999999988 LI_J
7 303.99999999999886 LI_Y
8 286.9999999999986 LI_X
9 284.99999999999943 WANG_H
10 251.99999999999912 WANG_J
...
>>> Tot.sort(key=takeSecond, reverse=True)
>>> for i in range(20): print (i, Tot[i][1],CCo._nodes[Tot[i][0]][3]['lab'])
```
Sort by Contribution (Indegree) - 2nd variant 
```
>>> Tot = [(e[0],Ind[e[0]-1][2][-1][-1]) for e in L ]
>>> Tot[:20]
0 410 WANG_Y
1 339 WANG_X
2 332 ZHANG_Y
3 321 LIU_Y
4 317 CHEN_Y
5 310 ZHANG_J
6 305 LI_J
7 304 LI_Y
8 287 LI_X
9 285 WANG_H
10 252 WANG_J
...
```
Pictures
```
>>> ai = { CCo._nodes[a][3]['lab']:i for i,a in enumerate (A)}
```
By L (Indegree)
```
>>> def picture(i,c="red"):
    tq = L[i][2]; tit = L[i][1]
    N.TQshow(tq,cdir,TQmax,Tmin,Tmax,w,h,tit,fill=c)
>>> ai['LATKIN_C']	    
514
>>> tq = L[514][2]    
>>> tq
>>> TQmax = 130; Tmin = 1970; Tmax = 2019; w = 800; h = 500	    
>>> picture(ai['LATKIN_C'],c="red")	    
>>> picture(ai['VALENTE_T'],c="red")
```
By Col (Proportion)
```
>>> def picture(i,c="red"):
    tq = Col[i]; tit = L[i][1]
    N.TQshow(tq,cdir,TQmax,Tmin,Tmax,w,h,tit,fill=c)	    
>>> picture(ai['DOREIAN_P'],c="blue")	    
>>> TQmax = 1.05; Tmin = 1970; Tmax = 2019; w = 800; h = 500	    
>>> picture(ai['LATKIN_C'],c="blue")    
>>> picture(ai['VALENTE_T'],c="blue")	    
>>> picture(ai['CHRISTAK_N'],c="blue")	    
>>> picture(ai['ROBINS_G'],c="blue")	    
>>> picture(ai['PATTISON_P'],c="blue")	    
>>> picture(ai['BURT_R'],c="red")	    
>>> picture(ai['NEWMAN_M'],c="red")	    
>>> picture(ai['DOREIAN_P'],c="red")	    
>>> picture(ai['WELLMAN_B'],c="red")	    
>>> picture(ai['DUNBAR_R'],c="red")	    
>>> picture(ai['WHITE_H'],c="red")	    
>>> picture(ai['SNIJDERS_T'],c="red")	    
>>> picture(ai['BORGATTI_S'],c="red")	    
>>> picture(ai['CARLEY_K'],c="red")	    
```

## Jan 2020 additional

### Redrawing pictures 
Wang_Y and Zhang_Y 
```
net = wdir+"/WAins.json"
WAi = N.loadNetJSON(net)
A = list(WAi.nodesMode(2))
wInDeg = [ [WAi._nodes[a][3]['lab'],WAi.TQnetInSum(a)] for a in A ]
Tot = [ TQ.total(e[1]) for e in wInDeg ]
L = [ i for (i,t) in enumerate(Tot) if t > 80 ]
for i in L: print(i,Tot[i],WAi._nodes[70793+i][3]['lab'])
```
From here, I get the IDs of the authors of my interest: 
```
2038 410 WANG_Y
1036 332 ZHANG_Y
```
Then:
```
wInDeg[2038]
tq = wInDeg[2038][1]
TQ.TqSummary(tq)
TQmax = 80; Tmin = 2005; Tmax = 2019; w = 800; h = 500
i = 2038; tq = wInDeg[i][1]; tit = wInDeg[i][0]
N.TQshow(tq,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')
```
```
wInDeg[1036]
tq = wInDeg[1036][1]
TQ.TqSummary(tq)
TQmax = 80; Tmin = 2005; Tmax = 2019; w = 800; h = 500
i = 1036; tq = wInDeg[i][1]; tit = wInDeg[i][0]
N.TQshow(tq,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')
```

### Temporal cumulative productivity and contribution 
Network construction: 
```
net = wdir+"/WAcum.json"
WAtc = N.loadNetJSON(net)
N1 = WAtc.TQnormal()
N2 = WAtc.transpose()
CCo = N.TQmultiply(N2,N1,oneMode=True) #should be called CCn
```
Loops (authors' contribution): 
```
A = list(CCo.nodes())
Do = [ CCo.getLink((v,v),'tq') for v in A ]
```
Indegree (number of works): 
```
L = [ [a,CCo._nodes[a][3]['lab'],CCo.TQnetInSum(a)] for a in A ]
```
or 
```
Au = list(WAtc.nodesMode(2))
Ind = [ [a-70792,WAtc._nodes[a][3]['lab'],WAtc.TQnetInDeg(a)] for a in Au ]
```
The results are a little different: 
```
>>> L[121]
[122, 'NEWMAN_M', [(1894, 1999, 0), (1999, 2000, 2.0), (2000, 2001, 6.0), (2001, 2002, 14.999999999999998), (2002, 2003, 24.99999999999999), (2003, 2004, 34.00000000000001), (2004, 2005, 49.00000000000003), (2005, 2006, 56.00000000000005), (2006, 2007, 69.0), (2007, 2008, 72.99999999999999), (2008, 2009, 74.0), (2009, 2010, 76.0), (2010, 2016, 78.99999999999999), (2016, 2019, 80.99999999999999)]]
>>> Ind[121]
[122, 'NEWMAN_M', [(1894, 1999, 0), (1999, 2000, 2), (2000, 2001, 6), (2001, 2002, 15), (2002, 2003, 25), (2003, 2004, 34), (2004, 2005, 49), (2005, 2006, 56), (2006, 2007, 69), (2007, 2008, 73), (2008, 2009, 74), (2009, 2010, 76), (2010, 2016, 79), (2016, 2019, 81)]]
```
Pictures: 
```
ai = { CCo._nodes[a][3]['lab']:i for i,a in enumerate (A)}
```
Picture for total N of works (Indegree) 
```
def picture(i,c="red"):
    tq = L[i][2]; tit = L[i][1]
    N.TQshow(tq,cdir,TQmax,Tmin,Tmax,w,h,tit,fill=c)
ai['LATKIN_C'] 
514
tq = L[514][2]
TQ.TqSummary(tq) # shows us summary according to Latkin, but if we write tq = L[i][2] and then make summary it will be larger 
TQmax = 130; Tmin = 1970; Tmax = 2019; w = 800; h = 500
picture(ai['LATKIN_C'],c="red")
```
OR, using `Ind`:
```
>>> def picture(i,c="red"):
    tq = Ind[i][2]; tit = L[i][1]
    N.TQshow(tq,cdir,TQmax,Tmin,Tmax,w,h,tit,fill=c)
```
Picture for authors' contribution (loops): 
```
>>> def picture(i,c="red"):
    tq = Do[i]; tit = L[i][1]
    N.TQshow(tq,cdir,TQmax,Tmin,Tmax,w,h,tit,fill=c)
tq = Do[i]
TQ.TqSummary(tq)
TQmax = 100; Tmin = 1970; Tmax = 2019; w = 800; h = 500
picture(ai['LATKIN_C'],c="red")
```
## Pictures for the article 

### WA indegree - Number of papers
```
>>> net = wdir+"/WAins.json"
>>> A = list(WAi.nodesMode(2))
>>> len(A)
93011
>>> wInDeg = [ [WAi._nodes[a][3]['lab'],WAi.TQnetInSum(a)] for a in A ]
>>> Tot = [ TQ.total(e[1]) for e in wInDeg ]
>>> L = [ i for (i,t) in enumerate(Tot) if t > 80 ]

>>> ai = { WAi._nodes[a][3]['lab']:i for i,a in enumerate (A)}
>>> def picture(i,c="red"):
    tq = wInDeg[i][1]; tit = wInDeg[i][0]
    N.TQshow(tq,cdir,TQmax,Tmin,Tmax,w,h,tit,fill=c)
>>> TQmax = 16; Tmin = 1970; Tmax = 2019; w = 800; h = 500
>>> picture(ai['DOREIAN_P'],c="blue")
>>> picture(ai['DOREIAN_P'],c="blue")
>>> picture(ai['LATKIN_C'],c="blue")
>>> picture(ai['DUNBAR_R'],c="blue")
>>> picture(ai['NEWMAN_M'],c="blue")
>>> picture(ai['CHRISTAK_N'],c="blue")
>>> picture(ai['CARLEY_K'],c="blue")
>>> picture(ai['BURT_R'],c="blue")
```
### Cn - Collaborativenness indices 
```
>>> net = wdir+"/WAcum.json"
>>> WAtc = N.loadNetJSON(net)
>>> N1 = WAtc.TQnormal()
>>> N2 = WAtc.transpose()
>>> CCo = N.TQmultiply(N2,N1,oneMode=True)
>>> A = list(CCo.nodes())
>>> Do = [ CCo.getLink((v,v),'tq') for v in A ]
>>> L = [ [a,CCo._nodes[a][3]['lab'],CCo.TQnetInSum(a)] for a in A ]
>>> for v in range(20): print (v,L[v][1],Do[v])

>>> Au = list(WAtc.nodesMode(2))
>>> Ind = [ [a-70792,WAtc._nodes[a][3]['lab'],WAtc.TQnetInDeg(a)] for a in Au ]
>>> S = [TQ.proportion(Do[a-1],Ind[a-1][2]) for a in A]
>>> Col = [TQ.sum(TQ.binary(s),TQ.minus(s)) for s in S]
>>> def takeSecond(elem): return elem[1]
>>> Tot = [(e[0], TQ.TqMax(e[2])) for e in L ] #maximum value
>>> Tot.sort(key=takeSecond, reverse=True)
>>> for i in range(20): print (i, Tot[i][1],CCo._nodes[Tot[i][0]][3]['lab'])
>>> Tot = [(e[0],Ind[e[0]-1][2][-1][-1]) for e in L ]

>>> ai = { CCo._nodes[a][3]['lab']:i for i,a in enumerate (A)}
>>> def picture(i,c="red"):
    tq = Col[i]; tit = L[i][1]
    N.TQshow(tq,cdir,TQmax,Tmin,Tmax,w,h,tit,fill=c)
>>> TQmax = 1.05; Tmin = 1970; Tmax = 2019; w = 800; h = 500
>>> picture(ai['DOREIAN_P'],c="blue")
>>> picture(ai['LATKIN_C'],c="blue")
>>> picture(ai['DUNBAR_R'],c="blue")
>>> picture(ai['NEWMAN_M'],c="blue")
>>> picture(ai['CHRISTAK_N'],c="blue")
>>> picture(ai['CARLEY_K'],c="blue")
>>> picture(ai['BORGATTI_S'],c="blue")
>>> picture(ai['SNIJDERS_T'],c="blue")
```
### Ct' - Collaboration per year 
```
>>> net = wdir+"/WAins.json"
>>> WAti = N.loadNetJSON(net)
>>> CCtt = WAti.TQtwo2oneNorm(nType="Newman")
>>> A = list(CCtt.nodes())
>>> len(A)
93011
>>> L = [ [a,CCtt._nodes[a][3]['lab'],CCtt.TQnetInSum(a)] for a in A ]
>>> Tot = [(e[0], TQ.total(e[2])) for e in L ]
>>> Tot.sort(key=takeSecond, reverse=True)
>>> for i in range(20): print (i, Tot[i][1],CCtt._nodes[Tot[i][0]][3]['lab'])
>>> ai = { CCtt._nodes[a][3]['lab']:i for i,a in enumerate (A)}
>>> def picture(i,c="red"):
    tq = L[i][2]; tit = L[i][1]
    N.TQshow(tq,cdir,TQmax,Tmin,Tmax,w,h,tit,fill=c)

>>> TQmax = 10; Tmin = 1970; Tmax = 2019; w = 800; h = 500
>>> picture(121,c="red")
>>> picture(ai['DOREIAN_P'],c="red")
>>> picture(ai['LATKIN_C'],c="red")
>>> picture(ai['VALENTE_T'],c="red")
>>> picture(ai['DUNBAR_R'],c="red")
>>> picture(ai['CHRISTAK_N'],c="red")
>>> picture(ai['CARLEY_K'],c="red")
>>> picture(ai['BURT_R'],c="red")
>>> picture(ai['BORGATTI_S'],c="red")
>>> picture(ai['SNIJDERS_T'],c="red")
```

## Using Python for graphs 
### Ct' collab net: input to collaboration per year
```
net = wdir+"/WAins.json"
WAti = N.loadNetJSON(net)
CCtt = WAti.TQtwo2oneNorm(nType="Newman")

A = list(CCtt.nodes())
L = [ [a,CCtt._nodes[a][3]['lab'],TQ.prodConst(CCtt.TQnetInSum(a), 0.5)] for a in A ] #divide by 2
```
Count total:
```
Tot = [(e[0], TQ.total(e[2])) for e in L ]
Tot[121]	   
(122, 19.016666666666666)
def takeSecond(elem): return elem[1]
Tot.sort(key=takeSecond, reverse=True)
for i in range(20): print (i, Tot[i][1],CCtt._nodes[Tot[i][0]][3]['lab'])
```
Write the TQs: 
```
K = [514,528, 1591, 121, 1521, 1910, 53, 85, 30, 605]
TQs1 = [[L[i][1], L[i][2]] for i in K]
import json
JS = json.dumps(TQs1)
js = open("TQs1.json","w")
js.write(JS)
js.close()
```

### Ct collab net
We decided to use this network to produce authors' contribution to their own works (loops) and work with others.   
```
CCt = WAti.TQtwo2oneNorm()
Dt2 = [ [a,CCt._nodes[a][3]['lab'],CCt.getLink((a,a),'tq')] for a in A ]
Tot2 = [(e[0], TQ.total(e[2])) for e in Dt2 ]

def takeSecond(elem): return elem[1]
Tot2.sort(key=takeSecond, reverse=True)
for i in range(20): print (i, Tot2[i][1], CCt._nodes[Tot2[i][0]][3]['lab'])
```
Write TQs:
```
K = [514,528, 1591, 121, 1521, 1910, 53, 85, 30, 605]
TQs2 = [[Dt2[i][1], Dt2[i][2]] for i in K]
JS = json.dumps(TQs2)
js = open("TQs2.json","w")
js.write(JS)
js.close()
```
Check in R: 
```
JSON1 <- "C:/Mail.Ru Cloud/ANR HSE/ANR Projects/SNA Vlado Batagelj/Final/Temporal analysis/WA/TQs1.json"
JSON2 <- "C:/Mail.Ru Cloud/ANR HSE/ANR Projects/SNA Vlado Batagelj/Final/Temporal analysis/WA/TQs2.json"
TQs1 <- fromJSON(JSON1,flatten=TRUE) #with others 
TQs2 <- fromJSON(JSON2,flatten=TRUE) #single 
TQs1[[1]]
TQs2[[1]]

> TQs2[[1]]
[[1]]
[1] "LATKIN_C"

[[2]]
      [,1] [,2]       [,3]
 [1,] 1994 1995 0.04000000
 [2,] 1995 1996 0.04818594
 [3,] 1996 1997 0.19111111
 [4,] 1997 1998 0.06250000
 [5,] 1998 1999 0.04000000
 [6,] 1999 2000 0.12500000
 [7,] 2000 2001 0.04000000
 [8,] 2001 2003 0.25000000
 [9,] 2003 2004 0.45138889
[10,] 2004 2005 0.23784722
[11,] 2005 2006 0.41276927
[12,] 2006 2007 0.62333333
[13,] 2007 2008 0.58250000
[14,] 2008 2009 1.00825539
[15,] 2009 2010 0.26212249
[16,] 2010 2011 1.49811014
[17,] 2011 2012 0.70927369
[18,] 2012 2013 0.62673611
[19,] 2013 2014 0.93374150
[20,] 2014 2015 0.32138889
[21,] 2015 2016 1.64425347
[22,] 2016 2017 0.35747606
[23,] 2017 2018 0.37188938
[24,] 2018 2019 0.06250000

> 
> TQs1[[1]]
[[1]]
[1] "LATKIN_C"

[[2]]
      [,1] [,2]      [,3]
 [1,] 1894 1994 0.0000000
 [2,] 1994 1995 0.2000000
 [3,] 1995 1996 0.3095238
 [4,] 1996 1997 0.7333333
 [5,] 1997 1998 0.2500000
 [6,] 1998 1999 0.2000000
 [7,] 1999 2000 0.5000000
 [8,] 2000 2001 0.2000000
 [9,] 2001 2002 0.8333333
[10,] 2002 2003 0.5000000
[11,] 2003 2004 1.2500000
[12,] 2004 2005 0.7916667
[13,] 2005 2006 1.2261905
[14,] 2006 2007 1.7000000
[15,] 2007 2008 1.4500000
[16,] 2008 2009 2.4345238
[17,] 2009 2010 1.2297980
[18,] 2010 2011 1.9853535
[19,] 2011 2012 3.0794012
[20,] 2012 2013 1.7916667
[21,] 2013 2014 3.3761905
[22,] 2014 2015 1.3500000
[23,] 2015 2016 2.1041667
[24,] 2016 2017 1.3706349
[25,] 2017 2018 1.8769231
[26,] 2018 2019 0.2500000
> 
```
But if we sum values for Ct' and Ct nets, we do not get the same values as in Table 1 in the paper.     
That's why I propose to place at the same picture the values for Ct only: input to collaboration with others, and input to the own works. 
```
CCt.delLoops()
L = [ [a,CCt._nodes[a][3]['lab'],TQ.prodConst(CCt.TQnetInSum(a),0.5)] for a in A ] # divide by 2
TotL = [(e[0], TQ.total(e[2])) for e in L ]
```
(here we also need to delete loops and devide by 2)
Check
```
>>> Tot2[121] # loops of Ct 
(122, 38.8213888888889)
>>> TotL[121] # collaboration with others Ct   
(122, 11.195277777777777)
38.8213888888889 + 11.195277777777777 = 50.02
```
Write TQs: 
```
TQs3 = [[L[i][1], L[i][2]] for i in K]
JS = json.dumps(TQs3)
js = open("TQs3.json","w")
js.write(JS)
js.close()
```
```
JSON3 <- "C:/Mail.Ru Cloud/ANR HSE/ANR Projects/SNA Vlado Batagelj/Final/Temporal analysis/WA/TQs3.json"
TQs3 <- fromJSON(JSON3,flatten=TRUE) #Ct with others 
TQs3[[1]]
coHist(TQs2[[8]],TQs3[[8]], 1970,2018, PDF = FALSE, w = 6, cex.names=0.7)
```
![Burt](https://github.com/bavla/SocNet/blob/master/Rplot01_Burt.png)

We decided to make a graph so that it will be sum (total imput) of the authors and the loops (what was contributed each year and what was author's own work) for network Ct. That's why we had to make a sum of TQs2 and TQs3. At first we wanted to do it in R, but then we realized it's not possible, as the time slots were different. Then we made it in Python in the following way. 
```
TQs2[1][1]
TQs3[1][1]
TQ.sum(TQs2[1][1], TQs3[1][1])
TQs4 = [[TQs2[k][0], TQ.sum(TQs2[k][1], TQs3[k][1])] for k in range(len(K))]
JS = json.dumps(TQs4)
js = open("TQs4.json","w")
js.write(JS)
js.close()
```
and in R we made pictures: 
```
JSON4 <- "C:/Mail.Ru Cloud/ANR HSE/ANR Projects/SNA Vlado Batagelj/Final/Temporal analysis/WA/TQs4.json"
TQs4 <- fromJSON(JSON4,flatten=TRUE) #Ct sum 

coHist(TQs4[[1]],TQs2[[1]], 1970,2018, PDF = TRUE, w = 6, cex.names=0.7)
for (i in 1:10) coHist(TQs4[[i]], TQs2[[i]], 1970,2018, PDF = TRUE, w = 6, cex.names=0.45)

OR, developed vesrion: 

N <- c("Carl Latkin","Thomas Valente","Robin Dunbar", "Mark Newman", "Nicholas Christakis", "Patrick Doreian", "Kathleen Carley", "Robert Burt", "Stephen Borgatti", "Tom Snijders")
col=c("purple4","pink2","tomato1")
for (i in 1:10) coHist(TQs4[[i]], TQs2[[i]], 1970,2018, PDF = TRUE, w = 6, cex.names=0.45, ylim = c(0,8), lab=N[i], col = col)
```

## Temporal collaborativenness
### Analysis 
Instanteneous network `WAti`
```
net = wdir+"/WAins.json"
WAti = N.loadNetJSON(net)
N1i = WAti.TQnormal()
N2i = WAti.transpose()
CCoi = N.TQmultiply(N2i,N1i,oneMode=True)

Ai = list(CCoi.nodes())
Doi = [ CCoi.getLink((v,v),'tq') for v in Ai ]

Indgree: 
Aui = list(WAti.nodesMode(2))
Indi = [ [a-70792,WAti._nodes[a][3]['lab'],WAti.TQnetInDeg(a)] for a in Aui ]

Self-sufficiency: 
Si = [[a, TQ.proportion(Doi[a-1],Indi[a-1][2]) ] for a in Ai]
Collaborativenness: 
Coli = [[CCoi._nodes[a][3]['lab'], TQ.sum(TQ.binary(s),TQ.minus(s))] for a,s in Si]
Write:
K = [514,528, 1591, 121, 1521, 1910, 53, 85, 30, 605]
TQsCi = [Coli[i] for i in K]
import json
JS = json.dumps(TQsCi)
json = open("TQsCi.json","w")
json.write(JS)
json.close()
```

Cumulative network `WAc`
```
net = wdir+"/WAcum.json"
WAtc = N.loadNetJSON(net)
N1c = WAtc.TQnormal()
N2c = WAtc.transpose()
CCoc = N.TQmultiply(N2c,N1c,oneMode=True)
Ac = list(CCoc.nodes())
Doc = [ CCoc.getLink((v,v),'tq') for v in Ac ]
Auc = list(WAtc.nodesMode(2))
Indc = [ [a-70792,WAtc._nodes[a][3]['lab'],WAtc.TQnetInDeg(a)] for a in Auc ]
Sc = [[a, TQ.proportion(Doc[a-1],Indc[a-1][2]) ] for a in Ac]
Colc = [[CCoc._nodes[a][3]['lab'], TQ.sum(TQ.binary(s),TQ.minus(s))] for a,s in Sc]

K = [514,528, 1591, 121, 1521, 1910, 53, 85, 30, 605]
TQsCc = [Colc[i] for i in K]
import json
JS = json.dumps(TQsCc)
json = open("TQsCc.json","w")
json.write(JS)
json.close()
```
### Pictures in R
```
JSON1 <- "C:/Mail.Ru Cloud/ANR HSE/ANR Projects/SNA Vlado Batagelj/Final/Temporal analysis/WA/TQsCi.json"
JSON2 <- "C:/Mail.Ru Cloud/ANR HSE/ANR Projects/SNA Vlado Batagelj/Final/Temporal analysis/WA/TQsCc.json"
TQsCi <- fromJSON(JSON1,flatten=TRUE) #Co net - collaborativenness from WAti inst
TQsCc <- fromJSON(JSON2,flatten=TRUE) #Co net - collaborativenness from WAtc cum 
TQsCi[1]
TQsCc[1]

col = c("steelblue","khaki2","pink2")

N <- c("Carl Latkin","Thomas Valente","Robin Dunbar", "Mark Newman", "Nicholas Christakis", "Patrick Doreian", "Kathleen Carley", "Robert Burt", "Stephen Borgatti", "Tom Snijders")
for (i in 1:10) coHist(TQsCi[[i]], TQsCc[[i]], 1980,2018,col = col, ylim = c(0,1), ylab = 0.94, lab=N[i], cex.lab=1, w=6,h=4.2, cex.axis=0.45,cex.names=0.45, PDF = TRUE)
```
**Check for Doreian: **

Inst: 
```
>>> Coli[1910]
['DOREIAN_P', [(1970, 1971, 0.0), (1974, 1975, 0.0), (1980, 1983, 0.0), (1984, 1985, 0.5), (1985, 1986, 0.125), (1986, 1989, 0.0), (1989, 1990, 0.25), (1990, 1991, 0.5833333333333334), (1992, 1993, 0.6111111111111112), (1994, 1995, 0.41666666666666674), (1995, 1996, 0.6666666666666667), (1996, 1997, 0.5625), (2000, 2001, 0.6666666666666667), (2001, 2002, 0.25), (2002, 2003, 0.0), (2003, 2004, 0.5), (2004, 2006, 0.6666666666666667), (2006, 2007, 0.0), (2007, 2008, 0.9791666666666666), (2008, 2009, 0.16666666666666663), (2009, 2011, 0.5), (2011, 2012, 0.75), (2012, 2013, 0.6041666666666667), (2013, 2014, 0.7222222222222223), (2014, 2015, 0.625), (2015, 2016, 0.25), (2016, 2017, 0.5), (2017, 2018, 0.5833333333333334), (2018, 2019, 0.6666666666666667)]]
```
Cumulative: 
```
>>> Colc[1910]
['DOREIAN_P', [(1970, 1984, 0.0), (1984, 1985, 0.0714285714285714), (1985, 1986, 0.09090909090909094), (1986, 1987, 0.0714285714285714), (1987, 1988, 0.0625), (1988, 1989, 0.04761904761904767), (1989, 1990, 0.06521739130434778), (1990, 1992, 0.10666666666666658), (1992, 1994, 0.1607142857142857), (1994, 1995, 0.19270833333333326), (1995, 1996, 0.20707070707070696), (1996, 2000, 0.24549549549549543), (2000, 2001, 0.2565789473684209), (2001, 2002, 0.25625), (2002, 2003, 0.25), (2003, 2004, 0.25595238095238093), (2004, 2005, 0.27462121212121215), (2005, 2006, 0.2833333333333333), (2006, 2007, 0.2712765957446809), (2007, 2008, 0.2860243055555557), (2008, 2009, 0.2768429487179488), (2009, 2010, 0.28105345911949686), (2010, 2011, 0.28901515151515156), (2011, 2012, 0.29724702380952384), (2012, 2013, 0.31770833333333337), (2013, 2014, 0.3369708994708994), (2014, 2015, 0.3458333333333333), (2015, 2016, 0.3429726368159204), (2016, 2017, 0.3475241545893719), (2017, 2018, 0.35416666666666663), (2018, 2019, 0.3585069444444443)]]
```

## Productivity - Picture 
### For 10 authors
```
JSON <- "C:/Mail.Ru Cloud/ANR HSE/ANR Projects/SNA Vlado Batagelj/Final/Temporal analysis/WA/TQs.json"
TQs <- fromJSON(JSON,flatten=TRUE)

N <- c("Carl Latkin","Thomas Valente","Robin Dunbar", "Mark Newman", "Nicholas Christakis", "Patrick Doreian", "Kathleen Carley", "Robert Burt", "Stephen Borgatti", "Tom Snijders")
for (i in 1:10) biHist(TQs[[i]],1970,2018,col=c("steelblue","khaki2"), w = 6, h = 4.2, PDF = TRUE, cex.names=0.45, ylim = c (0,120), lab=N[i])
```
### For Chineese authors
```
>>> net = wdir+"/WAins.json"
>>> net
'C:/Mail.Ru Cloud/ANR HSE/ANR Projects/SNA Vlado Batagelj/Final/Temporal analysis/WA/WAins.json'
>>> WAi = N.loadNetJSON(net)

>>> A = list(WAi.nodesMode(2))
>>> len(A)
93011
>>> wInDeg = [ [WAi._nodes[a][3]['lab'],WAi.TQnetInSum(a)] for a in A ]

>>> Tot = [ TQ.total(e[1]) for e in wInDeg ]
>>> L = [ i for (i,t) in enumerate(Tot) if t > 300 ]
>>> TQsCh = [wInDeg[2038], wInDeg[1036]]
>>> import json
>>> JS = json.dumps(TQsCh)
>>> json = open("TQsCh.json","w")
>>> json.write(JS)
507
>>> json.close()
```
In R: 
```
setwd("C:/Mail.Ru Cloud/ANR HSE/ANR Projects/SNA Vlado Batagelj/Final/Temporal analysis/WA")
getwd()
library(jsonlite)

JSONCh <- "C:/Mail.Ru Cloud/ANR HSE/ANR Projects/SNA Vlado Batagelj/Final/Temporal analysis/WA/TQsCh.json"
TQsCh <- fromJSON(JSONCh,flatten=TRUE) # wInDeg productivity 
TQsCh[1]

N <- c("Wang Y","Zhang Y")
siHist(TQsCh[[1]], 2005,2018, instant=TRUE,lab=N[1],PDF=TRUE,w=6,h=4.2,ylim=c(0,80),
       col="purple4",cex.axis=0.7,cex.names=0.7,xpd=FALSE,xlab=0,ylab=NULL,cex.lab=1)
```
## Check for Doreian

There are some features in Doreian's plot. For example, decreasing values in the years 1986, 1987, 1988. Because of this, I decided to check the calculations: instantaneous
```
>>> Doi[1910]	       Indi[1910]		Coli[1910]
[		       [1911, 'DOREIAN_P',      [['DOREIAN_P', [
(1970, 1971, 2.0),     (1970, 1971, 2), 	(1970, 1971, 0.0),
(1974, 1975, 1.0),     (1974, 1975, 1), 	(1974, 1975, 0.0),
(1980, 1983, 1.0),     (1980, 1983, 1),  	(1980, 1983, 0.0),
(1984, 1985, 0.5),     (1984, 1985, 1), 	(1984, 1985, 0.5),
(1985, 1986, 3.5),     (1985, 1986, 4), 	(1985, 1986, 0.125),
(1986, 1987, 3.0),     (1986, 1987, 3), 	(1986, 1989, 0.0),
(1987, 1988, 2.0),     (1987, 1988, 2),
(1988, 1989, 5.0),     (1988, 1989, 5),
(1989, 1990, 1.5),     (1989, 1991, 2), 	(1989, 1990, 0.25),
(1990, 1991, 0.8333),                           (1990, 1991, 0.5833),
(1992, 1993, 1.1666),  (1992, 1993, 3), 	(1992, 1993, 0.6111),
(1994, 1995, 2.3333),  (1994, 1995, 4), 	(1994, 1995, 0.4166),
(1995, 1996, 0.3333),  (1995, 1996, 1), 	(1995, 1996, 0.6666),
(1996, 1997, 1.75),    (1996, 1997, 4), 	(1996, 1997, 0.5625),
(2000, 2001, 0.3333),  (2000, 2001, 1), 	(2000, 2001, 0.6666),
(2001, 2002, 1.5),     (2001, 2002, 2), 	(2001, 2002, 0.25),
(2002, 2003, 1.0),     (2002, 2004, 1), 	(2002, 2003, 0.0),
(2003, 2004, 0.5),                              (2003, 2004, 0.5),
(2004, 2005, 0.6666),  (2004, 2005, 2), 	(2004, 2006, 0.6666),
(2005, 2006, 0.3333),  (2005, 2006, 1),
(2006, 2007, 2.0),     (2006, 2007, 2),		(2006, 2007, 0.0),
(2007, 2008, 0.0208),  (2007, 2008, 1),		(2007, 2008, 0.9791),
(2008, 2009, 3.3333),  (2008, 2009, 4), 	(2008, 2009, 0.1666),
(2009, 2010, 0.5),     (2009, 2010, 1),  	(2009, 2011, 0.5),
(2010, 2011, 1.0),     (2010, 2011, 2),
(2011, 2012, 0.25),    (2011, 2012, 1), 	(2011, 2012, 0.75),
(2012, 2013, 1.5833),  (2012, 2013, 4), 	(2012, 2013, 0.6041),
(2013, 2014, 0.8333),  (2013, 2014, 3),		(2013, 2014, 0.7222),
(2014, 2015, 0.75),    (2014, 2018, 2), 	(2014, 2015, 0.625),
(2015, 2016, 1.5),     (2018, 2019, 1)		(2015, 2016, 0.25),
(2016, 2017, 1.0),	   ]]			(2016, 2017, 0.5),
(2017, 2018, 0.8333), 				(2017, 2018, 0.5833),
(2018, 2019, 0.3333)]				(2018, 2019, 0.6666)
```
and cumulative
```
>>> Doc[1910]		 Indc[1910]		Colc[1910]
[						[1911, 'DOREIAN_P',
                         [(1894, 1970, 0),
(1970, 1974, 2.0), 	 (1970, 1974, 2),	(1970, 1984, 0.0),
(1974, 1980, 3.0), 	 (1974, 1980, 3),
(1980, 1981, 4.0), 	 (1980, 1981, 4),
(1981, 1982, 5.0), 	 (1981, 1982, 5),
(1982, 1984, 6.0), 	 (1982, 1984, 6),
(1984, 1985, 6.5), 	 (1984, 1985, 7),	(1984, 1985, 0.0714),
(1985, 1986, 10.0), 	 (1985, 1986, 11),	(1985, 1986, 0.0909),
(1986, 1987, 13.0), 	 (1986, 1987, 14),	(1986, 1987, 0.0714),
(1987, 1988, 15.0), 	 (1987, 1988, 16),	(1987, 1988, 0.0625),
(1988, 1989, 20.0), 	 (1988, 1989, 21),	(1988, 1989, 0.0476),
(1989, 1990, 21.5), 	 (1989, 1990, 23),	(1989, 1990, 0.0652),
(1990, 1992, 22.3333), 	 (1990, 1992, 25), 	(1990, 1992, 0.1066),
(1992, 1994, 23.5), 	 (1992, 1994, 28),	(1992, 1994, 0.1607),
(1994, 1995, 25.8333),	 (1994, 1995, 32),	(1994, 1995, 0.1927),
(1995, 1996, 26.1666, 	 (1995, 1996, 33),	(1995, 1996, 0.2070),
(1996, 2000, 27.9166), 	 (1996, 2000, 37), 	(1996, 2000, 0.2454),
(2000, 2001, 28.2500),	 (2000, 2001, 38),	(2000, 2001, 0.2565),
(2001, 2002, 29.75),	 (2001, 2002, 40),	(2001, 2002, 0.2562),
(2002, 2003, 30.75),	 (2002, 2003, 41),	(2002, 2003, 0.25),
(2003, 2004, 31.25),	 (2003, 2004, 42),	(2003, 2004, 0.2559),
(2004, 2005, 31.9166),	 (2004, 2005, 44), 	(2004, 2005, 0.2746),
(2005, 2006, 32.25),	 (2005, 2006, 45),	(2005, 2006, 0.2833),
(2006, 2007, 34.25),	 (2006, 2007, 47),	(2006, 2007, 0.2712),
(2007, 2008, 34.2708), 	 (2007, 2008, 48),	(2007, 2008, 0.2860),
(2008, 2009, 37.6041), 	 (2008, 2009, 52),	(2008, 2009, 0.2768),
(2009, 2010, 38.1041),	 (2009, 2010, 53), 	(2009, 2010, 0.2810),
(2010, 2011, 39.1041),	 (2010, 2011, 55),	(2010, 2011, 0.2890),
(2011, 2012, 39.3541),	 (2011, 2012, 56),	(2011, 2012, 0.2972),
(2012, 2013, 40.9375),	 (2012, 2013, 60),	(2012, 2013, 0.3177),
(2013, 2014, 41.7708), 	 (2013, 2014, 63), 	(2013, 2014, 0.3369),
(2014, 2015, 42.5208), 	 (2014, 2015, 65),	(2014, 2015, 0.3458),
(2015, 2016, 44.0208),	 (2015, 2016, 67),	(2015, 2016, 0.3429),
(2016, 2017, 45.0208),	 (2016, 2017, 69), 	(2016, 2017, 0.3475),
(2017, 2018, 45.8541),	 (2017, 2018, 71),	(2017, 2018, 0.3541),
(2018, 2019, 46.1875)]	 (2018, 2019, 72)	(2018, 2019, 0.3585)
```
It turns out that everything is OK. The main lesson learned is that for a year t in which the author wrote only single author works Ki(t) = 0 - we do not get a bar in the instantaneous plot. For example for Doreian, such years are (see Figure 6): 1970, 1974, 1980-82, 1986-88, 2006. These years (can) make a decrease of the height of the corresponding cumulative bar. In the year 2007 Doreian coauthored with 47 coauthors the paper Snijders et al (2007) _Discussion on the paper by Handcock, Raftery and Tantrum_. Journal of the Royal Statistical Society: Series A — Statistics in Society, 170(2), 322–354. doi:10.1111/j.1467-985X.2007.00471.x - for this year his collaborativness is Ki(2007) = 0.9791.

### Number of co-authored papers and fractional contribution
Vlado's code 
```
gdir = 'c:/users/batagelj/work/python/graph/Nets'
wdir = "C:/Users/batagelj/work/Python/WoS/SocNet/2018/Time/work"
cdir = "C:/Users/batagelj/work/Python/WoS/SocNet/2018/Time/work/chart"
import sys, os, re, datetime, json
sys.path = [gdir]+sys.path; os.chdir(wdir)
from TQ import *
from Nets import Network as N

net = wdir+"/WAins.json"
WAi = N.loadNetsJSON(net)
A = list(WAi.nodesMode(2))
K = [514,528, 1591, 121, 1521, 1910, 53, 85, 30, 605]
def takeSecond(elem): return elem[1]

wInDeg = [ [a,WAi._nodes[a][3]['lab'],WAi.TQnetInSum(a)] for a in A ]

Tot1 = [(e[0], TQ.total(e[2]), e[1]) for e in wInDeg ]
Tot1.sort(key=takeSecond, reverse=True)
for i in range(20): print(i, Tot1[i][1], Tot1[i][2])

TQs1 = [[wInDeg[i][1], wInDeg[i][2]] for i in K]
for e in TQs1: print(e[0],TQ.total(e[1]))

JS = json.dumps(TQs1)
js = open("TQs-1.json","w")
js.write(JS)
js.close()

WAni = WAi.TQnormal()

wInFrac = [ [a,WAni._nodes[a][3]['lab'],WAni.TQnetInSum(a)] for a in A ]
Tot2 = [(e[0], TQ.total(e[2]), e[1]) for e in wInFrac ]
Tot2.sort(key=takeSecond, reverse=True)
for i in range(20): print(i, Tot2[i][1], Tot2[i][2])

TQs2 = [[wInFrac[i][1], wInFrac[i][2]] for i in K]
for e in TQs2: print(e[0],TQ.total(e[1]))

JS = json.dumps(TQs2)
js = open("TQs-2.json","w")
js.write(JS)
js.close()
```
Plot in R: 
```
setwd("C:/Mail.Ru Cloud/ANR HSE/ANR Projects/SNA Vlado Batagelj/Final/Temporal analysis/WA")
getwd()
library(jsonlite)

JSON <- "https://raw.githubusercontent.com/bavla/Nets/master/data/time/TQs.json"

JSON1 <- "C:/Mail.Ru Cloud/ANR HSE/ANR Projects/SNA Vlado Batagelj/Final/Temporal analysis/WA/TQs-1.json"
JSON2 <- "C:/Mail.Ru Cloud/ANR HSE/ANR Projects/SNA Vlado Batagelj/Final/Temporal analysis/WA/TQs-2.json"
TQs1 <- fromJSON(JSON1,flatten=TRUE) # number of co-authored papers 
TQs2 <- fromJSON(JSON2,flatten=TRUE) # fractional contribution

TQs1[]
TQs2[]

source("https://raw.githubusercontent.com/bavla/Nets/master/source/hist.R")

N <- c("Carl Latkin","Thomas Valente","Robin Dunbar", "Mark Newman", "Nicholas Christakis", "Patrick Doreian", "Kathleen Carley", "Ronald Burt", "Stephen Borgatti", "Tom Snijders")

col=c("purple4","pink2","tomato1")
for (i in 1:10) 
{
  tri <- paste(N[[i]],"6.pdf",sep="")
  coHist(TQs1[[i]], TQs2[[i]], 1970,2018, w = 6, PDF=tri, cex.names=0.45, ylim = c(0,15), lab=N[i], col = col)
}
```