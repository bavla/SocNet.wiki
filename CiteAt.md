# Temporal citation analysis 

## Diagrams from TCiA
For the first 6 or 8 from Table 1 (second or third column):    
1. joint diagram of indeg TCiA and windeg TCiA     
2. diagram windeg TCiA''    

I selected the 3rd column:     
NEWMAN_M      
GRANOVET_M      
BURT_R     
FREEMAN_L     
BARABASI_A     
WASSERMA_S     
WATTS_D     
FAUST_K     

### TCiA construction
TCiA = TCite * TWA

Python - `start.py` [Link](https://github.com/bavla/SocNet/wiki/HowTo)
```
wdir = "C:/Mail.Ru Cloud/ANR HSE/ANR Projects/SNA Vlado Batagelj/Final/Temporal analysis/ACiA_authors citation"
net = wdir+"/CiteIns.json"
Ci = N.loadNetJSON(net)
net = wdir+"/WAins.json"
WAi = N.loadNetJSON(net)
Cii = Ci.one2twoMode()
TCiA = N.TQmultiply(Cii,WAi,oneMode=False)
A = list(TCiA.nodesMode(2))
len(A)
163803
```
Here I have a problem: the network should be two-mode, but it shows the number of all nodes (70.792 works and 93.011 authors)    
```
TCiA._info
{'simple': True, 'mode': 2, 'multirel': False, 'temporal': True, 'Network': 'testXtest', 'title': 'PROD of instant + instant', 'meta': [{'date': 'Tue Nov 13 16:55:03 2018', 'title': 'oneMode2netJSON'}, {'date': 'Tue Nov 13 16:55:03 2018', 'title': 'saved from Graph to netJSON'}], 'legends': {'Tlabs': {'1894': '1894', '1895': '1895', '1896': '1896', '1897': '1897', '1898': '1898', '1899': '1899', '1900': '1900', '1901': '1901', '1902': '1902', '1903': '1903', '1904': '1904', '1905': '1905', '1906': '1906', '1907': '1907', '1908': '1908', '1909': '1909', '1910': '1910', '1911': '1911', '1912': '1912', '1913': '1913', '1914': '1914', '1915': '1915', '1916': '1916', '1917': '1917', '1918': '1918', '1919': '1919', '1920': '1920', '1921': '1921', '1922': '1922', '1923': '1923', '1924': '1924', '1925': '1925', '1926': '1926', '1927': '1927', '1928': '1928', '1929': '1929', '1930': '1930', '1931': '1931', '1932': '1932', '1933': '1933', '1934': '1934', '1935': '1935', '1936': '1936', '1937': '1937', '1938': '1938', '1939': '1939', '1940': '1940', '1941': '1941', '1942': '1942', '1943': '1943', '1944': '1944', '1945': '1945', '1946': '1946', '1947': '1947', '1948': '1948', '1949': '1949', '1950': '1950', '1951': '1951', '1952': '1952', '1953': '1953', '1954': '1954', '1955': '1955', '1956': '1956', '1957': '1957', '1958': '1958', '1959': '1959', '1960': '1960', '1961': '1961', '1962': '1962', '1963': '1963', '1964': '1964', '1965': '1965', '1966': '1966', '1967': '1967', '1968': '1968', '1969': '1969', '1970': '1970', '1971': '1971', '1972': '1972', '1973': '1973', '1974': '1974', '1975': '1975', '1976': '1976', '1977': '1977', '1978': '1978', '1979': '1979', '1980': '1980', '1981': '1981', '1982': '1982', '1983': '1983', '1984': '1984', '1985': '1985', '1986': '1986', '1987': '1987', '1988': '1988', '1989': '1989', '1990': '1990', '1991': '1991', '1992': '1992', '1993': '1993', '1994': '1994', '1995': '1995', '1996': '1996', '1997': '1997', '1998': '1998', '1999': '1999', '2000': '2000', '2001': '2001', '2002': '2002', '2003': '2003', '2004': '2004', '2005': '2005', '2006': '2006', '2007': '2007', '2008': '2008', '2009': '2009', '2010': '2010', '2011': '2011', '2012': '2012', '2013': '2013', '2014': '2014', '2015': '2015', '2016': '2016', '2017': '2017', '2018': '2018'}}, 'required': {'nodes': ['id', 'mode', 'lab', 'act'], 'links': ['n1', 'n2', 'type', 'tq']}, 'dim': [70792, 93011], 'time': (1894, 2018), 'nNodes': 163803}
```
But: 
```
TCiA._info['dim']
[70792, 93011]
```
What is wrong?     
Need to count indegree and weighted indegree for TCiA     
Indegree:    
```
>>> Au = list(TCiA.nodesMode(2))
>>> Ind = [ [a-70792,TCiA._nodes[a][3]['lab'],TCiA.TQnetInDeg(a)] for a in Au ]
>>> Ind[70792]
[1, '#GRANOVET_M', [(1894, 1973, 0), (1973, 1974, 1), (1974, 1995, 0), (1995, 1996, 1), (1996, 2005, 0), (2005, 2006, 1), (2006, 2019, 0)]]
>>> Ind[70913]
[122, 'NEWMAN_M', [(1894, 2000, 0), (2000, 2001, 2), (2001, 2002, 7), (2002, 2003, 3), (2003, 2004, 8), (2004, 2005, 9), (2005, 2006, 1), (2006, 2007, 3), (2007, 2008, 1), (2008, 2010, 2), (2010, 2011, 1), (2011, 2016, 0), (2016, 2017, 2), (2017, 2019, 0)]]
>>> 
```
Something is strange, the degrees for these authors is much larger.      
Weighted indegree:      
```
>>> wInd = [ [a-70792,TCiA._nodes[a][3]['lab'],TCiA.TQnetInSum(a)] for a in Au ]
>>> wInd[70792]
[1, '#GRANOVET_M', [(1894, 1973, 0), (1973, 1974, 1), (1974, 1995, 0), (1995, 1996, 1), (1996, 2005, 0), (2005, 2006, 1), (2006, 2019, 0)]]
>>> wInd[70913]
[122, 'NEWMAN_M', [(1894, 2000, 0), (2000, 2001, 3), (2001, 2002, 11), (2002, 2003, 4), (2003, 2004, 13), (2004, 2005, 14), (2005, 2006, 1), (2006, 2007, 4), (2007, 2008, 1), (2008, 2010, 2), (2010, 2011, 1), (2011, 2016, 0), (2016, 2017, 2), (2017, 2019, 0)]]
>>> 
```
The same here :( 
```
>>> Tot = [(e[0], TQ.total(e[2])) for e in Ind ]
>>> Tot[70792]
(1, 3)
>>> Tot1 = [(e[0], TQ.total(e[2])) for e in wInd ]
>>> Tot1[70913]
(122, 58)
```

## Diagrams from TACiA for the top pairs    
Robins-Pattison    298      
Fowler-Christakis   240    
Christakis-Fowler   237    
Croft-James  215    
Croft-Krause  189    
Newman-Barabasi  147     
Pattison-Robins  146     
Dunbar-Roberts  145     

### Network creation 
Previously, we used the WAcum network as a second netfor multiplication, so did I:     
```
AWi = WAi.transpose()
net = wdir+"/WAcum.json"
WAc = N.loadNetJSON(net)
TACiA = N.TQmultiply(N.TQmultiply(AWi,Cii),WAc,True)
TACiA._info
{'simple': True, 'mode': 1, 'multirel': False, 'temporal': True, 'Network': 'testXtestXtest', 'title': 'PROD of PROD of instant + instant + cumulative', 'meta': [{'date': 'Tue Feb 18 15:18:19 2020', 'title': 'twoMode2netJSON'}, {'date': 'Tue Feb 18 15:18:20 2020', 'title': 'saved from Graph to netJSON'}], 'legends': {'Tlabs': {'1894': '1894', '1895': '1895', '1896': '1896', '1897': '1897', '1898': '1898', '1899': '1899', '1900': '1900', '1901': '1901', '1902': '1902', '1903': '1903', '1904': '1904', '1905': '1905', '1906': '1906', '1907': '1907', '1908': '1908', '1909': '1909', '1910': '1910', '1911': '1911', '1912': '1912', '1913': '1913', '1914': '1914', '1915': '1915', '1916': '1916', '1917': '1917', '1918': '1918', '1919': '1919', '1920': '1920', '1921': '1921', '1922': '1922', '1923': '1923', '1924': '1924', '1925': '1925', '1926': '1926', '1927': '1927', '1928': '1928', '1929': '1929', '1930': '1930', '1931': '1931', '1932': '1932', '1933': '1933', '1934': '1934', '1935': '1935', '1936': '1936', '1937': '1937', '1938': '1938', '1939': '1939', '1940': '1940', '1941': '1941', '1942': '1942', '1943': '1943', '1944': '1944', '1945': '1945', '1946': '1946', '1947': '1947', '1948': '1948', '1949': '1949', '1950': '1950', '1951': '1951', '1952': '1952', '1953': '1953', '1954': '1954', '1955': '1955', '1956': '1956', '1957': '1957', '1958': '1958', '1959': '1959', '1960': '1960', '1961': '1961', '1962': '1962', '1963': '1963', '1964': '1964', '1965': '1965', '1966': '1966', '1967': '1967', '1968': '1968', '1969': '1969', '1970': '1970', '1971': '1971', '1972': '1972', '1973': '1973', '1974': '1974', '1975': '1975', '1976': '1976', '1977': '1977', '1978': '1978', '1979': '1979', '1980': '1980', '1981': '1981', '1982': '1982', '1983': '1983', '1984': '1984', '1985': '1985', '1986': '1986', '1987': '1987', '1988': '1988', '1989': '1989', '1990': '1990', '1991': '1991', '1992': '1992', '1993': '1993', '1994': '1994', '1995': '1995', '1996': '1996', '1997': '1997', '1998': '1998', '1999': '1999', '2000': '2000', '2001': '2001', '2002': '2002', '2003': '2003', '2004': '2004', '2005': '2005', '2006': '2006', '2007': '2007', '2008': '2008', '2009': '2009', '2010': '2010', '2011': '2011', '2012': '2012', '2013': '2013', '2014': '2014', '2015': '2015', '2016': '2016', '2017': '2017', '2018': '2018'}}, 'required': {'nodes': ['id', 'mode', 'lab', 'act'], 'links': ['n1', 'n2', 'type', 'tq']}, 'dim': [93011, 93011], 'time': (1894, 2018), 'nNodes': 93011}
```
Checked: 
```
ai = { v[3]['lab']: k for k,v in TACiA._nodes.items() }
TACiA._links[(ai['BORGATTI_S'],ai['EVERETT_M'])][4]['tq']
```
Then I know how to create "regular" pictures, with N.TQshow, but not how we did with Python and R in February. We did not do it for two people.    

## Diagrams from TACiA 
For the first 6 or 8 from Table 1 (second or third column):     
1. joint diagram windeg TACiA, indeg TACiA, TACiA[a,a] - selfcitation     
2. joint diagram windeg TACiA'', TACiA''[a,a] - selfcitation     

Through the `ai` index (above) I found the IDs of the authors:     
NEWMAN_M   122  
GRANOVET_M  1    
BURT_R     86   
FREEMAN_L   89      
BARABASI_A   207    
WASSERMA_S   105     
WATTS_D    425     
FAUST_K    1719     
```
ai['NEWMAN_M']
```

### TACiA
TACiA net is the same  
Again, for the "regular" picture:     
Self-citation:     
```
LP = TACiA._links[(ai['NEWMAN_M'],ai['NEWMAN_M'])][4]['tq']
TQ.TqSummary(LP)
TQmax = 50; Tmin = 2000; Tmax = 2019; w = 600; h = 180
tit = 'Newman'
N.TQshow(LP,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')
```
Indegree:  
``` 
Remove loops:    
TACiA.delLoops()
Indeg = TACiA.TQnetInDeg(ai['NEWMAN_M'])
TQ.TqSummary(Indeg)
(1894, 2019, 0, 2604)
TQmax = 3000; Tmin = 1970; Tmax = 2019; w = 600; h = 180
N.TQshow(Indeg,cdir,TQmax,Tmin,Tmax,w,h,'Neman M',fill='blue')
```
Weighted indegree
```
wIndeg = TACiA.TQnetInSum(ai['NEWMAN_M'])
TQ.TqSummary(wIndeg)
(1894, 2019, 0, 6104)
TQmax = 6500; Tmin = 1970; Tmax = 2019; w = 600; h = 180
N.TQshow(wIndeg,cdir,TQmax,Tmin,Tmax,w,h,'Neman M',fill='blue')
```
The question is: should they sum up to the values of CiA indegree and weighted indegree in Table 1? I think they do not sum up to that measures. 
  
If we want to use Python and R for pictures, then     
Self-citation - should be smth like this?: 
```
LP = [ [a,TACiA._nodes[a][3]['lab'],TACiA.getLink((a,a),'tq')] for a in A ]
``` 
But I have error: 
```
Traceback (most recent call last):
  File "<pyshell#111>", line 1, in <module>
    Dt2 = [ [a,TACiA._nodes[a][3]['lab'],TACiA.getLink((a,a),'tq')] for a in A ]
  File "<pyshell#111>", line 1, in <listcomp>
    Dt2 = [ [a,TACiA._nodes[a][3]['lab'],TACiA.getLink((a,a),'tq')] for a in A ]
  File "C:/Nets\Nets.py", line 209, in getLink
    return self._links[e][4].get(key,null)
KeyError: (2, 2)
```
Indegree
```
InDeg = [ [TACiA._nodes[a][3]['lab'],TACiA.TQnetInDeg(a)] for a in A ]
```
Weighted Indegree: 
```
wInDeg = [ [TACiA._nodes[a][3]['lab'],TACiA.TQnetInSum(a)] for a in A ]
```