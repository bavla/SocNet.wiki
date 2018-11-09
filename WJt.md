# Adding time to WJ network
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
