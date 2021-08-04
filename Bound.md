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
Partition - Indegree    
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
Vector - Indegree       
Vector - Make Partition - by intervals     
(or Partition - Binarize Partition - [3-*])      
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
Partition DC     
Partition of Indegree      
Partitions - Max   
```
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0   1074814   82.8607   1074814   82.8607 M NEEDS LATINO YOU 2
         1    222319   17.1393   1297133  100.0000 *CDCP(2002):
 ----------------------------------------------------------------
       Sum   1297133  100.0000
```
Remove ANONYM   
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
## Global main path through the seeds
Use Bounded network after all simplification and the Preprint transformation        
Choose the works that you want the main path to go through, make Partition with them       
```
Partition - Constant Partition [0]
Info - Vertex label -> Vertex Number (find the numbers of the selected works)
Go to Constant Partition - View \ Edit mode - Change 0 to 1      
```
Then: 
```
Partition - Make Cluster     
Network - Acyclic network - Create Subnetwork - Main path - Global search - Through vertices in cluster         
```
We didn't do it in our analysis, but did in the [Crowds](https://github.com/spmoiseev/crowd-/wiki/cite) project. 

## Probabilistic flow 
Counted: Network - Acyclic - Created Weighted Network + Vector - Probabilistic Flow
Info (+100) 
```
==============================================================================
19. Probabilistic Flow in N11 (222189)
==============================================================================
Dimension: 222189
The lowest value:                         0.0000
The highest value:                        0.0047

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1       130                      0.0047   #WASSERMA_S(1994):
         2       480                      0.0029   WATTS_D(1998)393:440
         3        71                      0.0027   #GRANOVET_M(1973)78:1360
         4     50880                      0.0024   #BOYD_D(2007)13:210
         5       234                      0.0022   BARABASI_A(1999)286:509
         6       111                      0.0019   FREEMAN_L(1979)1:215
         7      1286                      0.0014   GIRVAN_M(2002)99:7821
         8       144                      0.0013   NEWMAN_M(2003)45:167
         9       424                      0.0012   MCPHERSO_M(2001)27:415
        10       446                      0.0012   ALBERT_R(2002)74:47
        11      1217                      0.0011   SCOTT_J(2000):
        12       107                      0.0011   BURT_R(1992):
        13      2827                      0.0010   MILGRAM_S(1967)1:61
        14      1293                      0.0010   NEWMAN_M(2004)69:026113
        15     52659                      0.0009   KAPLAN_A(2010)53:59
        16       110                      0.0009   FREEMAN_L(1977)40:35
        17       327                      0.0009   PUTNAM_R(2000):
        18       299                      0.0008   #COLEMAN_J(1988)94:95
        19      1060                      0.0008   BLEI_D(2003)3:993
        20       839                      0.0007   GRANOVET_M(1985)91:481
        21      1934                      0.0007   CHRISTAK_N(2007)357:370
        22     51652                      0.0007   EVERETT_M(2002):
        23       471                      0.0007   NEWMAN_M(2001)98:404
        24      3856                      0.0007   ALBERT_R(1999)401:130
        25     59061                      0.0007   O'REILLY_T(2005):
        26       103                      0.0007   BORGATTI_S(2002):
        27     50728                      0.0007   FORTUNAT_S(2010)486:75
        28      4409                      0.0006   HANNEMAN_R(2005):
        29     61331                      0.0006   STEINFIE_C(2007)12:1143
        30      4238                      0.0005   ZACHARY_W(1977)33:452
        31     50720                      0.0005   BLONDEL_V(2008):P10008
        32      8138                      0.0005   KATZ_L(1953)18:39
        33     52189                      0.0005   NEWMAN_M(2010):
        34      1902                      0.0005   STROGATZ_S(2001)410:268
        35      1296                      0.0005   PALLA_G(2005)435:814
        36     10100                      0.0005   CLAUSET_A(2004)70:066111
        37       520                      0.0005   ERDOS_P(1960)5:17
        38        41                      0.0005   ROGERS_E(2003):
        39     11302                      0.0005   NEWMAN_M(2006)103:8577
        40      1162                      0.0005   COLEMAN_J(1990):
        41     11822                      0.0005   BRIN_S(1998)30:107
        42       900                      0.0005   AMARAL_L(2000)97:11149
        43      3864                      0.0005   ERDOS_P(1959)6:290
        44      1923                      0.0005   WATTS_D(1999):
        45      3212                      0.0005   LAVE_J(1991):
        46      5692                      0.0005   KLEINBER_J(1999)46:604
        47      2010                      0.0004   SCOTT_J(1991):
        48      6867                      0.0004   BOLLOBAS_B(1985):
        49      1929                      0.0004   PAGE_L(1999):
        50       928                      0.0004   NEWMAN_M(2001)64:025102
        51      4249                      0.0004   NEWMAN_M(2004)69:066133
        52      5573                      0.0004   REDNER_S(1998)4:131
        53     52580                      0.0004   CHRISTAK_N(2008)358:2249
        54      1881                      0.0004   ADOMAVIC_G(2005)17:734
        55     60929                      0.0004   KEMP_D(2003):137
        56     14052                      0.0004   DOMINGOS_P(2001):57
        57      7062                      0.0004   MITCHELL_J(1969):
        58       899                      0.0004   ALBERT_R(2000)406:378
        59       740                      0.0004   GLASER_B(1967):
        60      2212                      0.0004   ROGERS_E(1995):
        61     11295                      0.0004   KOCHEN_M(1989):
        62     66922                      0.0004   PRENSKY_M(2001)9:1
        63     58558                      0.0004   BRAUN_V(2006)3:77
        64       326                      0.0004   PUTNAM_R(1993):
        65      1627                      0.0004   FALOUTSO_M(1999)29:251
        66      1860                      0.0004   BONACICH_P(1987)92:1170
        67      2682                      0.0004   GOFFMAN_E(1959):
        68     54279                      0.0004   MISLOVE_A(2007):29
        69     13860                      0.0004   BRANDES_U(2001)25:163
        70      6239                      0.0004   WENGER_E(1998):
        71     10895                      0.0004   KEMPE_D(2003):137
        72     53144                      0.0004   DEAN_J(2008)51:107
        73      4446                      0.0004   DAVIS_F(1989)13:319
        74      1516                      0.0004   BERKMAN_L(1979)109:186
        75      1277                      0.0004   GUARE_J(1990):
        76      2724                      0.0003   BARABASI_A(1999)272:173
        77      5555                      0.0003   GRANOVET_M(1978)83:1420
        78       850                      0.0003   LIN_N(2001):
        79     50540                      0.0003   EASLEY_D(2010):
        80     53634                      0.0003   SAKAKI_T(2010):851
        81      8148                      0.0003   LIBEN-NO_D(2007)58:1019
        82     51164                      0.0003   JENKINS_H(2006):
        83     61280                      0.0003   KWAK_H(2010):591
        84     52471                      0.0003   BORGATTI_S(2009)323:892
        85     52295                      0.0003   BO_P(2008)2:1
        86     39964                      0.0003   PASTOR-S_R(2001)86:3200
        87       117                      0.0003   SABIDUSS_G(1966)31:581
        88       558                      0.0003   PORTES_A(1998)24:1
        89       449                      0.0003   BOCCALET_S(2006)424:175
        90      3785                      0.0003   AXELROD_R(1984):
        91     18553                      0.0003   GRANOVET_M(1983)1:203
        92     50560                      0.0003   GROSS_R(2005):71
        93      1954                      0.0003   NEWMAN_M(2002)89:208701
        94      8531                      0.0003   HARARY_F(1965):
        95      3038                      0.0003   CARRINGT_P(2005):
        96       539                      0.0003   TRAVERS_J(1969)32:425
        97       902                      0.0003   BARABASI_A(2002)311:590
        98      1258                      0.0003   NAHAPIET_J(1998)23:242
        99       683                      0.0003   JEONG_H(2000)407:651
       100       957                      0.0003   MILES_M(1994):
--------------------------------------------------------
Sum (all values):                         2.1354
```
Muliply with 1000000    

```
      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1       130                   4691.7033   #WASSERMA_S(1994):
         2       480                   2941.1761   WATTS_D(1998)393:440
         3        71                   2676.7765   #GRANOVET_M(1973)78:1360
         4     50880                   2445.6729   #BOYD_D(2007)13:210
         5       234                   2241.3353   BARABASI_A(1999)286:509
         6       111                   1926.1505   FREEMAN_L(1979)1:215
         7      1286                   1396.7653   GIRVAN_M(2002)99:7821
         8       144                   1299.3284   NEWMAN_M(2003)45:167
         9       424                   1227.6464   MCPHERSO_M(2001)27:415
        10       446                   1158.1156   ALBERT_R(2002)74:47
        11      1217                   1105.4924   SCOTT_J(2000):
        12       107                   1098.3635   BURT_R(1992):
        13      2827                   1045.2931   MILGRAM_S(1967)1:61
        14      1293                   1013.5490   NEWMAN_M(2004)69:026113
        15     52659                    928.3289   KAPLAN_A(2010)53:59
        16       110                    878.0197   FREEMAN_L(1977)40:35
        17       327                    852.0768   PUTNAM_R(2000):
        18       299                    847.1235   #COLEMAN_J(1988)94:95
        19      1060                    835.6368   BLEI_D(2003)3:993
        20       839                    742.6433   GRANOVET_M(1985)91:481
        21      1934                    731.1789   CHRISTAK_N(2007)357:370
        22     51652                    727.1355   EVERETT_M(2002):
        23       471                    726.4118   NEWMAN_M(2001)98:404
        24      3856                    719.2622   ALBERT_R(1999)401:130
        25     59061                    701.0592   O'REILLY_T(2005):
        26       103                    669.0536   BORGATTI_S(2002):
        27     50728                    667.5963   FORTUNAT_S(2010)486:75
        28      4409                    633.3008   HANNEMAN_R(2005):
        29     61331                    569.2848   STEINFIE_C(2007)12:1143
        30      4238                    549.4440   ZACHARY_W(1977)33:452
        31     50720                    545.5328   BLONDEL_V(2008):P10008
        32      8138                    527.9645   KATZ_L(1953)18:39
        33     52189                    526.3830   NEWMAN_M(2010):
        34      1902                    520.1086   STROGATZ_S(2001)410:268
        35      1296                    517.8303   PALLA_G(2005)435:814
        36     10100                    499.7478   CLAUSET_A(2004)70:066111
        37       520                    497.4825   ERDOS_P(1960)5:17
        38        41                    488.1258   ROGERS_E(2003):
        39     11302                    485.0419   NEWMAN_M(2006)103:8577
        40      1162                    481.1530   COLEMAN_J(1990):
        41     11822                    478.3532   BRIN_S(1998)30:107
        42       900                    477.1407   AMARAL_L(2000)97:11149
        43      3864                    475.3617   ERDOS_P(1959)6:290
        44      1923                    465.2929   WATTS_D(1999):
        45      3212                    462.8299   LAVE_J(1991):
        46      5692                    460.1905   KLEINBER_J(1999)46:604
        47      2010                    449.5945   SCOTT_J(1991):
        48      6867                    446.7720   BOLLOBAS_B(1985):
        49      1929                    442.9941   PAGE_L(1999):
        50       928                    440.0067   NEWMAN_M(2001)64:025102
        51      4249                    436.9754   NEWMAN_M(2004)69:066133
        52      5573                    431.0422   REDNER_S(1998)4:131
        53     52580                    429.5661   CHRISTAK_N(2008)358:2249
        54      1881                    424.2269   ADOMAVIC_G(2005)17:734
        55     60929                    424.0579   KEMP_D(2003):137
        56     14052                    423.4092   DOMINGOS_P(2001):57
        57      7062                    423.0635   MITCHELL_J(1969):
        58       899                    415.6691   ALBERT_R(2000)406:378
        59       740                    415.3695   GLASER_B(1967):
        60      2212                    410.1489   ROGERS_E(1995):
        61     11295                    398.3273   KOCHEN_M(1989):
        62     66922                    397.5685   PRENSKY_M(2001)9:1
        63     58558                    386.3766   BRAUN_V(2006)3:77
        64       326                    385.0656   PUTNAM_R(1993):
        65      1627                    379.5140   FALOUTSO_M(1999)29:251
--------------------------------------------------------
Sum (all values):                   2135408.4133
```

Islands (Vertex weights)   
Made Islands, got 1   
200 - include to the table    
Table with 50 highest prob flow    

? Look how paths goes from some certain works (Snijders) 
```
SNIJDERS_T(2002)3: (691)
SNIJDERS_T(2006): (692)
SNIJDERS_T(2006): (692)
SNIJDERS_T(2002)3: (691)
SNIJDERS_T(2002)3: (691)
SNIJDERS_T(2006): (692)
SNIJDERS_T(1996)21:149 (2562)
SNIJDERS_T(1999)23:241 (3044)
SNIJDERS_T(1997):493 (3045)
SNIJDERS_T(1994)22:342 (3957)
SNIJDERS_T(2001)31:361 (4429)
SNIJDERS_T(2003)27:123 (4430)
SNIJDERS_T(2005):215 (4432)
SNIJDERS_T(2007):41 (4433)
SNIJDERS_T(1999)22:161 (4551)
SNIJDERS_T(2006)36:99 (5078)
SNIJDERS_T(2001):361 (6316)
SNIJDERS_T(2002):117 (6317)
SNIJDERS_T(2005): (6318)
SNIJDERS_T(1999)20:27 (7030)
SNIJDERS_C(1996): (7643)
SNIJDERS_T(1981)3:163 (8558)
SNIJDERS_T(0):IN_PRESS_SOCIOLOGICA (8627)
SNIJDERS_T(2002)3:2 (8642)
SNIJDERS_T(2002): (8658)
SNIJDERS_T(1991)56:397 (9659)
SNIJDERS_T(1997)14:75 (9660)
SNIJDERS_T(2007)170:322 (9690)
SNIJDERS_T(1997):185 (10097)
SNIJDERS_T(1999)22:61 (10480)
SNIJDERS_T(1999): (12158)
SNIJDERS_T(1999)6:471 (12862)
SNIJDERS_T(2001): (19101)
SNIJDERS_T(2002):3 (19350)
SNIJDERS_T(2002)3:1 (20770)
SNIJDERS_T(1996)30:405 (24873)
SNIJDERS_T(1992)36:59 (25144)
SNIJDERS_T(1995)5:85 (27592)
SNIJDERS_T(1981): (30409)
SNIJDERS_T(2004): (30411)
SNIJDERS_T(1997): (31163)
SNIJDERS_T(1999)10:27 (32207)
SNIJDERS_T(2003):146 (33445)
SNIJDERS_T(2003): (33446)
SNIJDERS_T(2002)2: (34523)
SNIJDERS_T(2000): (39912)
SNIJDERS_T(1987)9:249 (40361)
SNIJDERS_T(1990)12:539 (45817)
SNIJDERS_T(1990)12:359 (45983)
SNIJDERS_T(1990)7:5 (49341)
SNIJDERS_T(2006):41 (50076)
SNIJDERS_T(2010)32:44 (52488)
SNIJDERS_T(2005)1:215 (57584)
SNIJDERS_L(2014)98:95 (59002)
SNIJDERS_T(2015)44:222 (62378)
SNIJDERS_T(2011)37:131 (62379)
SNIJDERS_L(2015)10:0116881 (64913)
SNIJDERS_T(2008): (65635)
SNIJDERS_T(2016)12:15 (66436)
SNIJDERS_T(2013)35:265 (66437)
SNIJDERS_T(2004):199 (67631)
SNIJDERS_T(2007): (68264)
SNIJDERS_T(2009):5998 (69298)
SNIJDERS_T(1999)22:1 (71503)
SNIJDERS_T(2010)32:1 (71760)
SNIJDERS_T(2011): (77919)
SNIJDERS_T(2010)34:239 (77920)
SNIJDERS_T(2012): (78001)
SNIJDERS_T(2009): (84620)
SNIJDERS_T(2006):281 (93726)
SNIJDERS_T(2010)4:567 (93727)
SNIJDERS_T(0):SOCIAL_NETW_IN_PRESS (95734)
SNIJDERS_A(1992)36:59 (96031)
SNIJDERS_T(2010): (96938)
SNIJDERS_L(2017)48:650 (102435)
SNIJDERS_T(2005)3:1570 (104642)
SNIJDERS_T(2004)168:31 (108065)
SNIJDERS_T(2006):99 (119502)
SNIJDERS_T(1995)3:211 (128424)
SNIJDERS_T(2014): (134327)
SNIJDERS_C(2012)7:1 (135082)
SNIJDERS_L(2017)49:297 (145980)
SNIJDERS_L(2017)32:567 (150179)
SNIJDERS_T(2012)34:289 (154596)
SNIJDERS_T(2017)4:343 (154597)
SNIJDERS_T(2013):130 (170175)
SNIJDERS_T(2011)37:129 (175912)
SNIJDERS_T(2013):252 (177855)
SNIJDERS_T(1993)18:237 (194570)
SNIJDERS_T(1997)456:493 (198340)
```
## Node islands (Vertex weights) 
Vector 
Counted: Operations - Network + Vector - Islands - Vertex weights [10, 200] 
200 - include to the table   

## Final table 
[Table with all values](https://github.com/bavla/SocNet/blob/master/analysis/cite/Table%20with%20all%20groups%20values%20(final).xlsx)   
