# Adding time to WJ network

## Done in November 2019 
Open Python (3.6 or 3.7) - IDLE file.  
'Start.py' -- open, change directories.    
```
Python 3.7.0 (v3.7.0:1bf9cc5093, Jun 27 2018, 04:59:51) [MSC v.1914 64 bit (AMD64)] on win32
Type "copyright", "credits" or "license()" for more information.
>>> 
 RESTART: C:\Mail.Ru Cloud\ANR HSE\ANR Projects\SNA Vlado Batagelj\Final\Temporal analysis\start.py 
>>> net = wdir+"/WJins.json"
>>> net
'C:/Mail.Ru Cloud/ANR HSE/ANR Projects/SNA Vlado Batagelj/Final/Temporal analysis/WJ/WJins.json'
>>> 
```
1) Number of SNA papers published in journal j (each journal) = Journal's indegree
```
WJi = N.loadNetJSON(net)
J = list(WJi.nodesMode(2))
wInDeg = [ [WJi._nodes[a][3]['lab'],WJi.TQnetInSum(a)] for a in J ]
>>> wInDeg[50]
	     
['#SOC NETWORKS', [(1894, 1978, 0), (1978, 1979, 8), (1979, 1980, 17), (1980, 1981, 19), (1981, 1982, 16), (1982, 1983, 25), (1983, 1984, 24), (1984, 1986, 15), (1986, 1987, 18), (1987, 1988, 21), (1988, 1989, 19), (1989, 1990, 16), (1990, 1991, 21), (1991, 1992, 18), (1992, 1993, 17), (1993, 1994, 20), (1994, 1995, 16), (1995, 1996, 18), (1996, 1997, 20), (1997, 1998, 23), (1998, 1999, 21), (1999, 2001, 20), (2001, 2002, 15), (2002, 2003, 23), (2003, 2004, 18), (2004, 2005, 23), (2005, 2006, 24), (2006, 2007, 28), (2007, 2008, 45), (2008, 2009, 29), (2009, 2010, 27), (2010, 2012, 32), (2012, 2013, 64), (2013, 2014, 60), (2014, 2015, 40), (2015, 2016, 56), (2016, 2017, 66), (2017, 2018, 57), (2018, 2019, 68)]]
>>> 

```
2) Number of SNA papers per year:
```
S = []     
for e in WJi.links(): S = TQ.sum(S,WJi.getLink(e,'tq'))
>>> S	     
[(1901, 1902, 1), (1946, 1947, 1), (1948, 1949, 1), (1951, 1952, 1), (1953, 1954, 2), (1954, 1955, 3), (1956, 1957, 1), (1959, 1960, 1), (1960, 1961, 2), (1962, 1963, 1), (1964, 1967, 1), (1967, 1968, 2), (1968, 1969, 1), (1969, 1970, 2), (1970, 1971, 25), (1971, 1972, 7), (1972, 1973, 5), (1973, 1974, 11), (1974, 1975, 12), (1975, 1976, 17), (1976, 1977, 23), (1977, 1979, 34), (1979, 1980, 40), (1980, 1981, 54), (1981, 1982, 61), (1982, 1983, 65), (1983, 1984, 83), (1984, 1985, 76), (1985, 1986, 92), (1986, 1987, 69), (1987, 1988, 80), (1988, 1989, 79), (1989, 1990, 70), (1990, 1991, 90), (1991, 1992, 149), (1992, 1993, 197), (1993, 1994, 221), (1994, 1995, 250), (1995, 1996, 254), (1996, 1997, 330), (1997, 1998, 326), (1998, 1999, 348), (1999, 2000, 381), (2000, 2001, 384), (2001, 2002, 446), (2002, 2003, 471), (2003, 2004, 571), (2004, 2005, 609), (2005, 2006, 704), (2006, 2007, 917), (2007, 2008, 1348), (2008, 2009, 1748), (2009, 2010, 2297), (2010, 2011, 2987), (2011, 2012, 3701), (2012, 2013, 4151), (2013, 2014, 5027), (2014, 2015, 5976), (2015, 2016, 7743), (2016, 2017, 8290), (2017, 2018, 8262), (2018, 2019, 2604)]
>>> 
```
Proportion of 1 and 2 (indegree of each journal to papers per year)
```
P = TQ.proportion(wInDeg,S)

Traceback (most recent call last):
  File "<pyshell#99>", line 1, in <module>
    P = TQ.proportion(wInDeg,S)
  File "C:/Nets\TQ.py", line 251, in proportion
    (sa,fa,va) = TQ.get(A); (sb,fb,vb) = TQ.get(B)
ValueError: not enough values to unpack (expected 3, got 2)
```

## Done before 
These commands are stored in the file MakeTimeWJ.py.    
(!) We use WJsr file - the number of journals was shrunk, but number of works was not. 
Be sure that file is saved without BOM, and does not have [] (replace them).     
```
>>> 
RESTART: C:/Mail.Ru Cloud/ANR HSE/ANR Projects/SNA Vlado Batagelj/Final/Temporal analysis/WJ/MakeTimeWJ.py 
started:  Mon Nov  5 18:56:26 2018 

converted to cumulative TN:  Mon Nov  5 18:57:02 2018 
time used:  0:00:36.175152

converted to instantaneous TN:  Mon Nov  5 18:57:21 2018 
time used:  0:00:18.627443
>>> 
```

## Analysis
```
RESTART: C:\Mail.Ru Cloud\ANR HSE\ANR Projects\SNA Vlado Batagelj\Final\Temporal analysis\start.py 
>>> net = wdir+"/WJins.json"
>>> net
'C:/Mail.Ru Cloud/ANR HSE/ANR Projects/SNA Vlado Batagelj/Final/Temporal analysis/WJ/WJins.json'
>>> WJi = N.loadNetJSON(net)
>>> J = list(WJi.nodesMode(2))
>>> wInDeg = [ [WJi._nodes[a][3]['lab'],WJi.TQnetInSum(a)] for a in J ]
>>> Tot = [ TQ.height(e[1]) for e in wInDeg ]
>>> wInDeg = [ [a,WJi._nodes[a][3]['lab'],WJi.TQnetInSum(a)] for a in J ]
>>> wInDeg[1]
[70794, '#SOC SCI MED', [(1894, 1976, 0), (1976, 1977, 1), (1977, 1982, 0), (1982, 1983, 1), (1983, 1985, 2), (1985, 1986, 1), (1986, 1987, 0), (1987, 1988, 1), (1988, 1989, 2), (1989, 1990, 0), (1990, 1991, 1), (1991, 1992, 7), (1992, 1993, 5), (1993, 1995, 6), (1995, 1996, 4), (1996, 1998, 10), (1998, 1999, 8), (1999, 2000, 6), (2000, 2001, 5), (2001, 2002, 10), (2002, 2003, 4), (2003, 2004, 8), (2004, 2006, 10), (2006, 2007, 25), (2007, 2008, 17), (2008, 2009, 15), (2009, 2010, 18), (2010, 2011, 16), (2011, 2012, 19), (2012, 2013, 21), (2013, 2014, 12), (2014, 2015, 16), (2015, 2016, 40), (2016, 2017, 28), (2017, 2018, 21), (2018, 2019, 7)]]
>>> Tot = [(e[0], TQ.height(e[2])) for e in wInDeg ]
>>> Tot[1]
(70794, 40)
>>> def takeSecond(elem): return elem[1]

>>> takeSecond(Tot[1])
40
>>> Tot.sort(key=takeSecond, reverse=True)
>>> Tot[1:10]
[(72490, 174), (74131, 118), (74231, 110), (74289, 90), (74433, 81), (71724, 77), (74206, 76), (74198, 73), (70843, 68)]

>>> def picture(i,c="red"):
    tq = wInDeg[i][2]; tit = wInDeg[i][1]
    N.TQshow(tq,cdir,TQmax,Tmin,Tmax,w,h,tit,fill=c)
>>> TQmax = 175; Tmin = 1970; Tmax = 2019; w = 800; h = 500
>>> picture(72490-70793,c="green")
>>> ji = { WJi._nodes[a][3]['lab']:i for i,a in enumerate (J)}
>>> ji['#SOC NETWORKS']
50
>>> picture(50,c="blue")
>>> picture(ji['#SOC NETWORKS'],c="blue")
>>> picture(74131-70793,c="blue")
>>> picture(ji['NATURE'],c="red")
>>> picture(ji['SCIENCE'],c="red")
>>> picture(ji['PHYSICA A'],c="red")
>>> picture(ji['#PHYS REV E'],c="red")
>>> picture(ji['#AM J SOCIOL'],c="red")
KeyError: 'ANIM BEHAV'
>>> picture(ji['#ANIM BEHAV'],c="red")
>>> 
```
## WJ proportion
sum indegree    
L - how many papers in J in each y     
binarize - this j was active in this y   
Y - how many j were used in each y    
Av - single paper in single j    

max value, mult 100      
Lm - max n (largest) of papers on SN published in a single j per j    
operation - maxmin, then return back to combinatorial   

Code    
```
RESTART: C:\Mail.Ru Cloud\ANR HSE\ANR Projects\SNA Vlado Batagelj\Final\Temporal analysis\start.py 
>>> net = wdir+"/WJins.json"
>>> WJi = N.loadNetJSON(net)
>>> J = list(WJi.nodesMode(2))
>>> J[0]
70793
```
Indegree
```
>>> S = []
>>> for e in WJi.links(): S = TQ.sum(S,WJi.getLink(e,'tq'))
>>> S
>>> TQ.TqSummary(S)
(1901, 2019, 1, 8290)
>>> TQmax = 8300; Tmin = 1900; Tmax = 2019; w = 600; h = 180
>>> tit = 'Works on SN per year'
>>> N.TQshow(S,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')
```
test
```
>>> WJi.TQnetInSum(70793)
[(1894, 2002, 0), (2002, 2003, 1), (2003, 2013, 0), (2013, 2018, 1), (2018, 2019, 0)]
>>> L = [ WJi.TQnetInSum(j) for j in J]
>>> L[0]
[(1894, 2002, 0), (2002, 2003, 1), (2003, 2013, 0), (2013, 2018, 1), (2018, 2019, 0)]
```
L how naby papers in J in each y, and Lb - binarized  
```
>>> L = [ [j-70793,WJi._nodes[j][3]['lab'], WJi.TQnetInSum(j)] for j in J] # with number of node   
>>> L[0]
>>> Lb = [ TQ.binary(t[2]) for t in L ] # binarize, delete the years when the j was not active 
```
Y - number of journals per year 
```
>>> Y = []
>>> for t in Lb: Y = TQ.sum(Y,t)	  
>>> Y
>>> TQ.TqSummary(Y)  
(1901, 2019, 1, 3171)
>>> tit = 'Journals per year'
>>> N.TQshow(Y,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')
```
Average (not used)
```
>>> Av = TQ.proportion(S,Y)	  
>>> Av
>>> TQ.TqSummary(Av)
(1901, 2019, 1.0, 2.8308858360966367)
>>> TQmax = 3; Tmin = 1900; Tmax = 2019; w = 600; h = 180
>>> tit = 'Average number of papers on SN per journal'
>>> N.TQshow(Av,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')
```
Maximum 
```
>>> TQ.maxmin() # switch the mode 
>>> TQ.report()
semiring =  maxmin
add   =  max
mult  =  min
sZero =  -inf
sOne  =  inf
sN    =  []
sE    =  [(1, inf, inf)]
rPF   =  2 
```
Max number of papers published on SN per year 
```
>>> n = len(J)
>>> Lm = []
>>> for t in range(n): Lm = TQ.sum(Lm,L[t][2])
>>> Lm
```
Return to combinatorial 
```
>>> TQ.combinatorial()  
>>> TQ.report()
semiring =  combinatorial
add   =  add
mult  =  mul
sZero =  0
sOne  =  1
sN    =  []
sE    =  [(1, inf, 1)]
rPF   =  2 
```
Normalize Lm 
```
>>> Lmn = TQ.prodConst(Lm,0.01)	  
>>> Lmn
>>> Lmn = TQ.cutGT(Lmn,0) # cut zeros   
>>> Lmn
```
Proportion (main result) 
```
>>> LP = [ TQ.proportion(L[t][2],Lmn) for t in range(n)]	  
>>> LP[0]
```
Picture
```
>>> ji = { WJi._nodes[j][3]['lab']:i for i,j in enumerate (J)}
>>> ji['SOC NETWORKS']
50
>>> LP[50]
>>> TQ.TqSummary(LP[50])	  
(1901, 2019, 0.0, 100.0)
>>> TQmax = 100; Tmin = 1970; Tmax = 2019; w = 600; h = 180
>>> def picture(i,c="red"):
    tq = LP[i]; tit = L[i][1]
    N.TQshow(tq,cdir,TQmax,Tmin,Tmax,w,h,tit,fill=c)

>>> picture(ji['#SOC NETWORKS'],c="blue")  
>>> picture(ji['#SOC NETWORKS'],c="blue")  
>>> picture(ji['#CONNECTIONS'],c="blue")	  
>>> picture(ji['#SOC NETW ANAL MIN'],c="blue") 
>>> picture(ji['#NETW SCI'],c="blue")
>>> picture(ji['#J COMPLEX NETWORK'],c="blue")
>>> picture(ji['#AM J SOCIOL'],c="blue")       
>>> picture(ji['#AM SOCIOL REV'],c="blue")	       
>>> TQmax = 100; Tmin = 1960; Tmax = 2019; w = 600; h = 180	       
>>> picture(ji['#AM SOCIOL REV'],c="blue")       
>>> picture(ji['#AM J SOCIOL'],c="blue")       
>>> picture(ji['#SOC FORCES'],c="blue")       
>>> picture(ji['#J PERS SOC PSYCHOL'],c="blue")
>>> picture(ji['ACAD MANAGE J'],c="blue")	       
>>> picture(ji['SCIENTOMETRICS'],c="blue")	       
>>> TQmax = 100; Tmin = 1970; Tmax = 2019; w = 600; h = 180	       
>>> picture(ji['PHYSICA A'],c="blue")       
>>> picture(ji['#PHYS REV E'],c="blue")       
>>> picture(ji['#LECT NOTES COMPUT SC'],c="blue")	       
>>> picture(ji['#COMPUT HUM BEHAV'],c="blue")
>>> picture(ji['#LECT NOTES ARTIF INT'],c="blue")	       
>>> picture(ji['PLOS ONE'],c="blue")       
>>> picture(ji['NATURE'],c="blue")	       
>>> picture(ji['SCIENCE'],c="blue")	       
>>> TQmax = 100; Tmin = 1960; Tmax = 2019; w = 600; h = 180	       
>>> picture(ji['SCIENCE'],c="blue")	       
>>> picture(ji['NATURE'],c="blue")       
>>> picture(ji['PLOS ONE'],c="blue")	       
>>> picture(ji['#P NATL ACAD SCI USA'],c="blue")	       
>>> picture(ji['#ANIM BEHAV'],c="blue")	       
>>> picture(ji['#SOC SCI MED'],c="blue")
>>> picture(ji['#JAMA-J AM MED ASSOC'],c="blue")       
>>> picture(ji['LANCET'],c="blue")
>>> picture(ji['#BRIT MED J'],c="blue")   
>>> picture(ji['#COMMUN ACM'],c="blue")       
>>> picture(ji['GERONTOLOGIST'],c="blue")
>>> picture(ji['#AM J PSYCHIAT'],c="blue")	       
>>> picture(ji['#BRIT J PSYCHIAT'],c="blue")	       
>>> picture(ji['#STRATEGIC MANAGE J'],c="blue")	       
>>> picture(ji['#MANAGE SCI'],c="blue")
>>> picture(ji['J BUS RES'],c="blue")
>>> picture(ji['#ACAD MANAGE REV'],c="blue")	       
>>> picture(ji['#J CONSULT CLIN PSYCH'],c="blue")       
>>> picture(ji['#ORGAN SCI'],c="blue")	       
>>> picture(ji['#AM J EPIDEMIOL'],c="blue")
>>> picture(ji['ADDICTION'],c="blue")	       
>>> picture(ji['PSYCHOL BULL'],c="blue")	       
>>> picture(ji['#INFORM SCI'],c="blue")
>>> picture(ji['J MARKETING'],c="blue")
>>> picture(ji['#HARVARD BUS REV'],c="blue")	       
>>> picture(ji['#MIS QUART'],c="blue")	       
>>> picture(ji['ADDICTION'],c="blue")
```
Make height = 105 

# Number of articles in journals 
```
>>> 
 RESTART: C:\Mail.Ru Cloud\ANR HSE\ANR Projects\SNA Vlado Batagelj\Final\Temporal analysis\start.py 
>>> net = ddir+"/WJins.json"
>>> net
'C:/Mail.Ru Cloud/ANR HSE/ANR Projects/SNA Vlado Batagelj/Final/Temporal analysis/Cite/WJins.json'
>>> WJi = N.loadNetJSON(net)
Traceback (most recent call last):
  File "C:/Nets\Nets.py", line 653, in loadNetJSON
    try: js = open(file,'r',encoding=encoding)
FileNotFoundError: [Errno 2] No such file or directory: 'C:/Mail.Ru Cloud/ANR HSE/ANR Projects/SNA Vlado Batagelj/Final/Temporal analysis/Cite/WJins.json'
Nets.Network.NetworkError: Problems with Pajek file C:/Mail.Ru Cloud/ANR HSE/ANR Projects/SNA Vlado Batagelj/Final/Temporal analysis/Cite/WJins.json
>>> ddir = "C:/Mail.Ru Cloud/ANR HSE/ANR Projects/SNA Vlado Batagelj/Final/Temporal analysis/WJ"
>>> net = ddir+"/WJins.json"
>>> WJi = N.loadNetJSON(net)
>>> J = list(WJi.nodesMode(2))
>>> wInDeg = [ [WJi._nodes[a][3]['lab'],WJi.TQnetInSum(a)] for a in J ]
>>> ji = { WJi._nodes[a][3]['lab']:i for i,a in enumerate (J)}
>>> ji['#SOC NETWORKS']
50
>>> def picture(i,c="red"):
    tq = wInDeg[i][2]; tit = wInDeg[i][1]
    N.TQshow(tq,cdir,TQmax,Tmin,Tmax,w,h,tit,fill=c)  
>>> TQmax = 175; Tmin = 1970; Tmax = 2019; w = 800; h = 500
>>> wInDeg = [ [a,WJi._nodes[a][3]['lab'],WJi.TQnetInSum(a)] for a in J ]
>>> picture(ji['#SOC NETWORKS'],c="blue")
>>> picture(ji['#LECT NOTES COMPUT SC'],c="blue")
>>> TQmax = 300; Tmin = 1970; Tmax = 2019; w = 800; h = 500
>>> picture(ji['#LECT NOTES COMPUT SC'],c="blue")
>>> TQmax = 500; Tmin = 1970; Tmax = 2019; w = 800; h = 500
>>> picture(ji['#LECT NOTES COMPUT SC'],c="blue")
>>> picture(ji['#COMPUT HUM BEHAV'],c="blue")
>>> picture(ji['PLOS ONE'],c="blue")
>>> picture(ji['#LECT NOTES ARTIF INT'],c="blue")
>>> picture(ji['PHYSICA A'],c="blue")
>>> picture(ji['#SOC SCI MED'],c="blue")
>>> 
```





