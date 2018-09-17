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
### Strong components   
We found 103 nodes    
[titles](https://github.com/bavla/SocNet/blob/master/analysis/cite/Cite_Strong_titles%20and%20groups.xlsx)      
[picture](https://github.com/bavla/SocNet/blob/master/analysis/cite/Cite_strong%20comp.PNG)      
!!! There is something sgrange, however. The number of clusters should be the following, but on the picture they are different.
```
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1        12   11.6505        12   11.6505 GODFREY_S(2009)63:1045
         2         6    5.8252        18   17.4757 VEENSTRA_R(2013)23:399
         3         3    2.9126        21   20.3883 SUEUR_C(2011)73:703
         4         3    2.9126        24   23.3010 HAIM_D(2016)53:472
         5         3    2.9126        27   26.2136 DUQUENNE_V(1996)18:189
         6         3    2.9126        30   29.1262 DORUSSEN_H(2008)52:189
         7         3    2.9126        33   32.0388 GOODREAU_S(2007)29:231
         8         3    2.9126        36   34.9515 OIARZABA_P(2012)38:1469
         9         3    2.9126        39   37.8641 BILECEN_B(2018)53:90
        10         2    1.9417        41   39.8058 FREEMAN_L(1983)5:139
        11         2    1.9417        43   41.7476 GALSTER_G(1995)6:7
        12         2    1.9417        45   43.6893 SNIJDERS_T(1996)21:149
        13         2    1.9417        47   45.6311 SCHNETTL_S(2009)31:165
        14         2    1.9417        49   47.5728 INGOLD_K(2011)39:435
        15         2    1.9417        51   49.5146 YADAV_M(2013)27:311
        16         2    1.9417        53   51.4563 COLLAR_A(2015)22:1
        17         2    1.9417        55   53.3981 SPIEGEL_O(2018)136:207
        18         2    1.9417        57   55.3398 CRAFT_M(2015)370:0107
        19         2    1.9417        59   57.2816 BATAGELJ_V(1992)14:63
        20         2    1.9417        61   59.2233 WILSON_A(2015)69:1617
        21         2    1.9417        63   61.1650 HENNIG_M(2007)29:375
        22         2    1.9417        65   63.1068 LIEBOW_E(1995)17:257
        23         2    1.9417        67   65.0485 KRAUSE_J(2010)365:4099
        24         2    1.9417        69   66.9903 BORNER_K(2004)101:5266
        25         2    1.9417        71   68.9320 DARAGANO_G(2012)34:6
        26         2    1.9417        73   70.8738 TUMMINEL_M(2011):P01019
        27         2    1.9417        75   72.8155 AXHAUSEN_K(2008)35:981
        28         2    1.9417        77   74.7573 FELTON_B(1992)20:103
        29         2    1.9417        79   76.6990 XIA_W(2016)3:46
        30         2    1.9417        81   78.6408 RYBERG_T(2008)24:103
        31         2    1.9417        83   80.5825 PARSEGOV_S(2015):3475
        32         2    1.9417        85   82.5243 WISSINK_B(2016)59:126
        33         2    1.9417        87   84.4660 ALMAHMOU_E(2015)33:152
        34         2    1.9417        89   86.4078 TOCH_E(2012)22:203
        35         2    1.9417        91   88.3495 CARLEY_K(2016)90:48
        36         2    1.9417        93   90.2913 DHIR_A(2016)63:549
        37         2    1.9417        95   92.2330 STRAUS_L(2015)71:465
        38         2    1.9417        97   94.1748 SUBRAHMA_K(2008)29:420
        39         2    1.9417        99   96.1165 HYDE-CLA_N(2013)5:131
        40         2    1.9417       101   98.0583 FAUST_K(1992)14:5
        41         2    1.9417       103  100.0000 WELLMAN_B(2001)45:436
 ----------------------------------------------------------------
       Sum       103  100.0000
```
-> Preprint transformation   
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
[titles](https://github.com/bavla/SocNet/blob/master/analysis/cite/Key%20Route%20and%20SPM%20path_titles.xlsx) for Key Routes and CPM (=Main path, checked)   

Islands = 239 nodes   
Island4 = 138  (looks like key CPM and Key Routes) 
Island5 = 65  (animal networks, deseases)   
Islands1-3 = 36   

#Table of network size: 
```
	        N nodes  N arcs 	
CiteN_orig	1297133	2753767	
CiteN_clean	1297133	2753633	
CiteB*	        222086	1521434	   *  Bounded + Anon cleaned 
CiteB_trans**	222189	1521658	   ** After preprint transformation 
```

## To be done 
* Structure of strong components - DONE, QUESTION 
* Titles + Abstracts for pathes and islands - DONE FOR KEY ROUTES, CPM, MAIN PATH (ISLANDS TO BE DONE)
* Upload files - DONE
* Tables of networks (size) - DONE 