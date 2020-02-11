# Combined histogram

´´´
>>> cdir = "C:/Users/batagelj/test/socnet/test/chart"
>>> ddir = "C:/Users/batagelj/test/socnet/nets"
>>> wdir = "C:/Users/batagelj/test/socnet/test"
>>> gdir = "C:/Users/batagelj/work/Python/graph/Nets"
>>> import sys, os, datetime
>>> sys.path = [gdir]+sys.path; os.chdir(wdir)
>>> from TQ import *
>>> from Nets import Network as N
>>> net = ddir+"/WAi.json"
>>> WAi = N.loadNetsJSON(net)
>>> A = list(WAi.nodesMode(2))
>>> len(A)
93011
>>> wInDeg = [ [WAi._nodes[a][3]['lab'],WAi.TQnetInSum(a)] for a in A ]
>>> Tot = [ TQ.total(e[1]) for e in wInDeg ]
>>> L = [ i for (i,t) in enumerate(Tot) if t > 80 ]
>>> for i in L: print(i,Tot[i],WAi._nodes[70793+i][3]['lab'])

86 167 CHEN_L
94 113 PARK_H
103 110 WANG_B
121 81 NEWMAN_M
...
>>> wInDeg[121]
['NEWMAN_M', [(1894, 1999, 0), (1999, 2000, 2), (2000, 2001, 4), (2001, 2002, 9), ...
>>> wInDeg[514]
['LATKIN_C', [(1894, 1994, 0), (1994, 1995, 1), (1995, 1996, 2), (1996, 1997, 3), ...
>>> wInDeg[528]
['VALENTE_T', [(1894, 1995, 0), (1995, 1998, 1), (1998, 1999, 2), (1999, 2000, 4), ...
>>> wInDeg[1591]
['DUNBAR_R', [(1894, 1992, 0), (1992, 1993, 1), (1993, 1995, 0), (1995, 1996, 1), ...
>>> TQs = [ wInDeg[121], wInDeg[514], wInDeg[528], wInDeg[1591] ]
>>> import json
>>> JS = json.dumps(TQs)
>>> json = open("TQs.json","w")
>>> json.write(JS)
>>> json.close()
´´´