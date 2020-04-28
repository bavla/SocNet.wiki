[[Previous analysis|CitA_previous]]           

# Paper 

## Analysis in previous version of the article
Which type of analysis is done for the paper (24.04.2020)

`CiteA` (renamed as `ACA`) network:       
* Indegree distribution (Figure 1)      
* Authors with the largest indegree (number of incoming citations) (Table 1)
* Line cut (Figure 4)         

`CiteAn` (renamed as `ACAn`) network:      
* Outdegree distribution (Figure 2)     
* Authors citing others (Table 2) 
* General islands (Figure 5, 6)     

`CiteAnT` (renamed as `TACAn`) network:    
* indegree and outdegree distributions for 10 authors (Figure 3)    

`ACoj(2)` network:    
* Line cut -> Islands (Figure 7)   

## New plan for the analysis (Vlado) 

The most cited authors from CiA and CiA":
* weighted indegree on authors
* draw the distributions (Figure 1)
* largest indegrees in CiA, CiA"  (Table 1)

The most citing authors from ACi and ACi"
* weighted outdegree on authors
* draw the distributions (Figure 2)
* largest outdegrees in ACi, ACi"  (Table 2)

Maybe it would be interesting to consider the average citations
* outdeg(ACi,a) /indeg(WA,a)

Citations among authors from ACiA and ACiA" 
* islands   

Temporal networks - next time. Combine in and out distribution in single figure.

# Analysis 

## Network CiA
Citation of works to authors      
Cleaned networks `WAsrw` and `CiteRw`        

### Network CiA (without normalization) 
CiA = Cite * WA     
`CiteRw` - transform - 1-mode to 2-mode       
Transformed `CiteRw`       
`WAsrw`     
Multiply      
```
==============================================================================
Info on 2-Mode Network 8. CiA (163803)
==============================================================================
Number of vertices (n): 163803
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0         827259
Number of lines with value#1              0          83824
----------------------------------------------------------
Total number of lines                     0         911083
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=70792, Cols=93011
Density [2-Mode] = 0.00013837
Average Degree = 11.12413082
```
Weighted indegree 
```
==============================================================================
10. Weighted Input Degree of N8 CiA (163803)
==============================================================================
Dimension: 163803
The lowest value:                         0.0000
The highest value:                    13996.0000

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1     70914                  13996.0000   NEWMAN_M
         2     70999                   9131.0000   BARABASI_A
         3     70793                   7762.0000   #GRANOVET_M
         4     70878                   7371.0000   BURT_R
         5     71217                   6819.0000   WATTS_D
         6     70897                   6656.0000   WASSERMA_S
         7     72511                   5982.0000   FAUST_K
         8     70823                   5791.0000   BORGATTI_S
         9     71198                   5649.0000   ALBERT_R
        10     70881                   5077.0000   FREEMAN_L
        11     72314                   4562.0000   CHRISTAK_N
        12     72267                   3802.0000   FOWLER_J
        13     72296                   3747.0000   STROGATZ_S
        14     72629                   3581.0000   ELLISON_N
        15     71398                   3513.0000   SNIJDERS_T
        16     71666                   3431.0000   KLEINBER_J
        17     72228                   2950.0000   BOYD_D
        18     71240                   2887.0000   BRASS_D
        19     71801                   2840.0000   GIRVAN_M
        20     73606                   2778.0000   PATTISON_P
        21     89473                   2745.0000   SMITH-LO_L
        22     71172                   2713.0000   MCPHERSO_M
        23     71497                   2534.0000   KRACKHAR_D
        24     73584                   2490.0000   FORTUNAT_S
        25     75311                   2458.0000   COOK_J
        26     71392                   2425.0000   JEONG_H
        27     71180                   2425.0000   WELLMAN_B
        28     76359                   2364.0000   EVERETT_M
        29     71311                   2262.0000   MARSDEN_P
        30     74323                   2124.0000   ROBINS_G
        31     71321                   2114.0000   VALENTE_T
        32     71792                   2078.0000   LESKOVEC_J
        33     70824                   2004.0000   CROSS_R
        34     71434                   1803.0000   BERKMAN_L
        35     70834                   1708.0000   UZZI_B
        36     71391                   1636.0000   HANDCOCK_M
        37     72384                   1629.0000   DUNBAR_R
        38     70832                   1592.0000   ROGERS_E
        39     71511                   1582.0000   KILDUFF_M
        40     71787                   1565.0000   TSAI_W
        41     71754                   1540.0000   SCOTT_J
        42     72271                   1529.0000   BONACICH_P
        43     72500                   1513.0000   JAMES_R
        44     73878                   1502.0000   STEGLICH_C
        45     76500                   1471.0000   VICSEK_T
        46     71061                   1395.0000   LIN_N
        47     72499                   1376.0000   CROFT_D
        48     77641                   1375.0000   FALOUTSO_C
        49     72831                   1370.0000   WANG_Y
        50     73900                   1289.0000   DAVIS_F
        51     73582                   1286.0000   CLAUSET_A
        52     72462                   1273.0000   KRAUSE_J
        53     71638                   1271.0000   POWELL_W
        54     71501                   1267.0000   WHITE_H
        55     70828                   1223.0000   JACKSON_M
        56     71661                   1206.0000   ADAMIC_L
        57     75146                   1205.0000   LABIANCA_G
        58     71802                   1197.0000   LAMBIOTT_R
        59     71778                   1196.0000   MEHRA_A
        60     71626                   1187.0000   IBARRA_H
--------------------------------------------------------
Sum (all values):                   2065354.0000
```
Saved vector as `CiA_weighted indegree.vec` ([file](https://github.com/bavla/SocNet/blob/master/analysis/CiteA/CiA_weighted%20indegree.vec))  
Distribution: 
```
d <- read.csv("./CiA_weighted indegree.vec",header=FALSE,skip=1)$V1
t <- table(d)
head(t)
x <- as.numeric(names(t))
head(x)
length(t)
length(x)
t1 <- t[2:658]
x1 <- x[2:658]
plot(x1,t1,log="xy",xlab='x',ylab='y', main="CiA weighted indegree", pch=16,cex=0.75)
```
[CiA weighted indegree](https://github.com/bavla/SocNet/blob/master/pics/CiA_wi.pdf)
```
len <- length(t)
len
z <- t[len:1]; y <- cumsum(z); z <- y[len:1]
plot(x,z,log="xy",pch=16,cex=0.75,xlab='Degree',ylab='Number', main="CiA network indegree cumulative / logs")
```
[CiA weighted indegree cumulative](https://github.com/bavla/SocNet/blob/master/pics/CiA_wi_cum.pdf)

To compare: CiA weighted outdegree - is the same:
```
==============================================================================
20. Weighted Output Degree of N8 (163803)
==============================================================================
Dimension: 163803
The lowest value:                         0.0000
The highest value:                    13996.0000

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1     70914                  13996.0000   NEWMAN_M
         2     70999                   9131.0000   BARABASI_A
         3     70793                   7762.0000   #GRANOVET_M
         4     70878                   7371.0000   BURT_R
         5     71217                   6819.0000   WATTS_D
         6     70897                   6656.0000   WASSERMA_S
         7     72511                   5982.0000   FAUST_K
         8     70823                   5791.0000   BORGATTI_S
         9     71198                   5649.0000   ALBERT_R
        10     70881                   5077.0000   FREEMAN_L
        11     72314                   4562.0000   CHRISTAK_N
        12     72267                   3802.0000   FOWLER_J
        13     72296                   3747.0000   STROGATZ_S
        14     72629                   3581.0000   ELLISON_N
        15     71398                   3513.0000   SNIJDERS_T
        16     71666                   3431.0000   KLEINBER_J
        17     72228                   2950.0000   BOYD_D
        18     71240                   2887.0000   BRASS_D
        19     71801                   2840.0000   GIRVAN_M
        20     73606                   2778.0000   PATTISON_P
--------------------------------------------------------
Sum (all values):                   2065354.0000
```
**UPD:** I realized what is the problem: I have to extract the vector according to the partition:
```
2. 2-Mode partition of N8 (163803)

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1     70792   43.2178     70792   43.2178 BAUMEIST_R(1995)117:497
         2     93011   56.7822    163803  100.0000 #GRANOVET_M
 ----------------------------------------------------------------
       Sum    163803  100.0000
```
Ectracted the vector `CiA_indegree_A.vec` [(File)](https://raw.githubusercontent.com/bavla/SocNet/master/analysis/CiteA/CiA_indegree_A.vec)      
Distributions in R:     
[(Density plot)](https://github.com/bavla/SocNet/blob/master/pics/CiA_windeg_A.pdf)     
```
# density 
d <- read.csv("./CiA_indegree_A.vec",header=FALSE,skip=1)$V1
t <- table(d)
head(t)
t
x <- as.numeric(names(t))
head(x)
length(t)
length(x)
t1 <- t[2:655]
x1 <- x[2:655]
plot(x1,t1,log="xy",xlab='authors',ylab='citations', main="CiA weighted indegree", pch=16,cex=0.75)
```
[(Cumulative plot) ](https://github.com/bavla/SocNet/blob/master/pics/CiA_windeg_cum.pdf)
```
# cumulative 
len <- length(t)
len
z <- t[len:1]; y <- cumsum(z); z <- y[len:1]
plot(x,z,log="xy",pch=16,cex=0.75,xlab='authors',ylab='citations', main="CiA network weighted indegree cumulative / logs")
```
The partition according to the weighted indegree: 
```
Dimension: 93011
The lowest value:      1
The highest value: 13997

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1     51150   54.9935     51150   54.9935        11
         2     11333   12.1846     62483   67.1781         2
         3      5483    5.8950     67966   73.0731        20
         4      3640    3.9135     71606   76.9866        55
         5      2670    2.8706     74276   79.8572        13
         6      2015    2.1664     76291   82.0236       125
         7      1570    1.6880     77861   83.7116        75
         8      1300    1.3977     79161   85.1093        56
         9      1071    1.1515     80232   86.2608        99
        10       886    0.9526     81118   87.2133        22
        11       706    0.7591     81824   87.9724       108
        12       640    0.6881     82464   88.6605       158
        13       584    0.6279     83048   89.2884        59
        14       531    0.5709     83579   89.8593       148
        15       443    0.4763     84022   90.3356       315
        16       409    0.4397     84431   90.7753       153
        17       350    0.3763     84781   91.1516       180
        18       378    0.4064     85159   91.5580        85
        19       304    0.3268     85463   91.8848        30
        20       279    0.3000     85742   92.1848        70
        21       275    0.2957     86017   92.4805         7
        22       276    0.2967     86293   92.7772        78
        23       253    0.2720     86546   93.0492       276
        24       172    0.1849     86718   93.2341       908
        25       215    0.2312     86933   93.4653        63
        26       227    0.2441     87160   93.7093       464
        27       172    0.1849     87332   93.8943         9
        28       168    0.1806     87500   94.0749       124
        29       161    0.1731     87661   94.2480       225
        30       149    0.1602     87810   94.4082       250
        31       121    0.1301     87931   94.5383       353
        32       137    0.1473     88068   94.6856       358
        33       115    0.1236     88183   94.8092       282
        34       134    0.1441     88317   94.9533        88
        35        99    0.1064     88416   95.0597       691
```
Note: number of citations = partition number - 1 (51150 - 0 citations, 11333 - 1, etc. - checked in R).    

### Network CiA'      
CiA' = Cite * n(WA)      
WAsrw - norm2.mcr - choose number of rows:     
```   
2-Mode Network: Rows=70792, Cols=93011
```
`CiteRw` - transform - 1-mode to 2-mode     
Transformed `CiteRw`     
Normalized `WAsrw`    
Multiply 
```
==============================================================================
Info on 2-Mode Network 7. CiA' (163803)
==============================================================================
Number of vertices (n): 163803
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0          84895
Number of lines with value#1              0         826188
----------------------------------------------------------
Total number of lines                     0         911083
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=70792, Cols=93011
Density [2-Mode] = 0.00013837
Average Degree = 11.12413082
```    
Weighted indegree: 
```
==============================================================================
11. Weighted Input Degree of N7 CiA' (163803)
==============================================================================
Dimension: 163803
The lowest value:                         0.0000
The highest value:                    10552.8833

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1     70914                  10552.8833   NEWMAN_M
         2     70793                   7758.5000   #GRANOVET_M
         3     70878                   6986.3420   BURT_R
         4     70881                   4160.3333   FREEMAN_L
         5     70999                   3892.8994   BARABASI_A
         6     71217                   3783.3333   WATTS_D
         7     70897                   3287.3375   WASSERMA_S
         8     72511                   3039.9208   FAUST_K
         9     70823                   2669.3786   BORGATTI_S
        10     71198                   2519.4417   ALBERT_R
        11     72296                   1997.6667   STROGATZ_S
        12     71666                   1893.4833   KLEINBER_J
        13     72314                   1810.2306   CHRISTAK_N
        14     71311                   1799.7500   MARSDEN_P
        15     73584                   1614.5000   FORTUNAT_S
        16     71497                   1611.9375   KRACKHAR_D
        17     72629                   1565.0000   ELLISON_N
        18     71398                   1536.7065   SNIJDERS_T
        19     72267                   1516.5857   FOWLER_J
        20     70834                   1483.3333   UZZI_B
        21     72228                   1475.0000   BOYD_D
        22     70832                   1469.0000   ROGERS_E
        23     71754                   1468.9402   SCOTT_J
        24     71801                   1381.5000   GIRVAN_M
        25     72271                   1368.5000   BONACICH_P
        26     71180                   1331.4722   WELLMAN_B
        27     71240                   1290.6667   BRASS_D
        28     71321                   1189.2079   VALENTE_T
        29     71626                   1028.6667   IBARRA_H
        30     76359                   1019.8333   EVERETT_M
        31     71061                    984.5000   LIN_N
        32     73606                    960.7018   PATTISON_P
        33     89473                    919.9762   SMITH-LO_L
        34     71172                    904.3333   MCPHERSO_M
        35     70824                    894.1333   CROSS_R
        36     71022                    867.3333   PORTES_A
        37     71787                    861.6167   TSAI_W
        38     71509                    845.6667   HANSEN_M
        39     75311                    819.1429   COOK_J
        40     73881                    809.6667   FRIEDKIN_N
        41     71434                    802.2083   BERKMAN_L
        42     72384                    769.8063   DUNBAR_R
        43     78954                    758.9167   CENTOLA_D
        44     73900                    751.8333   DAVIS_F
        45     71511                    682.9167   KILDUFF_M
        46     71168                    678.0000   FISCHER_C
        47     71982                    677.0000   MOODY_J
        48     71392                    669.7667   JEONG_H
        49     71501                    664.4583   WHITE_H
        50     71792                    658.5667   LESKOVEC_J
        51     71331                    651.0000   BANDURA_A
        52     74323                    641.1836   ROBINS_G
        53     71638                    638.2500   POWELL_W
        54     72027                    634.0000   GOFFMAN_E
        55     70858                    604.0833   GULATI_R
        56     72638                    603.8333   HAYTHORN_C
        57     71489                    596.4920   BREIGER_R
        58     71046                    589.5000   BOURDIEU_P
        59     73775                    584.0000   ZACHARY_W
        60     72336                    573.0000   HEIDER_F
--------------------------------------------------------
Sum (all values):                    796398.0000
```
**OLD: ** Saved vector as `CiA'_weighted indegree.vec` ([file](https://github.com/bavla/SocNet/blob/master/analysis/CiteA/CiA%60_weighted%20indegree.vec))    

### Network CiA"
CiA" = n(Cite) * n(WA)    
`CiteRw` - normalize norm1.mcr + transform - 1-mode to 2-mode      
Transformed normalized `CiteRw`        
Normalized `WAsrw`    
Multiply 
```
==============================================================================
Info on 2-Mode Network 11. CiA" (163803)
==============================================================================
Number of vertices (n): 163803
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0           2547
Number of lines with value#1              0         908536
----------------------------------------------------------
Total number of lines                     0         911083
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=70792, Cols=93011
Density [2-Mode] = 0.00013837
Average Degree = 11.12413082
```
Weighted indegree: 
```
==============================================================================
12. Weighted Input Degree of N11 CiA" (163803)
==============================================================================
Dimension: 163803
The lowest value:                         0.0000
The highest value:                     1143.8985

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1     70914                   1143.8985   NEWMAN_M
         2     70793                    996.2662   #GRANOVET_M
         3     70878                    596.6653   BURT_R
         4     70881                    497.6970   FREEMAN_L
         5     70999                    490.9303   BARABASI_A
         6     70897                    456.2642   WASSERMA_S
         7     71217                    452.2016   WATTS_D
         8     72511                    435.7019   FAUST_K
         9     71198                    309.4133   ALBERT_R
        10     72228                    308.6324   BOYD_D
        11     72629                    299.8637   ELLISON_N
        12     71666                    295.5554   KLEINBER_J
        13     70823                    260.6354   BORGATTI_S
        14     70832                    252.1456   ROGERS_E
        15     72314                    247.5615   CHRISTAK_N
        16     72296                    241.5273   STROGATZ_S
        17     71754                    232.2489   SCOTT_J
        18     72267                    210.7228   FOWLER_J
        19     71180                    174.4286   WELLMAN_B
        20     70817                    167.1746   STRAUSS_A
        21     73584                    165.6650   FORTUNAT_S
        22     72027                    162.5800   GOFFMAN_E
        23     71046                    161.1253   BOURDIEU_P
        24     71801                    151.2604   GIRVAN_M
        25     71022                    150.1712   PORTES_A
        26     71311                    149.4957   MARSDEN_P
        27     71331                    140.2627   BANDURA_A
        28     72059                    137.7208   GIDDENS_A
        29     71434                    137.2144   BERKMAN_L
        30     73144                    130.5576   WENGER_E
        31     72271                    124.3587   BONACICH_P
        32     73900                    123.0938   DAVIS_F
        33     74570                    122.8082   RADLOFF_L
        34     71497                    119.0458   KRACKHAR_D
        35     70834                    118.5253   UZZI_B
        36     71398                    117.9468   SNIJDERS_T
        37     72287                    114.7772   ADOMAVIC_G
        38     76359                    114.2533   EVERETT_M
        39     71321                    112.2580   VALENTE_T
        40     89473                    103.4415   SMITH-LO_L
        41     71172                    101.3550   MCPHERSO_M
        42     71792                    100.0423   LESKOVEC_J
        43     87203                     99.6523   JENKINS_H
        44     71061                     98.3635   LIN_N
        45     74752                     96.8227   KAPLAN_A
        46     81689                     96.1741   HAENLEIN_M
        47     75311                     95.4615   COOK_J
        48     79051                     91.0199   CORBIN_J
        49     70802                     90.0263   COHEN_S
        50     71168                     86.9112   FISCHER_C
        51     77568                     84.9185   VYGOTSKY_L
        52     71663                     84.4331   BLEI_D
        53     71092                     84.2334   CASTELLS_M
        54     71240                     83.7049   BRASS_D
        55     72301                     82.6646   COHEN_J
        56     70824                     81.7317   CROSS_R
        57     73139                     79.9694   PRENSKY_M
        58     72384                     78.9631   DUNBAR_R
        59     75174                     78.3059   JORDAN_M
        60     74432                     78.3059   NG_A
--------------------------------------------------------
Sum (all values):                    108664.0000
```
**OLD:** Saved vector as `CiA"_weighted indegree.vec` ([file](https://github.com/bavla/SocNet/blob/master/analysis/CiteA/CiA%60%60_weighted%20indegree.vec))    

**UPD:** Saved vector according to 2-mode partition [(File) ](https://github.com/bavla/SocNet/blob/master/analysis/CiteA/CiA%60%60_indegree_A.vec)       
[(Density plot)](https://github.com/bavla/SocNet/blob/master/pics/CiA%60%60_windeg.pdf)        
I wanted y scale to be till 1000, but it did not work :( Max on the scale is 500.       
```
install.packages("round")
library(round)
d <- read.csv("./CiA``_indegree_A.vec",header=FALSE,skip=1)$V1
t <- table(d)
head(t)
length (t)
names(t)
x <- as.numeric(names(t))
head(x)
x11 <- round(x, digits = 3)
head(x11)
length(x11)
y <- as.vector(t)
head(y)
length(y)
x1 <- x11[2:18431]
y1 <- y[2:18431]
head(x1)
head(y1)
yt <- c(1,2, 5,10,20,50,100,200,500,1000); yl <- c("1","2","5", "10", "20", "50", "100", "200", "500", "1000")
plot(x1,y1,log="xy",xlab='authors',ylab='citations', main="CiA weighted indegree", pch=16,cex=0.75)
axis(side=2,at=yt, labels=yl)
```
[Cumulative plot](https://github.com/bavla/SocNet/blob/master/pics/CiA%60%60_windeg_cum.pdf)
```
len <- length(t)
len
z <- t[len:1]; y <- cumsum(z); z <- y[len:1]
plot(x,z,log="xy",pch=16,cex=0.75,xlab='authors',ylab='citations', main="CiA`` network weighted indegree cumulative / logs")
```

## Network ACi
ACi =  WA^T * Cite + normalization 

### Network ACi (without normalization)    
ACi =  WA^T * Cite     
`WAsrw` - transpose 2-mode       
Transposed WAsrw      
Cite - 1-mode to 2-mode        
Multiply:    
```
==============================================================================
Info on 2-Mode Network 14. ACi (163803)
==============================================================================
Number of vertices (n): 163803
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0         863449
Number of lines with value#1              0         134978
----------------------------------------------------------
Total number of lines                     0         998427
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=93011, Cols=70792
Density [2-Mode] = 0.00015163
Average Degree = 12.19058259
```
Weighted outdegree
```
==============================================================================
19. Weighted Output Degree of ACi (163803)
==============================================================================
Dimension: 163803
The lowest value:                         0.0000
The highest value:                    15595.0000

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1     93044                  15595.0000   #WASSERMA_S(1994):
         2     93032                  11204.0000   #GRANOVET_M(1973)78:1360
         3     93114                   9065.0000   WATTS_D(1998)393:440
         4     93063                   8122.0000   BARABASI_A(1999)286:509
         5     93040                   7377.0000   FREEMAN_L(1979)1:215
         6     93096                   7056.0000   MCPHERSO_M(2001)27:415
         7    101400                   6674.0000   #BOYD_D(2007)13:210
         8     93038                   5712.0000   BURT_R(1992):
         9     93048                   5036.0000   NEWMAN_M(2003)45:167
        10     93303                   4970.0000   GIRVAN_M(2002)99:7821
        11     93306                   3882.0000   NEWMAN_M(2004)69:026113
        12     93104                   3851.0000   ALBERT_R(2002)74:47
        13    101354                   3559.0000   FORTUNAT_S(2010)486:75
        14     93286                   3446.0000   SCOTT_J(2000):
        15     93430                   3434.0000   CHRISTAK_N(2007)357:370
        16     93036                   3073.0000   BORGATTI_S(2002):
        17     93205                   2881.0000   GRANOVET_M(1985)91:481
        18    101351                   2653.0000   BLONDEL_V(2008):P10008
        19     93886                   2583.0000   HANNEMAN_R(2005):
        20     94983                   2577.0000   NEWMAN_M(2006)103:8577
        21     93039                   2569.0000   FREEMAN_L(1977)40:35
        22     93264                   2558.0000   BLEI_D(2003)3:993
        23     93351                   2351.0000   BERKMAN_L(1979)109:186
        24    101816                   2321.0000   NEWMAN_M(2010):
        25    101914                   2281.0000   CHRISTAK_N(2008)358:2249
        26     93110                   2269.0000   NEWMAN_M(2001)98:404
        27     93308                   2219.0000   PALLA_G(2005)435:814
        28      2039                   2173.0000   WANG_Y
        29       867                   2147.0000   WANG_X
        30    101934                   2147.0000   KAPLAN_A(2010)53:59
--------------------------------------------------------
Sum (all values):                   2446876.0000
```
These are not the citing authors, but works (most cited by the authors?) 

### Network ACi'
ACi' =  n(WA)^T * Cite
```
==============================================================================
Info on 2-Mode Network 18. ACi' (163803)
==============================================================================
Number of vertices (n): 163803
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0          49919
Number of lines with value#1              0         948508
----------------------------------------------------------
Total number of lines                     0         998427
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=93011, Cols=70792
Density [2-Mode] = 0.00015163
Average Degree = 12.19058259
```

### Network ACi"
ACi" =  n(WA)^T * n(Cite)
```
==============================================================================
Info on 2-Mode Network 21. ACi" (163803)
==============================================================================
Number of vertices (n): 163803
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0           1485
Number of lines with value#1              0         996942
----------------------------------------------------------
Total number of lines                     0         998427
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=93011, Cols=70792
Density [2-Mode] = 0.00015163
Average Degree = 12.19058259
```

## Network ACiA
ACiA = WA^T * Cite * WA + normalization    

### Network ACiA   
ACiA = WA^T * Cite * WA      
`WAsrw` and `CiteRw` networks      
Transpose `WAsrw`    
`Cite` - 1-mode to 2-mode    
Multiply (the same as ACi net)       
`WAsrw`        
Multiply     
```
==============================================================================
16. ACiA (93011)
==============================================================================
Number of vertices (n): 93011
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1        1877883              0
Number of lines with value#1         475236              0
----------------------------------------------------------
Total number of lines               2353119              0
----------------------------------------------------------
Number of loops                       11685              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density [loops allowed] = 0.00027200
Average Degree = 50.59872488
```
### Network ACiA'
ACiA' = n(WA)^T * Cite * n(WA) = ACi' * n(WA)   
```
==============================================================================
19. ACiA' (93011)
==============================================================================
Number of vertices (n): 93011
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1          16860              0
Number of lines with value#1        2336259              0
----------------------------------------------------------
Total number of lines               2353119              0
----------------------------------------------------------
Number of loops                       11685              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density [loops allowed] = 0.00027200
Average Degree = 50.59872488
```

### Network ACiA"
ACiA" =  n(WA)^T * n(Cite) * n(WA) = ACi" * n(WA)
``` 
==============================================================================
22. ACiA" (93011)
==============================================================================
Number of vertices (n): 93011
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1            703              0
Number of lines with value#1        2352416              0
----------------------------------------------------------
Total number of lines               2353119              0
----------------------------------------------------------
Number of loops                       11685              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density [loops allowed] = 0.00027200
Average Degree = 50.59872488
```