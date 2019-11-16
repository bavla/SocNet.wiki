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
J = list(WJi.nodesMode(2)) #mode 1 - works, 2 - journals 
wInDeg = [ [WJi._nodes[a][3]['lab'],WJi.TQnetInSum(a)] for a in J ] # labels + 1s for each weight temporal indegree 
>>> wInDeg[50] #element N50 (Soc Networks) 
	     
['#SOC NETWORKS', [(1894, 1978, 0), (1978, 1979, 8), (1979, 1980, 17), (1980, 1981, 19), (1981, 1982, 16), (1982, 1983, 25), (1983, 1984, 24), (1984, 1986, 15), (1986, 1987, 18), (1987, 1988, 21), (1988, 1989, 19), (1989, 1990, 16), (1990, 1991, 21), (1991, 1992, 18), (1992, 1993, 17), (1993, 1994, 20), (1994, 1995, 16), (1995, 1996, 18), (1996, 1997, 20), (1997, 1998, 23), (1998, 1999, 21), (1999, 2001, 20), (2001, 2002, 15), (2002, 2003, 23), (2003, 2004, 18), (2004, 2005, 23), (2005, 2006, 24), (2006, 2007, 28), (2007, 2008, 45), (2008, 2009, 29), (2009, 2010, 27), (2010, 2012, 32), (2012, 2013, 64), (2013, 2014, 60), (2014, 2015, 40), (2015, 2016, 56), (2016, 2017, 66), (2017, 2018, 57), (2018, 2019, 68)]]
>>> 
```
That was correct. 

2) Number of SNA papers per year:
```
S = []     
for e in WJi.links(): S = TQ.sum(S,WJi.getLink(e,'tq')) #go over the links and add them 
>>> S	     
[(1901, 1902, 1), (1946, 1947, 1), (1948, 1949, 1), (1951, 1952, 1), (1953, 1954, 2), (1954, 1955, 3), (1956, 1957, 1), (1959, 1960, 1), (1960, 1961, 2), (1962, 1963, 1), (1964, 1967, 1), (1967, 1968, 2), (1968, 1969, 1), (1969, 1970, 2), (1970, 1971, 25), (1971, 1972, 7), (1972, 1973, 5), (1973, 1974, 11), (1974, 1975, 12), (1975, 1976, 17), (1976, 1977, 23), (1977, 1979, 34), (1979, 1980, 40), (1980, 1981, 54), (1981, 1982, 61), (1982, 1983, 65), (1983, 1984, 83), (1984, 1985, 76), (1985, 1986, 92), (1986, 1987, 69), (1987, 1988, 80), (1988, 1989, 79), (1989, 1990, 70), (1990, 1991, 90), (1991, 1992, 149), (1992, 1993, 197), (1993, 1994, 221), (1994, 1995, 250), (1995, 1996, 254), (1996, 1997, 330), (1997, 1998, 326), (1998, 1999, 348), (1999, 2000, 381), (2000, 2001, 384), (2001, 2002, 446), (2002, 2003, 471), (2003, 2004, 571), (2004, 2005, 609), (2005, 2006, 704), (2006, 2007, 917), (2007, 2008, 1348), (2008, 2009, 1748), (2009, 2010, 2297), (2010, 2011, 2987), (2011, 2012, 3701), (2012, 2013, 4151), (2013, 2014, 5027), (2014, 2015, 5976), (2015, 2016, 7743), (2016, 2017, 8290), (2017, 2018, 8262), (2018, 2019, 2604)]
>>> 
```
That was also correct, but it is possible also do it in another way, to count the sums of indegrees. 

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
Did not work as we had labels, and also we had 0s and divided them to no values.     

We look at the structure of the nodes description and cut 0s: 
```
WJi._nodes[50]
[{}, {}, {70833: [39]}, {'mode': 1, 'lab': 'KAUTZ_H(1997)40:63', 'act': [[1997, 2019, 1]]}]
wInDeg[50][1] # we take onle the second (in Python we start with 0) part of the description)
TQ.standard(wInDeg[50][1]) # did not work 
>>> TQ.cutGT(wInDeg[50][1],0) # worked. we show that we take the 2nd part, and that we cut 0s.
[(1978, 1979, 8), (1979, 1980, 17), (1980, 1981, 19), (1981, 1982, 16), (1982, 1983, 25), (1983, 1984, 24), (1984, 1986, 15), (1986, 1987, 18), (1987, 1988, 21), (1988, 1989, 19), (1989, 1990, 16), (1990, 1991, 21), (1991, 1992, 18), (1992, 1993, 17), (1993, 1994, 20), (1994, 1995, 16), (1995, 1996, 18), (1996, 1997, 20), (1997, 1998, 23), (1998, 1999, 21), (1999, 2001, 20), (2001, 2002, 15), (2002, 2003, 23), (2003, 2004, 18), (2004, 2005, 23), (2005, 2006, 24), (2006, 2007, 28), (2007, 2008, 45), (2008, 2009, 29), (2009, 2010, 27), (2010, 2012, 32), (2012, 2013, 64), (2013, 2014, 60), (2014, 2015, 40), (2015, 2016, 56), (2016, 2017, 66), (2017, 2018, 57), (2018, 2019, 68)]
```
Then we incert it to count the proportion: 
```
P = TQ.proportion(TQ.cutGT(wInDeg[50][1],0),S)
>>> P
[(1978, 1979, 0.23529411764705882), (1979, 1980, 0.425), (1980, 1981, 0.35185185185185186), (1981, 1982, 0.26229508196721313), (1982, 1983, 0.38461538461538464), (1983, 1984, 0.2891566265060241), (1984, 1985, 0.19736842105263158), (1985, 1986, 0.16304347826086957), (1986, 1987, 0.2608695652173913), (1987, 1988, 0.2625), (1988, 1989, 0.24050632911392406), (1989, 1990, 0.22857142857142856), (1990, 1991, 0.23333333333333334), (1991, 1992, 0.12080536912751678), (1992, 1993, 0.08629441624365482), (1993, 1994, 0.09049773755656108), (1994, 1995, 0.064), (1995, 1996, 0.07086614173228346), (1996, 1997, 0.06060606060606061), (1997, 1998, 0.0705521472392638), (1998, 1999, 0.0603448275862069), (1999, 2000, 0.05249343832020997), (2000, 2001, 0.052083333333333336), (2001, 2002, 0.033632286995515695), (2002, 2003, 0.04883227176220807), (2003, 2004, 0.03152364273204904), (2004, 2005, 0.03776683087027915), (2005, 2006, 0.03409090909090909), (2006, 2007, 0.030534351145038167), (2007, 2008, 0.03338278931750742), (2008, 2009, 0.016590389016018305), (2009, 2010, 0.011754462342185459), (2010, 2011, 0.010713090056913292), (2011, 2012, 0.008646311807619562), (2012, 2013, 0.015417971573114912), (2013, 2014, 0.011935548040580864), (2014, 2015, 0.006693440428380187), (2015, 2016, 0.007232338886736407), (2016, 2017, 0.007961399276236429), (2017, 2018, 0.006899055918663762), (2018, 2019, 0.026113671274961597)]
```
We also multiplied to 1000 and round the values: 
```
>>> P1 = [(f,l,round(1000*v)) for (f,l,v) in P]  
>>> P1  
[(1978, 1979, 235), (1979, 1980, 425), (1980, 1981, 352), (1981, 1982, 262), (1982, 1983, 385), (1983, 1984, 289), (1984, 1985, 197), (1985, 1986, 163), (1986, 1987, 261), (1987, 1988, 262), (1988, 1989, 241), (1989, 1990, 229), (1990, 1991, 233), (1991, 1992, 121), (1992, 1993, 86), (1993, 1994, 90), (1994, 1995, 64), (1995, 1996, 71), (1996, 1997, 61), (1997, 1998, 71), (1998, 1999, 60), (1999, 2000, 52), (2000, 2001, 52), (2001, 2002, 34), (2002, 2003, 49), (2003, 2004, 32), (2004, 2005, 38), (2005, 2006, 34), (2006, 2007, 31), (2007, 2008, 33), (2008, 2009, 17), (2009, 2010, 12), (2010, 2011, 11), (2011, 2012, 9), (2012, 2013, 15), (2013, 2014, 12), (2014, 2015, 7), (2015, 2016, 7), (2016, 2017, 8), (2017, 2018, 7), (2018, 2019, 26)]
```
Then we produce Index: (to be able to call for the values for some journals) 
```
Ind = { d[0]:K for K, d in enumerate (wInDeg)}
>>> Ind['#SOC NETWORKS']	  
50

>>> I = Ind['#LECT NOTES COMPUT SC']
>>> I	  
576
>>> wInDeg[I]  
['#LECT NOTES COMPUT SC', [(1894, 1996, 0), (1996, 1997, 1), (1997, 1999, 0), (1999, 2000, 4), (2000, 2001, 2), (2001, 2002, 1), (2002, 2003, 10), (2003, 2004, 7), (2004, 2005, 20), (2005, 2006, 31), (2006, 2007, 39), (2007, 2008, 79), (2008, 2009, 97), (2009, 2010, 155), (2010, 2011, 204), (2011, 2012, 233), (2012, 2013, 76), (2013, 2014, 108), (2014, 2015, 281), (2015, 2016, 287), (2016, 2017, 314), (2017, 2018, 59), (2018, 2019, 1)]]
>>> 
```
Then count the values: (later we will not need it, we have another procedure)
```
PLN = TQ.proportion(TQ.cutGT(wInDeg[Ind['#LECT NOTES COMPUT SC']][1],0),S)
PLN1 = [(f,l,round(1000*v)) for (f,l,v) in PLN]
```
We can make it more efficient and include these procedures into function: 
```
>>> def Jprop (j):
	  i = Ind[j]
	  P = TQ.proportion(TQ.cutGT(wInDeg[i][1],0),S)
	  return [(f,l,round(1000*v)) for (f,l,v) in P]
```
It is done. Some tests:
```
>>> Jprop('#LECT NOTES COMPUT SC')
	  
[(1996, 1997, 3), (1999, 2000, 10), (2000, 2001, 5), (2001, 2002, 2), (2002, 2003, 21), (2003, 2004, 12), (2004, 2005, 33), (2005, 2006, 44), (2006, 2007, 43), (2007, 2008, 59), (2008, 2009, 55), (2009, 2010, 67), (2010, 2011, 68), (2011, 2012, 63), (2012, 2013, 18), (2013, 2014, 21), (2014, 2015, 47), (2015, 2016, 37), (2016, 2017, 38), (2017, 2018, 7), (2018, 2019, 0)]
>>> Jprop('PLOS ONE')
	  
[(2008, 2009, 2), (2009, 2010, 3), (2010, 2011, 5), (2011, 2012, 14), (2012, 2013, 16), (2013, 2014, 16), (2014, 2015, 18), (2015, 2016, 15), (2016, 2017, 12), (2017, 2018, 10), (2018, 2019, 14)]
```
Then we can make a picture. We had a code that we used before, thats why we did: 
```
>>> LP = [Jprop(WJi._nodes[j][3]['lab']) for j in J]
>>> LP[50]
>>> L = [ [j-70793,WJi._nodes[j][3]['lab'], WJi.TQnetInSum(j)] for j in J]
>>> def picture(i,c="red"):
    tq = LP[i]; tit = L[i][1]
    N.TQshow(tq,cdir,TQmax,Tmin,Tmax,w,h,tit,fill=c)
```
This part can be changed according to the journal's age and volume: 
```
>>> TQ.TqSummary(Jprop('#LECT NOTES COMPUT SC'))	  
(1996, 2019, 0, 68)
>>> TQmax = 1000; Tmin = 1990; Tmax = 2019; w = 600; h = 180
```
For pictures, we make: 
```
>>> picture(Ind['#SOC NETWORKS'],c="blue")
	  
>>> picture(Ind['#LECT NOTES COMPUT SC'],c="blue")
```
The result is the probability that the random paper will be published in some journal, small amount of papers - large influence of journals.    
Pictures: 
```
>>> picture(Ind['#SOC NETWORKS'],c="blue")	  
>>> picture(Ind['#LECT NOTES COMPUT SC'],c="blue")	  
>>> picture(Ind['#SOC NETW ANAL MIN'],c="blue")	  
>>> picture(Ind['#NETW SCI'],c="blue")	  
>>> picture(Ind['#J COMPLEX NETWORK'],c="blue")	  
>>> TQ.TqSummary(Jprop('#AM J SOCIOL'))
>>> picture(Ind['#AM J SOCIOL'],c="blue")
>>> picture(Ind['#AM J SOCIOL'],c="blue")	  
>>> picture(Ind['#AM SOCIOL REV'],c="blue")	  
>>> TQ.TqSummary(Jprop('#SOC FORCES'))
>>> picture(Ind['#SOC FORCES'],c="blue")	  
>>> picture(Ind['#J PERS SOC PSYCHOL'],c="blue")	  
>>> picture(Ind['#J PERS SOC PSYCHOL'],c="blue")  
>>> picture(Ind['#ORGAN SCI'],c="blue")	  
>>> picture(Ind['ACAD MANAGE J'],c="blue")	  
>>> picture(Ind['#MANAGE SCI'],c="blue")	  
>>> picture(Ind['#INFORM SCI'],c="blue")	  
>>> picture(Ind['SCIENTOMETRICS'],c="blue")	  
>>> picture(Ind['#LECT NOTES COMPUT SC'],c="blue"	  
>>> picture(Ind['#COMPUT HUM BEHAV'],c="blue")  
>>> picture(Ind['#PHYSICA A'],c="blue")
>>> picture(Ind['PHYSICA A'],c="blue")	  
>>> picture(Ind['PHYS REV E'],c="blue")	  
>>> picture(Ind['#PHYS REV E'],c="blue")	  
>>> picture(Ind['SCIENCE'],c="blue")
>>> picture(Ind['SCIENCE'],c="blue")	  
>>> picture(Ind['NATURE'],c="blue")	  
>>> picture(Ind['#P NATL ACAD SCI USA'],c="blue")	  
>>> picture(Ind['#PLOS ONE'],c="blue")
>>> picture(Ind['PLOS ONE'],c="blue") 
>>> picture(Ind['#SOC SCI MED'],c="blue")  
>>> picture(Ind['#BRIT MED J'],c="blue")  
>>> picture(Ind['#AM J PSYCHIAT'],c="blue")	  
>>> picture(Ind['#AM J EPIDEMIOL'],c="blue")	  
>>> picture(Ind['ADDICTION'],c="blue")	  
>>> picture(Ind['GERONTOLOGIST'],c="blue")
>>> picture(Ind['#ANIM BEHAV'],c="blue")	  
>>> picture(Ind['#J MATH SOCIOL'],c="blue")
>>> picture(Ind['#P NATL ACAD SCI USA'],c="blue")
>>> picture(Ind['PLOS ONE'],c="blue")	  
>>> picture(Ind['PROCD SOC BEHV'],c="blue")
>>> picture(Ind['#PROCD SOC BEHV'],c="blue")	  
>>> picture(Ind['#COMM COM INF SCI'],c="blue")
>>> picture(Ind['COMM COM INF SCI'],c="blue") 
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





