## JCJ network without normalization 
```
RESTART: C:\Mail.Ru Cloud\ANR HSE\ANR Projects\SNA Vlado Batagelj\Final\Temporal analysis\start.py 
>>> net = ddir+"/CiteIns.json"
>>> Ci = N.loadNetJSON(net)
>>> net = wdir+"/WJins.json"
>>> net
'C:/Mail.Ru Cloud/ANR HSE/ANR Projects/SNA Vlado Batagelj/Final/Temporal analysis/WJ/WJins.json'
>>> WJi = N.loadNetJSON(net)
>>> net = wdir+"/WJcum.json"
>>> net
'C:/Mail.Ru Cloud/ANR HSE/ANR Projects/SNA Vlado Batagelj/Final/Temporal analysis/WJ/WJcum.json'
>>> WJc = N.loadNetJSON(net)
>>> JWi = WJi.transpose()
>>> Cii = Ci.one2twoMode()
>>> JCJ = N.TQmultiply(N.TQmultiply(JWi,Cii),WJc,True)
>>> JCJ = N.TQmultiply(N.TQmultiply(WJi.transpose(),Ci.one2twoMode()),WJc,True)
```
```
>>> ji = { v[3]['lab']: k for k,v in JCJ._nodes.items() }
>>> ji['#SOC NETWORKS']
51
>>> JCJ._links[(ai['#SOC NETWORKS'],ai['#SOC NETWORKS'])][4]['tq']
Traceback (most recent call last):
  File "<pyshell#14>", line 1, in <module>
    JCJ._links[(ai['#SOC NETWORKS'],ai['#SOC NETWORKS'])][4]['tq']
NameError: name 'ai' is not defined
>>> JCJ._links[(ji['#SOC NETWORKS'],ji['#SOC NETWORKS'])][4]['tq']
[(1978, 1979, 1), (1979, 1980, 5), (1980, 1981, 8), (1981, 1982, 10), (1982, 1983, 20), (1983, 1984, 27), (1984, 1985, 26), (1985, 1986, 39), (1986, 1987, 36), (1987, 1988, 46), (1988, 1989, 63), (1989, 1990, 42), (1990, 1991, 41), (1991, 1992, 57), (1992, 1993, 64), (1993, 1994, 82), (1994, 1995, 53), (1995, 1996, 50), (1996, 1997, 58), (1997, 1998, 72), (1998, 1999, 80), (1999, 2000, 85), (2000, 2001, 95), (2001, 2002, 59), (2002, 2003, 66), (2003, 2004, 57), (2004, 2005, 64), (2005, 2006, 74), (2006, 2007, 125), (2007, 2008, 173), (2008, 2009, 154), (2009, 2010, 153), (2010, 2011, 165), (2011, 2012, 171), (2012, 2013, 281), (2013, 2014, 309), (2014, 2015, 196), (2015, 2016, 312), (2016, 2017, 369), (2017, 2018, 329), (2018, 2019, 326)]
```
```
>>> BE = JCJ._links[(ji['#SOC NETWORKS'],ji['#SOC NETWORKS'])][4]['tq']
>>> TQ.TqSummary(BE)
(1978, 2019, 1, 369)
>>> TQmax = 370; Tmin = 1970; Tmax = 2019; w = 600; h = 180
>>> tit = '#SOC NETWORKS'
>>> N.TQshow(BE,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')
>>> BE = JCJ._links[(ji['#COMPUT HUM BEHAV'],ji['#COMPUT HUM BEHAV'])][4]['tq']
>>> tit = '#COMPUT HUM BEHAV'
>>> N.TQshow(BE,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')
>>> TQ.TqSummary(BE)
(2010, 2019, 13, 541)
>>> TQmax = 550; Tmin = 1970; Tmax = 2019; w = 600; h = 180
>>> N.TQshow(BE,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')
>>> BE = JCJ._links[(ji['#COMPUT HUM BEHAV'],ji['#AM J SOCIOL'])][4]['tq']
>>> TQ.TqSummary(BE)
(2009, 2019, 1, 21)
>>> BE = JCJ._links[(ji['#SOC NETWORKS'],ji['#AM J SOCIOL'])][4]['tq']
>>> TQ.TqSummary(BE)
(1978, 2019, 2, 105)
>>> TQmax = 110; Tmin = 1970; Tmax = 2019; w = 600; h = 180
>>> N.TQshow(BE,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')
>>> tit = '#SOC NETWORKS and #AM J SOCIOL'
>>> N.TQshow(BE,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')
>>> BE = JCJ._links[(ji['#AM J SOCIOL'],ji['#SOC NETWORKS'])][4]['tq']
>>> tit = '#AM J SOCIOL and #SOC NETWORKS'
>>> N.TQshow(BE,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')
>>> BE = JCJ._links[(ji['#SOC NETWORKS'],ji['#AM SOCIOL REV'])][4]['tq']
>>> tit = '#SOC NETWORKS and #AM SOCIOL REV'
>>> N.TQshow(BE,cdir,TQmax,Tmin,Tmax,w,h,tit,fill='red')
```
```
>>> def picture2(i,j,c="red"):
    tq = JCJ._links[(ji[i],ji[j])][4]['tq'];
    tit = i+' and '+j
    N.TQshow(tq,cdir,TQmax,Tmin,Tmax,w,h,tit,fill=c)
```
``` 
>>> picture2 ('#SOC NETWORKS', '#AM J SOCIOL')
>>> picture2 ('#SOC NETWORKS', '#AM J SOCIOL')
>>> picture2 ('#SOC NETWORKS', '#ANNU REV SOCIOL')
>>> picture2 ('#SOC NETWORKS', '#SOC FORCES')
>>> picture2 ('#SOC NETWORKS', '#J AM STAT ASSOC')
>>> picture2 ('#SOC NETWORKS', '#J MATH SOCIOL')
>>> picture2 ('#SOC NETWORKS', '#P NATL ACAD SCI USA')
>>> picture2 ('#SOC NETW ANAL MIN', '#SOC NETWORKS')
>>> picture2 ('#ORGAN SCI', '#SOC NETWORKS')
>>> picture2 ('SCIENTOMETRICS', '#SOC NETWORKS')
>>> picture2 ('#SOC SCI MED', '#SOC NETWORKS')
>>> picture2 ('#LECT NOTES COMPUT SC', '#SOC NETWORKS')
>>> picture2 ('PHYSICA A', '#SOC NETWORKS')
>>> picture2 ('PLOS ONE', '#SOC NETWORKS')
>>> picture2 ('#J MATH SOCIOL', '#SOC NETWORKS')
>>> picture2 ('PLOS ONE', 'SCIENCE')
>>> picture2 ('PHYSICA A', 'SCIENCE')
>>> picture2 ('#PHYS REV E', 'SCIENCE')
>>> picture2 ('PHYSICA A', '#PHYS REV E')
>>> picture2 ('PHYSICA A', 'NATURE')
>>> picture2 ('PLOS ONE', 'NATURE')
>>> picture2 ('#LECT NOTES COMPUT SC', 'NATURE')
>>> picture2 ('#LECT NOTES COMPUT SC', '#P NATL ACAD SCI USA')
>>> picture2 ('#SCI REP-UK', '#P NATL ACAD SCI USA')
>>> BE = JCJ._links[(ji['#COMPUT HUM BEHAV'],ji['#CYBERPSYCHOL BEHAV'])][4]['tq']
>>> TQ.TqSummary(BE)
(2005, 2019, 1, 176)
>>> TQmax = 180; Tmin = 1970; Tmax = 2019; w = 600; h = 180
>>> picture2 ('#COMPUT HUM BEHAV', '#CYBERPSYCHOL BEHAV')
>>> picture2 ('#CYBERPSYCHOL BEHAV', '#COMPUT HUM BEHAV')
>>> picture2 ('#COMPUT HUM BEHAV', '#J COMPUT-MEDIAT COMMUN')
>>> picture2 ('#COMPUT HUM BEHAV', 'PERS INDIV DIFFER')
```
Create pictures of pairs of journals (largest line weights) and self-citation (according to JCJ analysis in Pajek). 
Loops
```
>>> TQmax = 600; Tmin = 1970; Tmax = 2019; w = 600; h = 180
>>> picture2 ('#SOC NETWORKS', '#SOC NETWORKS')
>>> picture2 ('#COMPUT HUM BEHAV', '#COMPUT HUM BEHAV')
>>> picture2 ('PHYSICA A', 'PHYSICA A')
>>> picture2 ('#PHYS REV E', '#PHYS REV E')
>>> TQmax = 200; Tmin = 1970; Tmax = 2019; w = 600; h = 180
>>> picture2 ('PHYSICA A', 'PHYSICA A')
>>> picture2 ('#PHYS REV E', '#PHYS REV E')
>>> picture2 ('#LECT NOTES COMPUT SC', '#LECT NOTES COMPUT SC')
>>> TQmax = 140; Tmin = 1970; Tmax = 2019; w = 600; h = 180
>>> picture2 ('PHYSICA A', 'PHYSICA A')
>>> picture2 ('#PHYS REV E', '#PHYS REV E')
>>> picture2 ('#LECT NOTES COMPUT SC', '#LECT NOTES COMPUT SC')
>>> picture2 ('#CYBERPSYCHOL BEHAV', '#CYBERPSYCHOL BEHAV')
>>> picture2 ('#SOC SCI MED', '#SOC SCI MED')
>>> picture2 ('#AM J SOCIOL', '#AM J SOCIOL')
>>> picture2 ('PLOS ONE', 'PLOS ONE')
>>> picture2 ('#ANIM BEHAV', '#ANIM BEHAV')
>>> picture2 ('SCIENTOMETRICS', 'SCIENTOMETRICS')
>>> picture2 ('BEHAV ECOL SOCIOBIOL', 'BEHAV ECOL SOCIOBIOL')
>>> picture2 ('#ANIM BEHAV', 'BEHAV ECOL SOCIOBIOL')
```

## JCiJ normalized
used the previously defined networks (json)    
```
>>> len(Ci._nodes)
70792
>>> Cin = Ci.TQnormal()
>>> len(Cin._nodes)
70792
>>> len(Cin._links)
398199
>>> JCJn = N.TQmultiply(N.TQmultiply(WJi.transpose(),Cin.one2twoMode()),WJc,True)
```
Sum by Rows: how many journals are cited by certain journal
```
>>> sn = JCJn.TQnetOutSum(ji['#SOC NETWORKS'])
>>> TQ.TqSummary(sn)
(1894, 2019, 0, 1419)
>>> TQmax = 1500; Tmin = 1970; Tmax = 2019; w = 600; h = 180
>>> N.TQshow(sn,cdir,TQmax,Tmin,Tmax,w,h,'#SOC NETWORKS',fill='blue')
```
Sun by Columns: how many other jourmals cite the certain journal 
```
>>> sni = JCJn.TQnetInSum(ji['#SOC NETWORKS'])
>>> TQ.TqSummary(sni)
(1894, 2019, 0, 3375)
>>> TQmax = 3400; Tmin = 1970; Tmax = 2019; w = 600; h = 180
>>> N.TQshow(sni,cdir,TQmax,Tmin,Tmax,w,h,'#SOC NETWORKS',fill='blue')
```
### Delete diagonal: self citations of the journal    
Sum by Rows without loops 
```
>>> JCJn.delLoops()
>>> sno = JCJn.TQnetOutSum(ji['#SOC NETWORKS'])
>>> TQ.TqSummary(sno)
(1894, 2019, 0, 1093)
>>> TQmax = 1500; Tmin = 1970; Tmax = 2019; w = 600; h = 180
>>> N.TQshow(sno,cdir,TQmax,Tmin,Tmax,w,h,'#SOC NETWORKS',fill='blue')
```
Sum by columns without loops 
```
>>> snii = JCJn.TQnetOutSum(ji['#SOC NETWORKS'])
>>> TQmax = 3400; Tmin = 1970; Tmax = 2019; w = 600; h = 180
>>> N.TQshow(snii,cdir,TQmax,Tmin,Tmax,w,h,'#SOC NETWORKS',fill='blue')
```


To make pictures for comparison: 
- by rows with loops \ without loops
- by columns with loops \ without loops 

Decided to choose the set of journals from the previous search and to look at them:
```
#SOC NETWORKS
#AM J SOCIOL
#LECT NOTES COMPUT SC
#COMPUT HUM BEHAV
PHYSICA A
PLOS ONE
#ANIM BEHAV  
```
PICTURES: 
We created JCJn and JCJw (without loops)   
```
>>> from copy import copy, deepcopy      # inserted into the "start" file 
>>> JCJn = N.TQmultiply(N.TQmultiply(WJi.transpose(),Cin.one2twoMode()),WJc,True)
>>> JCJw = deepcopy (JCJn)
>>> JCJw.delLoops()
>>> len(JCJn)
8943
>>> len(JCJn._links)
137543
>>> len(JCJw._links)
136041
```
```
>>> sn = JCJn.TQnetOutSum(ji['#SOC NETWORKS'])
>>> TQ.TqSummary(sn)
(1894, 2019, 0, 1419)
>>> TQmax = 1500; Tmin = 1970; Tmax = 2019; w = 600; h = 180
>>> N.TQshow(sn,cdir,TQmax,Tmin,Tmax,w,h,'#SOC NETWORKS',fill='blue')
>>> sno = JCJw.TQnetOutSum(ji['#SOC NETWORKS'])
>>> TQ.TqSummary(sno)
(1894, 2019, 0, 1093)
>>> N.TQshow(sn,cdir,TQmax,Tmin,Tmax,w,h,'#SOC NETWORKS',fill='green')
>>> N.TQshow(sno,cdir,TQmax,Tmin,Tmax,w,h,'#SOC NETWORKS',fill='green')
>>> sn = JCJn.TQnetOutSum(ji['#AM J SOCIOL'])
>>> TQ.TqSummary(sn)
(1894, 2019, 0, 200)
>>> TQmax = 210; Tmin = 1970; Tmax = 2019; w = 600; h = 180
>>> N.TQshow(sn,cdir,TQmax,Tmin,Tmax,w,h,'#SOC NETWORKS',fill='blue')
>>> N.TQshow(sn,cdir,TQmax,Tmin,Tmax,w,h,'#AM J SOCIOL',fill='blue')
>>> sno = JCJw.TQnetOutSum(ji['#AM J SOCIOL'])
>>> TQ.TqSummary(sno)
(1894, 2019, 0, 160)
>>> N.TQshow(sno,cdir,TQmax,Tmin,Tmax,w,h,'#AM J SOCIOL',fill='green')
>>> sn = JCJn.TQnetOutSum(ji['#LECT NOTES COMPUT SC'])
>>> TQ.TqSummary(sn)
(1894, 2019, 0, 1137)
>>> TQmax = 1150; Tmin = 1970; Tmax = 2019; w = 600; h = 180
>>> N.TQshow(sn,cdir,TQmax,Tmin,Tmax,w,h,'#LECT NOTES COMPUT SC',fill='blue')
>>> sno = JCJw.TQnetOutSum(ji['#LECT NOTES COMPUT SC'])
>>> N.TQshow(sno,cdir,TQmax,Tmin,Tmax,w,h,'#LECT NOTES COMPUT SC',fill='green')
>>> sn = JCJn.TQnetOutSum(ji['#COMPUT HUM BEHAV'])
>>> TQ.TqSummary(sn)
(1894, 2019, 0, 2146)
>>> TQmax = 2150; Tmin = 1970; Tmax = 2019; w = 600; h = 180
>>> N.TQshow(sn,cdir,TQmax,Tmin,Tmax,w,h,'#COMPUT HUM BEHAV',fill='blue')
>>> sno = JCJw.TQnetOutSum(ji['#COMPUT HUM BEHAV'])
>>> N.TQshow(sno,cdir,TQmax,Tmin,Tmax,w,h,'#COMPUT HUM BEHAV',fill='green')
>>> sn = JCJn.TQnetOutSum(ji['PHYSICA A'])
>>> TQ.TqSummary(sn)
(1894, 2019, 0, 817)
>>> TQmax = 850; Tmin = 1970; Tmax = 2019; w = 600; h = 180
>>> N.TQshow(sn,cdir,TQmax,Tmin,Tmax,w,h,'#PHYSICA A',fill='blue')
>>> sno = JCJw.TQnetOutSum(ji['PHYSICA A'])
>>> N.TQshow(sno,cdir,TQmax,Tmin,Tmax,w,h,'#PHYSICA A',fill='green')
>>> sn = JCJn.TQnetOutSum(ji['PLOS ONE'])
>>> TQ.TqSummary(sn)
(1894, 2019, 0, 1186)
>>> TQmax = 1200; Tmin = 1970; Tmax = 2019; w = 600; h = 180
>>> N.TQshow(sn,cdir,TQmax,Tmin,Tmax,w,h,'PLOS ONE',fill='blue')
>>> sno = JCJw.TQnetOutSum(ji['PLOS ONE'])
>>> N.TQshow(sno,cdir,TQmax,Tmin,Tmax,w,h,'PLOS ONE',fill='green')
>>> sn = JCJn.TQnetOutSum(ji['#ANIM BEHAV'])
>>> TQ.TqSummary(sn)
(1894, 2019, 0, 262)
>>> TQmax = 300; Tmin = 1970; Tmax = 2019; w = 600; h = 180
>>> N.TQshow(sn,cdir,TQmax,Tmin,Tmax,w,h,'PLOS ONE',fill='blue')
>>> N.TQshow(sn,cdir,TQmax,Tmin,Tmax,w,h,'#ANIM BEHAV',fill='blue')
>>> sno = JCJw.TQnetOutSum(ji['#ANIM BEHAV'])
>>> N.TQshow(sno,cdir,TQmax,Tmin,Tmax,w,h,'#ANIM BEHAV',fill='green')
>>> sni = JCJn.TQnetInSum(ji['#SOC NETWORKS'])
>>> TQ.TqSummary(sni)
(1894, 2019, 0, 3375)
>>> TQmax = 3400; Tmin = 1970; Tmax = 2019; w = 600; h = 180
>>> N.TQshow(sni,cdir,TQmax,Tmin,Tmax,w,h,'#SOC NETWORKS',fill='blue')
>>> snii = JCJw.TQnetInSum(ji['#SOC NETWORKS'])
>>> TQ.TqSummary(snii)
(1894, 2019, 0, 3046)
>>> N.TQshow(snii,cdir,TQmax,Tmin,Tmax,w,h,'#SOC NETWORKS',fill='green')
>>> sni = JCJn.TQnetInSum(ji['#AM J SOCIOL'])
>>> TQ.TqSummary(sni)
(1894, 2019, 0, 1530)
>>> TQmax = 1600; Tmin = 1970; Tmax = 2019; w = 600; h = 180
>>> N.TQshow(sni,cdir,TQmax,Tmin,Tmax,w,h,'#AM J SOCIOL',fill='blue')
>>> snii = JCJw.TQnetInSum(ji['#AM J SOCIOL'])
>>> N.TQshow(snii,cdir,TQmax,Tmin,Tmax,w,h,'#AM J SOCIOL',fill='green')
>>> TQ.TqSummary(snii)
(1894, 2019, 0, 1511)
>>> sni = JCJn.TQnetInSum(ji['#LECT NOTES COMPUT SC'])
>>> TQ.TqSummary(sni)
(1894, 2019, 0, 483)
>>> TQmax = 500; Tmin = 1970; Tmax = 2019; w = 600; h = 180
>>> N.TQshow(sni,cdir,TQmax,Tmin,Tmax,w,h,'#LECT NOTES COMPUT SC',fill='blue')
>>> snii = JCJw.TQnetInSum(ji['#LECT NOTES COMPUT SC'])
>>> TQ.TqSummary(snii)
(1894, 2019, 0, 461)
>>> N.TQshow(snii,cdir,TQmax,Tmin,Tmax,w,h,'#LECT NOTES COMPUT SC',fill='green')
>>> sni = JCJn.TQnetInSum(ji['#COMPUT HUM BEHAV'])
>>> TQ.TqSummary(sni)
(1894, 2019, 0, 2195)
>>> N.TQshow(sni,cdir,TQmax,Tmin,Tmax,w,h,'#COMPUT HUM BEHAV',fill='blue')
>>> TQmax = 2200; Tmin = 1970; Tmax = 2019; w = 600; h = 180
>>> N.TQshow(sni,cdir,TQmax,Tmin,Tmax,w,h,'#COMPUT HUM BEHAV',fill='blue')
>>> snii = JCJw.TQnetInSum(ji['#COMPUT HUM BEHAV'])
>>> N.TQshow(snii,cdir,TQmax,Tmin,Tmax,w,h,'#COMPUT HUM BEHAV',fill='green')
>>> sni = JCJn.TQnetInSum(ji['PHYSICA A'])
>>> TQ.TqSummary(sni)
(1894, 2019, 0, 567)
>>> TQmax = 600; Tmin = 1970; Tmax = 2019; w = 600; h = 180
>>> N.TQshow(sni,cdir,TQmax,Tmin,Tmax,w,h,'PHYSICA A',fill='blue')
>>> snii = JCJw.TQnetInSum(ji['PHYSICA A'])
>>> N.TQshow(snii,cdir,TQmax,Tmin,Tmax,w,h,'PHYSICA A',fill='green')
>>> sni = JCJn.TQnetInSum(ji['PLOS ONE'])
>>> TQ.TqSummary(sni)
(1894, 2019, 0, 615)
>>> TQmax = 650; Tmin = 1970; Tmax = 2019; w = 600; h = 180
>>> N.TQshow(sni,cdir,TQmax,Tmin,Tmax,w,h,'PLOS ONE',fill='blue')
>>> snii = JCJw.TQnetInSum(ji['PLOS ONE'])
>>> N.TQshow(snii,cdir,TQmax,Tmin,Tmax,w,h,'PLOS ONE',fill='green')
>>> sni = JCJn.TQnetInSum(ji['#ANIM BEHAV'])
>>> TQ.TqSummary(sni)
(1894, 2019, 0, 233)
>>> TQmax = 250; Tmin = 1970; Tmax = 2019; w = 600; h = 180
>>> N.TQshow(sni,cdir,TQmax,Tmin,Tmax,w,h,'#ANIM BEHAV',fill='blue')
>>> snii = JCJw.TQnetInSum(ji['#ANIM BEHAV'])
>>> N.TQshow(snii,cdir,TQmax,Tmin,Tmax,w,h,'#ANIM BEHAV',fill='green')
```