## Adding time to WA network 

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

Implement reading BOM Unicode files. Currently the files should be saved without BOM.

## Analysis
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
{'simple': False, 'mode': 2, 'multirel': False, 'temporal': True, 'Network': 'test', 'title': 'cumulative', 'meta': [{'date': 'Mon Nov  5 17:37:49 2018', 'title': 'TwoMode2netJSON'}, {'date': 'Mon Nov  5 17:37:50 2018', 'title': 'saved from Graph to netJSON'}], 'legends': {'Tlabs': {'1894': '1894', '1895': '1895', '1896': '1896', '1897': '1897', '1898': '1898', '1899': '1899', '1900': '1900', '1901': '1901', '1902': '1902', '1903': '1903', '1904': '1904', '1905': '1905', '1906': '1906', '1907': '1907', '1908': '1908', '1909': '1909', '1910': '1910', '1911': '1911', '1912': '1912', '1913': '1913', '1914': '1914', '1915': '1915', '1916': '1916', '1917': '1917', '1918': '1918', '1919': '1919', '1920': '1920', '1921': '1921', '1922': '1922', '1923': '1923', '1924': '1924', '1925': '1925', '1926': '1926', '1927': '1927', '1928': '1928', '1929': '1929', '1930': '1930', '1931': '1931', '1932': '1932', '1933': '1933', '1934': '1934', '1935': '1935', '1936': '1936', '1937': '1937', '1938': '1938', '1939': '1939', '1940': '1940', '1941': '1941', '1942': '1942', '1943': '1943', '1944': '1944', '1945': '1945', '1946': '1946', '1947': '1947', '1948': '1948', '1949': '1949', '1950': '1950', '1951': '1951', '1952': '1952', '1953': '1953', '1954': '1954', '1955': '1955', '1956': '1956', '1957': '1957', '1958': '1958', '1959': '1959', '1960': '1960', '1961': '1961', '1962': '1962', '1963': '1963', '1964': '1964', '1965': '1965', '1966': '1966', '1967': '1967', '1968': '1968', '1969': '1969', '1970': '1970', '1971': '1971', '1972': '1972', '1973': '1973', '1974': '1974', '1975': '1975', '1976': '1976', '1977': '1977', '1978': '1978', '1979': '1979', '1980': '1980', '1981': '1981', '1982': '1982', '1983': '1983', '1984': '1984', '1985': '1985', '1986': '1986', '1987': '1987', '1988': '1988', '1989': '1989', '1990': '1990', '1991': '1991', '1992': '1992', '1993': '1993', '1994': '1994', '1995': '1995', '1996': '1996', '1997': '1997', '1998': '1998', '1999': '1999', '2000': '2000', '2001': '2001', '2002': '2002', '2003': '2003', '2004': '2004', '2005': '2005', '2006': '2006', '2007': '2007', '2008': '2008', '2009': '2009', '2010': '2010', '2011': '2011', '2012': '2012', '2013': '2013', '2014': '2014', '2015': '2015', '2016': '2016', '2017': '2017', '2018': '2018'}}, 'required': {'nodes': ['id', 'mode', 'lab', 'act'], 'links': ['n1', 'n2', 'type', 'tq']}, 'dim': [70792, 93012], 'directed': True, 'trace': ['Mon Nov  5 17:37:49 2018', ['N408819', 'C:\\Mail.Ru Cloud\\ANR HSE\\ANR Projects\\SNA Vlado Batagelj\\Final\\Temporal analysis\\WA'], 'Graph', 'twoMode2netJSON', ['C:/Mail.Ru Cloud/ANR HSE/ANR Projects/SNA Vlado Batagelj/Final/Obtained networks/Reduced nets/YearR.clu', 'C:/Mail.Ru Cloud/ANR HSE/ANR Projects/SNA Vlado Batagelj/Final/Obtained networks/Reduced nets/WAwr.net'], ['input', 'input']], 'time': (1894, 2018)}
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
## 09 November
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

## Collaboration in time
### WAint network 
```
RESTART: C:\Mail.Ru Cloud\ANR HSE\ANR Projects\SNA Vlado Batagelj\Final\Temporal analysis\start.py 
>>> net = wdir+"/WAins.json"
>>> net
'C:/Mail.Ru Cloud/ANR HSE/ANR Projects/SNA Vlado Batagelj/Final/Temporal analysis/WA/WAins.json'
>>> WAti = N.loadNetJSON(net)
```

## 4th collaboration net (Newman) 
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

## 3rd collaboration net 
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

## Second collaboration network Co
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


