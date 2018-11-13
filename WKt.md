## Adding time to WA network
These commands are stored in the file MakeTimeWK.py.  
Be sure that file is saved without BOM, and does not have [] (replace them).        
Report
```
RESTART: C:/Mail.Ru Cloud/ANR HSE/ANR Projects/SNA Vlado Batagelj/Final/Temporal analysis/WK/MakeTimeWK.py 
started:  Mon Nov  5 17:50:13 2018 

converted to cumulative TN:  Mon Nov  5 17:56:00 2018 
time used:  0:05:47.691225

converted to instantaneous TN:  Mon Nov  5 18:03:13 2018 
time used:  0:07:12.948168
>>> 
```
## Analysis
```
Python 3.6.6 (v3.6.6:4cf1f54eb7, Jun 27 2018, 03:37:03) [MSC v.1900 64 bit (AMD64)] on win32
Type "copyright", "credits" or "license()" for more information.
>>> 
 RESTART: C:\Mail.Ru Cloud\ANR HSE\ANR Projects\SNA Vlado Batagelj\Final\Temporal analysis\start.py 
>>> net = wdir+"/WKins.json"
>>> net
'C:/Mail.Ru Cloud/ANR HSE/ANR Projects/SNA Vlado Batagelj/Final/Temporal analysis/WK/WKins.json'
>>> WKi = N.loadNetJSON(net)
>>> K = list(WKi.nodesMode(2))
>>> len(K)
32409
>>> wInDeg = [ [WKi._nodes[a][3]['lab'],WKi.TQnetInSum(a)] for a in K ]
>>> Tot = [ TQ.total(e[1]) for e in wInDeg ]
>>> wInDeg = [ [a,WKi._nodes[a][3]['lab'],WKi.TQnetInSum(a)] for a in K ]
>>> 
KeyboardInterrupt
>>> Tot = [ TQ.total(e[2]) for e in wInDeg ]
>>> wInDeg[1]
[70794, 'woman', [(1894, 1970, 0), (1970, 1972, 1), (1972, 1976, 0), (1976, 1977, 1), (1977, 1978, 2), (1978, 1983, 0), (1983, 1985, 1), (1985, 1986, 4), (1986, 1987, 1), (1987, 1988, 5), (1988, 1991, 1), (1991, 1992, 9), (1992, 1993, 14), (1993, 1994, 13), (1994, 1995, 20), (1995, 1996, 23), (1996, 1997, 18), (1997, 1998, 23), (1998, 1999, 36), (1999, 2000, 35), (2000, 2001, 31), (2001, 2002, 45), (2002, 2003, 41), (2003, 2004, 43), (2004, 2005, 52), (2005, 2006, 58), (2006, 2007, 53), (2007, 2008, 76), (2008, 2009, 94), (2009, 2010, 98), (2010, 2011, 91), (2011, 2012, 111), (2012, 2013, 128), (2013, 2015, 164), (2015, 2016, 195), (2016, 2017, 230), (2017, 2018, 249), (2018, 2019, 81)]]
>>> Tot = [(e[0], TQ.height(e[2])) for e in wInDeg ]
>>> Tot[:20]
[(70793, 393), (70794, 249), (70795, 1), (70796, 3), (70797, 321), (70798, 611), (70799, 52), (70800, 135), (70801, 1061), (70802, 211), (70803, 1), (70804, 53), (70805, 1), (70806, 916), (70807, 21), (70808, 253), (70809, 7142), (70810, 1), (70811, 3), (70812, 1)]
>>> Tot = [(e[0], TQ.total(e[2])) for e in wInDeg ]
>>> Tot[:20]
[(70793, 3479), (70794, 2215), (70795, 3), (70796, 17), (70797, 2152), (70798, 5404), (70799, 270), (70800, 1317), (70801, 8104), (70802, 2054), (70803, 1), (70804, 412), (70805, 4), (70806, 7061), (70807, 128), (70808, 1590), (70809, 51334), (70810, 1), (70811, 12), (70812, 4)]
>>> for i in range(20): print (i, Tot[i][1],WKi._nodes[Tot[i][0]][3]['lab'])

0 3479 life
1 2215 woman
2 3 lymphatic
3 17 dominican
4 2152 quality
5 5404 support
6 270 india
7 1317 stress
8 8104 community
9 2054 disease
10 1 bancroftian
11 412 chronic
12 4 filariasis
13 7061 health
14 128 connectedness
15 1590 perception
16 51334 social
17 1 filarial
18 12 disrupt
19 4 lymphedema
>>> def takeSecond(elem): return elem[1]

>>> Tot.sort(key=takeSecond, reverse=True)
>>> for i in range(20): print (i, Tot[i][1],WKi._nodes[Tot[i][0]][3]['lab'])

0 51334 social
1 46193 network
2 11752 analysis
3 10219 model
4 8104 community
5 8090 use
6 7596 base
7 7439 information
8 7061 health
9 7023 behavior
10 6745 online
11 6087 networking
12 5833 media
13 5404 support
14 5101 communication
15 5013 study
16 4759 datum
17 4376 management
18 4372 internet
19 4164 knowledge
>>> def picture(i,c="red"):
    tq = wInDeg[i][2]; tit = wInDeg[i][1]
    N.TQshow(tq,cdir,TQmax,Tmin,Tmax,w,h,tit,fill=c)

>>> ki = { WKi._nodes[a][3]['lab']:i for i,a in enumerate (K)}
>>> ki['social']
16
>>> tq = wInDeg[16][2]
>>> tq
[(1894, 1941, 0), (1941, 1942, 1), (1942, 1950, 0), (1950, 1951, 1), (1951, 1954, 0), (1954, 1955, 2), (1955, 1957, 0), (1957, 1958, 2), (1958, 1964, 0), (1964, 1965, 2), (1965, 1967, 0), (1967, 1968, 1), (1968, 1969, 0), (1969, 1970, 1), (1970, 1971, 15), (1971, 1972, 5), (1972, 1973, 3), (1973, 1974, 7), (1974, 1975, 9), (1975, 1976, 11), (1976, 1977, 17), (1977, 1978, 23), (1978, 1979, 16), (1979, 1980, 17), (1980, 1981, 26), (1981, 1983, 36), (1983, 1984, 50), (1984, 1985, 57), (1985, 1986, 64), (1986, 1988, 54), (1988, 1989, 53), (1989, 1990, 45), (1990, 1991, 60), (1991, 1992, 105), (1992, 1993, 112), (1993, 1994, 129), (1994, 1995, 133), (1995, 1996, 146), (1996, 1998, 199), (1998, 1999, 207), (1999, 2000, 231), (2000, 2001, 221), (2001, 2002, 267), (2002, 2003, 280), (2003, 2004, 347), (2004, 2005, 380), (2005, 2006, 453), (2006, 2007, 576), (2007, 2008, 1048), (2008, 2009, 1471), (2009, 2010, 2133), (2010, 2011, 2597), (2011, 2012, 3202), (2012, 2013, 3731), (2013, 2014, 4542), (2014, 2015, 5212), (2015, 2016, 6813), (2016, 2017, 7142), (2017, 2018, 6708), (2018, 2019, 2082)]
>>> TQ.TqSummary(tq)
(1894, 2019, 0, 7142)
>>> TQmax = 7200; Tmin = 1970; Tmax = 2019; w = 800; h = 500
>>> picture(ki['social'],c="red")
>>> picture(ki['network'],c="red")
>>> picture(ki['health'],c="red")
>>> picture(ki['behavior'],c="red")
>>> picture(ki['online'],c="red")
>>> picture(ki['support'],c="red")
>>> picture(ki['community'],c="red")
>>> picture(ki['animal'],c="red")
>>> 
```
## Proportion
```
>>> net = wdir+"/WKins.json"
>>> net
'C:/Mail.Ru Cloud/ANR HSE/ANR Projects/SNA Vlado Batagelj/Final/Temporal analysis/WK/WKins.json'
>>> WKi = N.loadNetJSON(net)
>>> K = list(WKi.nodesMode(2))
>>> K[0]
70793
>>> S = []
>>> for e in WKi.links(): S = TQ.sum(S,WKi.getLink(e,'tq'))
```
```
>>> S
>>> TQ.TqSummary(S)
(1894, 2019, 2, 164607)
>>> TQmax = 165000; Tmin = 1894; Tmax = 2019; w = 600; h = 180
>>> tit = 'Keywords on SN per year'
>>> N.TQshow(S,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')
```
```
>>> L = [ [WKi._nodes[j][3]['lab'], WKi.TQnetInSum(j)] for j in K]
>>> L[0]
>>> L = [ [j-70793,WKi._nodes[j][3]['lab'], WKi.TQnetInSum(j)] for j in K]
>>> L[0]
>>> Lb = [ TQ.binary(t[2]) for t in L ]
```
```
>>> Y = []
>>> for t in Lb: Y = TQ.sum(Y,t)
>>> Y
>>> TQ.TqSummary(Y)
(1894, 2019, 2, 12336)
>>> TQmax = 12400; Tmin = 1894; Tmax = 2019; w = 600; h = 180
>>> tit = 'Different keywords per year'
>>> N.TQshow(Y,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')
```
```
>>> TQ.maxmin()
>>> TQ.report()
>>> n = len(K)
>>> Lm = []
>>> for t in range(n): Lm = TQ.sum(Lm,L[t][2])
>>> Lm
```
```
>>> TQ.combinatorial()
>>> Lmn = TQ.prodConst(Lm,0.01)
>>> Lmn
>>> Lmn = TQ.cutGT(Lmn,0)
>>> Lmn
>>> LP = [ TQ.proportion(L[t][2],Lmn) for t in range(n)]
>>> LP[0]
```
```
>>> ki = { WKi._nodes[j][3]['lab']:i for i,j in enumerate (K)}
>>> ki['network']
21
>>> LP[21]
>>> TQ.TqSummary(LP[50])
(1894, 2019, 0.0, 100.0)
>>> TQmax = 105; Tmin = 1894; Tmax = 2019; w = 600; h = 180
>>> def picture(i,c="red"):
    tq = LP[i]; tit = L[i][1]
    N.TQshow(tq,cdir,TQmax,Tmin,Tmax,w,h,tit,fill=c)
```
```
>>> TQmax = 105; Tmin = 1940; Tmax = 2019; w = 600; h = 180
>>> picture(ki['graph'],c="green")
>>> picture(ki['structure'],c="green")
>>> picture(ki['theory'],c="green")
>>> picture(ki['organization'],c="green")
>>> picture(ki['relationship'],c="green")
>>> picture(ki['role'],c="green")
>>> picture(ki['innovation'],c="green")
>>> picture(ki['family'],c="green")
>>> TQmax = 35; Tmin = 1970; Tmax = 2019; w = 600; h = 180
>>> picture(ki['online'],c="green")
>>> TQmax = 30; Tmin = 1970; Tmax = 2019; w = 600; h = 180
>>> picture(ki['online'],c="green")
>>> picture(ki['community'],c="green")
>>> picture(ki['media'],c="green")
>>> picture(ki['internet'],c="green")
>>> picture(ki['web'],c="green")
>>> picture(ki['networking'],c="green")
>>> picture(ki['behavior'],c="green")
>>> picture(ki['risk'],c="green")
>>> picture(ki['complex'],c="green")
>>> picture(ki['algorithm'],c="green")
>>> picture(ki['complex'],c="green")
>>> picture(ki['mobile'],c="green")
>>> TQmax = 15; Tmin = 1970; Tmax = 2019; w = 600; h = 180
>>> picture(ki['tie'],c="green")
>>> picture(ki['strong'],c="green")
>>> picture(ki['trust'],c="green")
>>> picture(ki['facebook'],c="green")
>>> picture(ki['technology'],c="green")
>>> picture(ki['service'],c="green")
>>> TQmax = 50; Tmin = 1970; Tmax = 2019; w = 600; h = 180
>>> picture(ki['health'],c="green")
>>> picture(ki['community'],c="green")
>>> picture(ki['knowledge'],c="green")
>>> picture(ki['support'],c="green")
>>> picture(ki['animal'],c="green")
>>> TQmax = 10; Tmin = 1970; Tmax = 2019; w = 600; h = 180
>>> picture(ki['animal'],c="green")
>>> picture(ki['detection'],c="green")
>>> TQmax = 15; Tmin = 1970; Tmax = 2019; w = 600; h = 180
>>> picture(ki['detection'],c="green")
>>>
```




