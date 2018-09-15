# Citation network with boundary
[Link](http://vladowiki.fmf.uni-lj.si/doku.php?id=notes:bm2:biba)  
[Data collection and cleaning](http://vladowiki.fmf.uni-lj.si/doku.php?id=notes:bm2:data)   
[Citation analysis](http://vladowiki.fmf.uni-lj.si/doku.php?id=notes:bm2:cita)   
[Derived networks analysis](http://vladowiki.fmf.uni-lj.si/doku.php?id=notes:bm2:dera)   
[biblio macros](https://github.com/bavla/biblio/tree/master/Pajek/macro)

## Cleaning from anonimous 
Key words
```
‘‘[ANON’’,
‘‘WORLD_’’, OK 
‘‘INSTITUT_’’, OK
‘‘U_S’’, OK
‘‘*US’’, OK
‘‘WHO_’’, OK
‘‘*WHO’’, OK
‘‘WHO(’’. 
‘‘AMERICAN_’’, OK 
‘‘DEPARTME_’’, OK 
‘‘*DEP’’, OK 
‘‘NATIONAL_’’, OK 
‘‘UNITED_’’, ‘‘CENTERS_’’, OK 
‘‘INTERNAT_’’, OK 
‘‘EUROPEAN_’’.OK 
```
Create Partition - Mathcing regular expression - ^[ANON
```
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0   1293985   99.7573   1293985   99.7573 M NEEDS LATINO YOU 2
         1      3148    0.2427   1297133  100.0000 [ANON]_(2005)22:25
 ----------------------------------------------------------------
       Sum   1297133  100.0000
```
Binaraze partition 
```
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0      3148    0.2427      3148    0.2427 [ANON]_(2005)22:25
         1   1293985   99.7573   1297133  100.0000 M NEEDS LATINO YOU 2
 ----------------------------------------------------------------
       Sum   1297133  100.0000
```
## Boundary problem  
Vector - Indegree
```
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     41954    3.2344     41954    3.2344 NADKARNI_S(2007)18:688
         1    933315   71.9521    975269   75.1865 M NEEDS LATINO YOU 2
         2    154895   11.9413   **1130164**   87.1278 DEMISSIE_M(2003)56:2009
         3     58141    4.4823   1188305   91.6101 CHARMAZ_K(2004)14:976
         4     29885    2.3039   1218190   93.9140 GIVEN_B(2001)51:213
         5     17651    1.3608   1235841   95.2748 CUTRONA_C(2000):278
         6     11627    0.8964   1247468   96.1712 KULIK_J(1993)16:45
```
Treshhold = 2 
```
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1   **1130164**   87.1278   1130164   87.1278 M NEEDS LATINO YOU 2
         2    166969   12.8722   1297133  100.0000 *CDCP(2002):
 ----------------------------------------------------------------
       Sum   1297133  100.0000
```
```
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0   1130164   87.1278   1130164   87.1278 M NEEDS LATINO YOU 2
         1    166969   12.8722   1297133  100.0000 *CDCP(2002):
 ----------------------------------------------------------------
       Sum   1297133  100.0000
```
```
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0   1074814   82.8607   1074814   82.8607 M NEEDS LATINO YOU 2
         1    222319   17.1393   1297133  100.0000 *CDCP(2002):
 ----------------------------------------------------------------
       Sum   1297133  100.0000
```
Partitions - Min
```
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0   1075047   82.8787   1075047   82.8787 M NEEDS LATINO YOU 2
         1    222086   17.1213   1297133  100.0000 *CDCP(2002):
 ----------------------------------------------------------------
       Sum   1297133  100.0000
```
## Boundary network - CiteB   
Info on network 
```
==============================================================================
9. CiteB (222086)
==============================================================================
Number of vertices (n): 222086
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines               1521434              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density1 [loops allowed]    = 0.00003085
Density2 [no loops allowed] = 0.00003085
Average Degree = 13.70130490
```
## SPC 
Strong components = 103 nodes   
Preprint transformation   
```
==============================================================================
11. Preprint Transformation of N9 (222189)
==============================================================================
Number of vertices (n): 222189
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines               1521658              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density1 [loops allowed]    = 0.00003082
Density2 [no loops allowed] = 0.00003082
Average Degree = 13.69696970
```
Search path count   
CPM = 59 nodes     
Main path = 59 nodes    
Key Routes [1-100] = 127    
Islands = 239 nodes   
Island4 = 138   
Island5 = 65    
Islands1-3 = 36   

#Tables of network size: 
```
	        N nodes  N arcs 	
CiteN_orig	1297133	2753767	
CiteN_clean	1297133	2753633	
CiteB*	        222086	1521434	   *  Bounded + Anon cleaned 
CiteB_trans**	222189	1521658	   ** After preprint transformation 
```
 

## To be done 
* Structure of strong components - EXTRACTED TITLES 
* Titles + Abstracts for pathes and islands - EXTRACTED TITLES
* Upload files - DONE
* Tables of networks (size) - DONE 