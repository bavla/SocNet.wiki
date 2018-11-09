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
>>> wIndeg[121]
['NEWMAN_M', [(1894, 1999, 0), (1999, 2000, 2), (2000, 2001, 4), (2001, 2002, 9), (2002, 2003, 10), (2003, 2004, 9), (2004, 2005, 15), (2005, 2006, 7), (2006, 2007, 13), (2007, 2008, 4), (2008, 2009, 1), (2009, 2010, 2), (2010, 2011, 3), (2011, 2016, 0), (2016, 2017, 2), (2017, 2019, 0)]]
>>> tq = wIndeg[121][1]
>>> TQ.TqSummary(tq)
(1894, 2019, 0, 15)
>>> TQmax = 16; Tmin = 1990; Tmax = 2019; w = 800; h = 500
>>> i = 121; tq = wIndeg[i][1]; tit = wIndeg[i][0]
>>> N.TQshow(tq,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')
>>> 
```
PICTURES
```
>>> def picture(i,c="red"):
    tq = wIndeg[i][1]; tit = wIndeg[i][0]
    N.TQshow(tq,cdir,TQmax,Tmin,Tmax,w,h,tit,fill
>>> picture(1521,c="green")
>>> ai = { WAi._nodes[a][3]['lab']:i for i,a in enumerate (A)}
>>> ai['VALENTE_T']
>>> picture(ai['EVERETT_M'],c="blue")
```
Some names
```
>>> picture
<function picture at 0x00000073CB1F6730>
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
>>> ia=dict(zip(WAi._nodes[70792:][3]['lab'],range(93011)))
Traceback (most recent call last):
  File "<pyshell#43>", line 1, in <module>
    ia=dict(zip(WAi._nodes[70792:][3]['lab'],range(93011)))
TypeError: unhashable type: 'slice'
>>> ai = { WAi._nodes[a][3]['lab']:i for i,a in enumerate (A)}
>>> ai['VALENTE_T']
528
>>> picture(ai['EVERETT_M'],c="blue")
>>> TQmax = 16; Tmin = 1970; Tmax = 2019; w = 800; h = 500
>>> picture(ai['EVERETT_M'],c="blue")
>>> picture(ai['BATAGELJ_V'],c="blue")
>>> picture(ai['FERLIGOJ_A'],c="blue")
>>> picture(ai['GRANOVET_M'],c="blue")
Traceback (most recent call last):
  File "<pyshell#51>", line 1, in <module>
    picture(ai['GRANOVET_M'],c="blue")
KeyError: 'GRANOVET_M'
>>> picture(ai['#GRANOVET_M'],c="blue")
>>> picture(ai['BARABASI_A'],c="blue")
>>> picture(ai['WASSERMA_S'],c="blue")
>>> picture(ai['SNIJDERS_T'],c="red")
>>> picture(ai['PATTISON_P'],c="red")
>>> 
```
