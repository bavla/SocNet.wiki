# Adding time to Citation network 
We used Pajek to create networks:    
CiteR.net    
yearR.clu   
Constant partition - 70792 of 2019 (2019.clu)      

Choose 
Cite R    
yearR.clu - as 1st partition   
yearR.clu - as 2nd partition  
Operations - Network + Partition - Transform - Add Time intervals determined by partitions 
= CiteRi network 

Choose 
Cite R    
yearR.clu - as 1st partition   
2019.clu - as 2nd partition  
Operations - Network + Partition - Transform - Add Time intervals determined by partitions 
= CiteRc network   

Obtained networks: save without UNICODE BOM, and replace [] (as we had years in [], we used Configure - Block select mode). 

## ACA 

```
>>> ddir = "C:/Mail.Ru Cloud/ANR HSE/ANR Projects/SNA Vlado Batagelj/Final/Temporal analysis/Cite"
>>> net = ddir+"/CiteIns.json"
>>> Ci = N.loadNetJSON(net)
>>> ddir = "C:/Mail.Ru Cloud/ANR HSE/ANR Projects/SNA Vlado Batagelj/Final/Temporal analysis/WA"
>>> net = ddir+"/WAins.json"
>>> WAi = N.loadNetJSON(net)
>>> net = ddir+"/WAcum.json"
>>> WAc = N.loadNetJSON(net)
>>> AWi = WAi.transpose()
>>> Cii = Ci.one2twoMode()
>>> ACA = N.TQmultiply(N.TQmultiply(AWi,Cii),WAc,True)
>>> A = ACA.nodes()
>>> list (A)[:10]
>>> ai = { ACA._nodes[j][3]['lab']:i for i,j in enumerate (A)}

>>> ACA._nodes[1]
[{}, {}, {}, {'mode': 1, 'lab': '#GRANOVET_M', 'act': [[1894, 2019, 1]]}]

>>> ai['#GRANOVET_M']

>>> ai = { ACA._nodes[j][3]['lab']:i for i,j in enumerate (list(A))}
>>> 
```
