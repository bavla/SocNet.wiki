## Adding time to WA network 

These commands are stored in the file MakeTimeWA.py.    
Be sure that file is saved without BOM, and does not have [] (replace them). 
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
