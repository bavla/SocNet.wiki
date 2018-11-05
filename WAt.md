## Adding time to WA network 
```
>>> ddir = "C:/Mail.Ru Cloud/ANR HSE/ANR Projects/SNA Vlado Batagelj/Final/Obtained networks/Reduced nets"
>>> wdir = "C:/Mail.Ru Cloud/ANR HSE/ANR Projects/SNA Vlado Batagelj/Final/Temporal analysis/WA"
>>> net = ddir+"/WAr.net"
>>> clu = ddir+"YearR.clu"
>>> net
'C:/Mail.Ru Cloud/ANR HSE/ANR Projects/SNA Vlado Batagelj/Final/Obtained networks/Reduced nets/WAr.net'
>>> clu
'C:/Mail.Ru Cloud/ANR HSE/ANR Projects/SNA Vlado Batagelj/Final/Obtained networks/Reduced netsYearR.clu'
>>> WAc = N.twoMode2netJSON(clu,net,'WAcum.json',instant=False)
```
another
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
started:  Mon Nov  5 17:20:39 2018 

loaded:  Mon Nov  5 17:22:33 2018 
time used:  0:01:53.968109

loaded:  Mon Nov  5 17:22:33 2018 
time used:  0:01:58.634235
>>> 
```

**To do:** 
Problem - character [  in
```
3653 "[ANON]_(2005)22:25"
```
in "c:/users/batagelj/work/python/graph/graph\GraphNew.py", line 551, in loadPajek

Implement reading BOM Unicode files. Currently the files should be saved without BOM.
