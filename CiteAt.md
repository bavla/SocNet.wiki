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
TCiA = CiI * WAc      
Vlado made the right code:     

Python - `start.py` [Link](https://github.com/bavla/SocNet/wiki/HowTo)
```
edir = "C:/Mail.Ru Cloud/ANR HSE/ANR Projects/SNA Vlado Batagelj/Final/Temporal analysis/ACiA_authors citation"
net = edir+"/CiteIns.json"
CiI = N.loadNetsJSON(net)
net = edir+"/CiteCum.json"
CiC = N.loadNetsJSON(net)
net = edir+"/WAins.json"
WAi = N.loadNetsJSON(net)
net = edir+"/WAcum.json"
WAc = N.loadNetsJSON(net)
CiI.Info()
CiC.Info()
WAi.Info()
WAc.Info()
```
change Granovetter's label
```
WAi._nodes[70793][3]['lab']
WAi._nodes[70793][3]['lab'] = 'GRANOVET_M'
WAc._nodes[70793][3]['lab']
WAc._nodes[70793][3]['lab'] = 'GRANOVET_M'
```
TCiA network: 
```
CiI2 = CiI.one2twoMode()
TCiA = N.TQmultiply(CiI2,WAc,oneMode=False)
TCiA.Info()
```
Indegree and weighted indegree: 
```
Au = list(TCiA.nodesMode(2))
Ind = [ [a-70792,TCiA._nodes[a][3]['lab'],TQ.cutGT(TCiA.TQnetInDeg(a),0),TQ.cutGT(TCiA.TQnetInSum(a),0)] for a in Au ]
ai = { e[1]:e[0]-1 for e in Ind }
# TEST
# Ind[ai['#GRANOVET_M']]
# Ind[ai['NEWMAN_M']]
# TQ.total(Ind[ai['NEWMAN_M']][2])
# TQ.total(Ind[ai['NEWMAN_M']][3])
```
TCiAn (normalized) network: 
```
CiI2n = CiI2.TQnormal()
CiI2n.Info()
WAcN = WAc.TQnormal()
WAcN.Info()
TCiAn = N.TQmultiply(CiI2n,WAcN,oneMode=False)
TCiAn.Info()
```
Weighted indegree: 
```
Jnd = [ [a-70792,TCiAn._nodes[a][3]['lab'],TQ.cutGT(TCiAn.TQnetInSum(a),0)] for a in Au ]
# TEST
# TQ.total(Jnd[ai['NEWMAN_M']][2])
# TQ.total(Jnd[ai['GRANOVET_M']][2])
```
Obtaining the values for the authors that we need: 
```
L = ["NEWMAN_M","GRANOVET_M","BURT_R","FREEMAN_L","BARABASI_A",
     "WASSERMA_S","WATTS_D","FAUST_K"]
S = [ ai[a] for a in L ]
R = [ [ Ind[i][1], Ind[i][2], Ind[i][3], Jnd[i][2] ] for i in S ]
R[0]
R[7]
```
To save the results in Python to JSON
```
import json
Rjs = json.dumps(R)
json = open("TCiA.json","w")
json.write(Rjs)
json.close()
```
To read the results in R
```
> wdir="C:/Users/batagelj/work/Python/WoS/SocNet/2020/time"
> setwd(wdir)
> library(jsonlite)
> jsonR <- paste(wdir,"/","TCiA.json",sep="")
> R <- fromJSON(jsonR,flatten=TRUE)
> R[[1]][[1]]
> R[[1]][[2]]
> R[[1]][[3]]
> R[[1]][[4]]
> R[[8]][[1]]
> source("https://raw.githubusercontent.com/bavla/Nets/master/source/hist.R")
```
To draw the pictures
```
> N <- R[[1]][[1]]
> TQ1 <- list(N,R[[1]][[2]])
> TQ2 <- list(N,R[[1]][[3]])
> TQ3 <- list(N,R[[1]][[4]])
> siHist(TQ3,2000,2018,cex.lab=1.5)
> coHist(TQ1,TQ2,2000,2018,cex.lab=1.5,lab="Newman M")
```
Drawing histograms:
```
L <- c("Newman M","Granovetter M","Burt R","Freeman L","Barabasi A",
     "Wasserman S","Watts D","Faust K") 
i <- 2; first <- 1973
TQ1 <- list(L[i],R[[i]][[2]]); TQ2 <- list(L[i],R[[i]][[3]])
TQ3 <- list(L[i],R[[i]][[4]]); # first <- R[[i]][[2]][1,1]
siHist(TQ3,first,2018,cex.lab=1.5,lab=L[i],cex.names=0.5)
coHist(TQ1,TQ2,first,2018,cex.lab=1.5,lab=L[i],cex.names=0.5)
Changing the value of i in 1:8 we get different authors.
```
To save histograms on the PDF file:
```
ena <- paste(R[[i]][[1]],"a.pdf",sep="")
dva <- paste(R[[i]][[1]],"b.pdf",sep="")
siHist(TQ3,first,2018,cex.lab=1.5,lab=L[i],PDF=ena,cex.names=0.5)
coHist(TQ1,TQ2,first,2018,cex.lab=1.5,lab=L[i],PDF=dva,cex.names=0.5)
```
Save all histograms to PDF files:
```
first <- 1973
for(i in 1:8){
  TQ1 <- list(L[i],R[[i]][[2]]); TQ2 <- list(L[i],R[[i]][[3]])
  TQ3 <- list(L[i],R[[i]][[4]]); # first <- R[[i]][[2]][1,1]
  ena <- paste(R[[i]][[1]],"a.pdf",sep="")
  dva <- paste(R[[i]][[1]],"b.pdf",sep="")
  siHist(TQ3,first,2018,cex.lab=1.5,lab=L[i],PDF=ena,cex.names=0.5)
  coHist(TQ1,TQ2,first,2018,cex.lab=1.5,lab=L[i],PDF=dva,cex.names=0.5)
}
```
I made a modification to the plot, so that the y scale remains of the same size for all the figures: 
```
siHist(TQ3,first,2018,cex.lab=1.5,lab=L[i],PDF=ena,cex.names=0.5, ylim = c (0,160))
coHist(TQ1,TQ2,first,2018,cex.lab=1.5,lab=L[i],PDF=dva,cex.names=0.5, ylim = c (0,2000))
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
TACiA = N.TQmultiply(N.TQmultiply(AWi,Cii),WAc,True)
A = list(TACiA.nodes())
LP = [ [a,TACiA._nodes[a][3]['lab'],TACiA.getLink((a,a),'tq')] for a in A ]
``` 
```
Indegree
```
InDeg = [ [TACiA._nodes[a][3]['lab'],TACiA.TQnetInDeg(a)] for a in A ]
```
Weighted Indegree: 
```
wInDeg = [ [TACiA._nodes[a][3]['lab'],TACiA.TQnetInSum(a)] for a in A ]
```