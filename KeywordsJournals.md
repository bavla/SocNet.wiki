# Keywords for journals    

We are working with reduced networks       
nJWr x nWKr = JK     

WJsr: Rows=70792, Cols=8943      
WKr: Rows=70792, Cols=32409      
Normalized both with norm2.mcr (choose number of rows = 70792)       
Transposed nWJsr - as 1st     
nWK - as 2nd     
Multiply    
JK     
```
==============================================================================
Info on 2-Mode Network 18. JK_Multiplying N17 * N16 [2-Mode] (41352)
==============================================================================
Number of vertices (n): 41352
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0             14
Number of lines with value#1              0         620133
----------------------------------------------------------
Total number of lines                     0         620147
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=8943, Cols=32409
Density [2-Mode] = 0.00213967
Average Degree = 29.99356742
```
## Chosen journals 
### Social Networks [51]
Partition - Create identity partition [8943]    
Partition - Binarize Partition      
```
==============================================================================
19. Binarized C18 [51] (41352)
==============================================================================
Dimension: 41352
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     41351   99.9976     41351   99.9976 ACTA TROP
         1         1    0.0024     41352  100.0000 #SOC NETWORKS
 ----------------------------------------------------------------
       Sum     41352  100.0000
```
Constant partiton: 32409 with 1 (as JK 2-Mode Network: Rows=8943, Cols=32409)    
Binarize - 1st    
Constant - 2nd    
Fuse patitions     
```
==============================================================================
25. Fusion of C24 and C20 (41352)
==============================================================================
Dimension: 41352
The lowest value:  0
The highest value: 2

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0      8942   21.6241      8942   21.6241 ACTA TROP
         1         1    0.0024      8943   21.6265 #SOC NETWORKS
         2     32409   78.3735     41352  100.0000 life
 ----------------------------------------------------------------
       Sum     41352  100.0000
```
Select JK network    
Operations - Extract 1-*     
this network should be used later     
```
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1         1    0.0031         1    0.0031 #SOC NETWORKS
         2     32409   99.9969     32410  100.0000 life
 ----------------------------------------------------------------
       Sum     32410  100.0000
```
Compute WEIGHTED indegree vector    
We need to Extract the K part:    
Input WEIGHTED degree vector    
Partition    
Vecor+Partition - Extract SubVector (take out) 2    

To get labels we need to complete this with vector:    
Constant vector of 0 of set J (size of cluster that we search for)    
Constant vector    
Extracted vector    
Fuse vectors   

Vector - Info - we can see the labels (most important keywords for certain island)    
```
      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1      8965                     80.4616   network
         2      8960                     48.9783   social
         3      8966                     19.4413   model
         4      9035                     16.7508   structure
         5      9071                     16.3657   analysis
         6      9017                     12.5557   graph
         7      9003                     11.5428   centrality
         8      9223                      9.6468   tie
         9      9013                      8.5549   datum
        10      8993                      8.3412   structural
        11      9379                      6.7409   personal
        12      9156                      6.7131   power
        13      9387                      6.3861   measure
        14      8952                      5.5022   community
        15      8998                      5.4449   organization
        16      9067                      5.3927   group
        17      9339                      5.3734   random
        18      9249                      5.1904   theory
        19      9273                      5.1260   exchange
        20      9245                      5.0863   communication
        21     11004                      5.0530   equivalence
        22     15272                      5.0385   correction
        23      9234                      5.0248   dynamics
        24      8949                      4.9305   support
        25     10103                      4.6783   friendship
        26      9318                      4.5928   relation
        27      9374                      4.2890   effect
        28      9034                      3.9814   role
        29      9331                      3.9413   note
        30      9030                      3.8269   use
--------------------------------------------------------
Sum (all values):                      1132.1667
```

### Selected journals   
```
LECT NOTES COMPUT SC - 577 
SOC NETWORKS - 51 
COMPUT HUM BEHAV
PLOS ONE - 3339
SOC SCI MED
PHYSICA A - 212
PHYS REV E
SOC NETW ANAL MIN
SCIENTOMETRICS
AM J SOCIOL - 23 
J MATH SOCIOL
ANIM BEHAV - 1085
ACAD MANAGE J
```
### LNCS 
```
      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1        17                    133.7777   social
         2        22                    127.8566   network
         3        26                     30.2293   base
         4       128                     26.2529   analysis
         5        74                     23.1342   graph
         6        23                     22.3405   model
         7       122                     19.9326   information
         8       685                     19.4907   online
         9        73                     18.2891   user
        10       126                     18.0402   web
        11         9                     17.5844   community
        12        70                     16.6690   datum
        13        87                     14.9789   use
        14      2188                     14.9197   privacy
        15       133                     11.8789   algorithm
        16      1116                      9.7610   learn
        17        79                      9.6820   influence
        18        88                      9.5126   service
        19       297                      9.4945   networking
        20      2298                      9.0722   detection
        21       904                      8.9043   trust
        22       834                      8.7554   recommendation
        23       289                      8.2151   mobile
        24       549                      8.0529   search
        25        64                      7.9805   approach
        26      1092                      7.8424   media
        27      1050                      7.7627   semantic
        28      1670                      7.5789   mining
        29      9125                      7.5489   twitter
        30        71                      7.3363   application
--------------------------------------------------------
Sum (all values):                      1991.5000
```

### Physica A
```
      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1        22                     31.3976   network
         2        17                     26.2949   social
         3        61                     16.0265   complex
         4        23                     14.2695   model
         5       291                     10.9905   dynamics
         6         9                      7.8218   community
         7        92                      5.6892   structure
         8       130                      5.6236   spread
         9        26                      5.4035   base
        10       240                      5.0177   world
        11       122                      4.2681   information
        12        51                      4.1653   evolution
        13       145                      3.9429   scale
        14       312                      3.8668   small
        15       685                      3.8318   online
        16      2298                      3.5402   detection
        17       128                      3.4912   analysis
        18       146                      3.3722   free
        19        74                      3.2738   graph
        20       143                      3.2399   epidemic
        21       527                      3.2016   diffusion
        22      1293                      3.0552   opinion
        23       317                      3.0089   behavior
        24        60                      2.7643   centrality
        25      1019                      2.7129   game
        26      5804                      2.6598   rumor
        27       133                      2.6145   algorithm
        28      2369                      2.3185   node
        29       431                      2.2702   effect
        30      3285                      2.2489   propagation
--------------------------------------------------------
Sum (all values):                       470.0000
```

### PLos One 
```
      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1        22                     33.6687   network
         2        17                     28.8837   social
         3       291                      7.7329   dynamics
         4       317                      7.3550   behavior
         5        61                      6.9541   complex
         6        23                      6.2050   model
         7         9                      6.0393   community
         8       128                      5.0104   analysis
         9        14                      4.5741   health
        10       504                      4.0371   population
        11       140                      3.7547   pattern
        12        87                      3.7441   use
        13        51                      3.7143   evolution
        14        92                      3.6934   structure
        15       122                      3.6774   information
        16       145                      3.5965   scale
        17        82                      3.5392   human
        18       685                      3.5196   online
        19        26                      3.2497   base
        20       130                      3.2390   spread
        21       329                      3.1964   risk
        22       302                      3.1864   communication
        23        10                      3.1044   disease
        24       209                      2.7954   study
        25       922                      2.7086   cooperation
        26       240                      2.4118   world
        27       147                      2.3582   emergence
        28      9125                      2.2015   twitter
        29        79                      2.0750   influence
        30       136                      2.0716   impact
--------------------------------------------------------
Sum (all values):                       667.0000
```

### Americal Journal of Sociology 
```
      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1        22                      8.5444   network
         2        17                      7.7785   social
         3        23                      3.0574   model
         4        92                      2.4432   structure
         5       280                      1.8205   tie
         6       544                      1.5329   market
         7       291                      1.2604   dynamics
         8        55                      1.1914   organization
         9       213                      1.1189   power
        10       306                      1.0609   theory
        11      1160                      1.0159   friendship
        12       427                      0.9794   family
        13       330                      0.9614   exchange
        14       206                      0.9296   action
        15       317                      0.8719   behavior
        16       477                      0.8073   weak
        17        56                      0.8024   collective
        18      1412                      0.8013   class
        19       469                      0.7803   strength
        20         9                      0.7695   community
        21       240                      0.7671   world
        22       128                      0.7567   analysis
        23       634                      0.7160   culture
        24       117                      0.7036   state
        25        50                      0.6914   structural
        26       527                      0.6909   diffusion
        27        53                      0.6746   industry
        28       276                      0.6480   embeddedness
        29       312                      0.5805   small
        30       407                      0.5781   unit
--------------------------------------------------------
Sum (all values):                       132.0000

```

### Animal Behav
```
      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1        17                      3.9838   social
         2        22                      3.6231   network
         3       317                      2.0308   behavior
         4       124                      1.4271   group
         5        92                      1.4138   structure
         6       291                      1.3927   dynamics
         7       503                      1.2574   association
         8       140                      1.2350   pattern
         9       128                      1.1695   analysis
        10       504                      1.0874   population
        11        51                      1.0206   evolution
        12       908                      0.9795   animal
        13      2676                      0.9346   dominance
        14       919                      0.9012   size
        15      1234                      0.8691   behaviour
        16      1683                      0.8675   female
        17       406                      0.8178   individual
        18        55                      0.8022   organization
        19       735                      0.7789   wild
        20       542                      0.7159   selection
        21      2033                      0.6431   reproductive
        22       925                      0.6024   primate
        23      2456                      0.5953   dolphin
        24      1587                      0.5862   fission
        25       393                      0.5387   interaction
        26       139                      0.5360   transmission
        27      1591                      0.5213   fusion
        28       604                      0.4950   success
        29      3085                      0.4761   macaque
        30       729                      0.4729   male
--------------------------------------------------------
Sum (all values):                       107.0000
```

# TF-IDF Index

## Files preparation

Networks `WKwr.net` and `WJswr.net`   

`WKwr.net`:
```
==============================================================================
Info on 2-Mode Network 2. C:\Mail.Ru Cloud\ANR HSE\ANR Projects\SNA Vlado Batagelj\Final\Obtained networks\Reduced nets\WKwr.net [2-Mode] (103201)
==============================================================================
Number of vertices (n): 103201
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1        1167655              0
Number of lines with value#1             11              0
----------------------------------------------------------
Total number of lines               1167666              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=70792, Cols=32409
Density [2-Mode] = 0.00050894
Average Degree = 22.62896677
```
It turned out the file is not simplified, we changed: 
```
==============================================================================
Setting all Line Values to 1
==============================================================================
 Time spent:  0:00:00

==============================================================================
Info on 2-Mode Network 3. All line values of N2 set to 1 (103201)
==============================================================================
Number of vertices (n): 103201
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines               1167666              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=70792, Cols=32409
Density [2-Mode] = 0.00050894
Average Degree = 22.62896677
```
All degree partition shows there is 1 not connected node: 
```
==============================================================================
1. All Degree Partition of N3 (103201)
==============================================================================
Dimension: 103201
The lowest value:      0
The highest value: 51332

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0         1    0.0010         1    0.0010 HARARY_F(1981)3:29
```

`WJswr`:     
```
==============================================================================
Info on 2-Mode Network 1. C:\Mail.Ru Cloud\ANR HSE\ANR Projects\SNA Vlado Batagelj\Final\Obtained networks\Reduced nets\WJswr.net [2-Mode] (79735)
==============================================================================
Number of vertices (n): 79735
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                 61741              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=70792, Cols=8943
Density [2-Mode] = 0.00009752
Average Degree = 1.54865492
```
All degree partition shows there are some not connected nodes: 
```
==============================================================================
2. All Degree Partition of N1 (79735)
==============================================================================
Dimension: 79735
The lowest value:     0
The highest value: 2009

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0      9426   11.8217      9426   11.8217 STRAUSS_A(1998):
```

## JK network

(WJswr)T x WKwr = JK 

```
==============================================================================
Info on 2-Mode Network 6. JK (41352)
==============================================================================
Number of vertices (n): 41352
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0         486636
Number of lines with value#1              0         133511
----------------------------------------------------------
Total number of lines                     0         620147
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=8943, Cols=32409
Density [2-Mode] = 0.00213967
Average Degree = 29.99356742
```
And here we have 0's again: 
```
==============================================================================
4. All Degree Partition of N6 (41352)
==============================================================================
Dimension: 41352
The lowest value:     0
The highest value: 7435

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0      1976    4.7785      1976    4.7785 degraded
```
We removed all the nodes with 0 values: 
```
==============================================================================
Info on 2-Mode Network 14. JKcleaned (39376)
==============================================================================
Number of vertices (n): 39376
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0         486636
Number of lines with value#1              0         133511
----------------------------------------------------------
Total number of lines                     0         620147
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=8943, Cols=30433
Density [2-Mode] = 0.00227859
Average Degree = 31.49873019

```

## TF 

1) N of times keyword k appears in JOUR
2) Total N of keywords K in JOUR 
Devide 1) / 2)

1. 
We choose #SOC NETWORKS
```
51. #SOC NETWORKS
```
Partition - Create identity partition [8943]
Partition - Binarize Partition
```
==============================================================================
10. Binarized C5 [51] (8943)
==============================================================================
Dimension: 8943
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0      8942   99.9888      8942   99.9888 ACTA TROP
         1         1    0.0112      8943  100.0000 #SOC NETWORKS
 ----------------------------------------------------------------
       Sum      8943  100.0000
```
Constant partiton: 30433 with 1 (as JK 2-Mode Network: Rows=8943, Cols=30433)
Binarize - 1st
Constant - 2nd
Fuse patitions
```==============================================================================
25. Fusion of C10 and C24 (39376)
==============================================================================
Dimension: 39376
The lowest value:  0
The highest value: 2

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0      8942   22.7093      8942   22.7093 ACTA TROP
         1         1    0.0025      8943   22.7118 #SOC NETWORKS
         2     30433   77.2882     39376  100.0000 life
 ----------------------------------------------------------------
       Sum     39376  100.0000
```
Select JK network
Operations - Extract 1-*
`SOC NETWORKS Keyw`
```
==============================================================================
Info on 2-Mode Network 15. SN_keyw (30434)
==============================================================================
Number of vertices (n): 30434
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0           1419
Number of lines with value#1              0           1423
----------------------------------------------------------
Total number of lines                     0           2842
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=1, Cols=30433
Density [2-Mode] = 0.09338547
Average Degree = 0.18676480
```
Weighted Input Degree
Partition into 2 modes 
```
==============================================================================
33. 2-Mode partition of N15 (30434)
==============================================================================
Dimension: 30434
The lowest value:  1
The highest value: 2

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1         1    0.0033         1    0.0033 #SOC NETWORKS
         2     30433   99.9967     30434  100.0000 life
 ----------------------------------------------------------------
       Sum     30434  100.0000
```
Operations -- Vector + Partition - Extract 2 
Operations -- Networks + Partition - Extract 2 

Get **Vector** to be used later 

2) 
`SN_keyw`
Create Indegree partition 
```
==============================================================================
34. Input Degree Partition of N15 (30434)
==============================================================================
Dimension: 30434
The lowest value:     0
The highest value: 2842

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     27591   90.6585     27591   90.6585 lymphatic
         1      2842    9.3382     30433   99.9967 life
      2842         1    0.0033     30434  100.0000 #SOC NETWORKS
 ----------------------------------------------------------------
       Sum     30434  100.0000
```
Create vector -- Constant Vecor:    
Dimetion 30433, constant 2842 

Choose:    
Weighted Indegree 
Constant Vector   
Vectors - Divide = **TF index**  
```
==============================================================================
12. TF (30433)
==============================================================================
Dimension: 30433
The lowest value:                         0.0000
The highest value:                        0.3315

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1        22                      0.3315   network
         2        17                      0.2449   social
         3        23                      0.1101   model
         4       128                      0.0735   analysis
         5        92                      0.0690   structure
         6        74                      0.0605   graph
         7       280                      0.0556   tie
         8        60                      0.0457   centrality
         9        70                      0.0394   datum
        10        50                      0.0380   structural
        11       436                      0.0355   personal
        12       396                      0.0338   random
        13         9                      0.0338   community
        14        55                      0.0331   organization
        15       213                      0.0313   power
        16       291                      0.0306   dynamics
        17         6                      0.0278   support
        18      1160                      0.0271   friendship
        19       317                      0.0267   behavior
        20       444                      0.0257   measure
        21       330                      0.0257   exchange
        22       431                      0.0243   effect
        23       306                      0.0232   theory
        24       569                      0.0225   status
        25       124                      0.0218   group
        26       302                      0.0218   communication
        27        87                      0.0215   use
        28       395                      0.0204   exponential
        29        39                      0.0204   performance
        30      2380                      0.0197   p
--------------------------------------------------------
Sum (all values):                         5.8600
```

## IDF 

1) N of JOURNALS
2) N of journals with keyword k in it 
log of Devide 1) / 2) 

`JKclean`

1.
```
2-Mode Network: Rows=8943, Cols=30433
```
    
2.) Indegree vector 
```
      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1        17                   7435.0000   social
         2        22                   6819.0000   network
         3       128                   3203.0000   analysis
         4        23                   2567.0000   model
         5        87                   2465.0000   use
         6         9                   2461.0000   community
         7       317                   2132.0000   behavior
         8       122                   2096.0000   information
         9       209                   2076.0000   study
        10        14                   2056.0000   health
        11       297                   1991.0000   networking
        12        26                   1960.0000   base
        13      1092                   1870.0000   media
        14         6                   1861.0000   support
        15       302                   1779.0000   communication
        16       685                   1767.0000   online
        17       518                   1637.0000   management
        18       608                   1577.0000   internet
        19       347                   1542.0000   self
        20       136                   1513.0000   impact
        21       387                   1497.0000   research
        22         1                   1479.0000   life
        23        70                   1466.0000   datum
        24       304                   1461.0000   technology
        25       516                   1418.0000   perspective
        26        31                   1411.0000   knowledge
        27       329                   1397.0000   risk
        28        88                   1369.0000   service
        29       306                   1361.0000   theory
        30        39                   1323.0000   performance
--------------------------------------------------------
Sum (all values):                    620147.0000
```

Constant 8943, dimention - 30433     
Divide Constant by Indegree Vector    
Vector - Transform - Ln = **ITF index**    

Choose **TF** and **IDF**, multiply = **TF-IDF**
```
      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1        74                      0.1389   graph
         2        23                      0.1375   model
         3        92                      0.1350   structure
         4       280                      0.1199   tie
         5        60                      0.1015   centrality
         6       396                      0.1002   random
         7        50                      0.0965   structural
         8       436                      0.0912   personal
         9        22                      0.0899   network
        10       395                      0.0809   exponential
        11      2380                      0.0808   p
        12       213                      0.0780   power
        13      2061                      0.0768   equivalence
        14       128                      0.0755   analysis
        15      1160                      0.0740   friendship
        16      1375                      0.0730   accuracy
        17       330                      0.0729   exchange
        18        70                      0.0713   datum
        19       444                      0.0691   measure
        20      2598                      0.0682   blockmodel
        21        55                      0.0678   organization
        22      9480                      0.0643   asterisk
        23       291                      0.0629   dynamics
        24       569                      0.0591   status
        25      1373                      0.0584   informant
        26      2305                      0.0573   mode
        27      1279                      0.0569   generator
        28      1481                      0.0535   core
        29       752                      0.0526   markov
        30       431                      0.0502   effect
--------------------------------------------------------
Sum (all values):                        18.6443
```
### TF-IDF for LNCS 
```
577. #LECT NOTES COMPUT SC
```
```==============================================================================
48. Input Degree Partition of N21 (30434)
==============================================================================
Dimension: 30434
The lowest value:     0
The highest value: 3528

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     26905   88.4044     26905   88.4044 lymphatic
         1      3528   11.5923     30433   99.9967 life
      3528         1    0.0033     30434  100.0000 #LECT NOTES COMPUT SC
 ----------------------------------------------------------------
       Sum     30434  100.0000
```
TF-IDF 
```
Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1        74                      0.1464   graph
         2        26                      0.1407   base
         3        73                      0.1218   user
         4      2188                      0.1172   privacy
         5       126                      0.1038   web
         6       685                      0.1016   online
         7        22                      0.0995   network
         8        70                      0.0994   datum
         9       122                      0.0934   information
        10        23                      0.0902   model
        11       128                      0.0888   analysis
        12       133                      0.0867   algorithm
        13      2298                      0.0777   detection
        14       834                      0.0735   recommendation
        15         9                      0.0713   community
        16        17                      0.0710   social
        17      1050                      0.0696   semantic
        18      1116                      0.0690   learn
        19      1670                      0.0679   mining
        20        87                      0.0654   use
        21       289                      0.0630   mobile
        22       904                      0.0624   trust
        23       125                      0.0623   collaborative
        24       593                      0.0592   visualization
        25        71                      0.0586   application
        26        88                      0.0575   service
        27       549                      0.0561   search
        28        75                      0.0560   query
        29      9125                      0.0554   twitter
        30        62                      0.0553   design
--------------------------------------------------------
Sum (all values):                        19.5058
```
### TF-IDF for PHYSICA A
```
212. PHYSICA A
```
```
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     28916   95.0122     28916   95.0122 life
         1      1517    4.9846     30433   99.9967 support
      1517         1    0.0033     30434  100.0000 PHYSICA A
 ----------------------------------------------------------------
       Sum     30434  100.0000
```
TF-IDF Physica A
```
      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1        61                      0.3674   complex
         2       291                      0.2318   dynamics
         3        23                      0.1761   model
         4       130                      0.1659   spread
         5      5804                      0.1208   rumor
         6        51                      0.1126   evolution
         7       240                      0.1114   world
         8       143                      0.1099   epidemic
         9        92                      0.1084   structure
        10       146                      0.1071   free
        11         9                      0.0978   community
        12       312                      0.0966   small
        13      2369                      0.0931   node
        14      2298                      0.0913   detection
        15        26                      0.0881   base
        16       145                      0.0871   scale
        17       527                      0.0849   diffusion
        18      1293                      0.0844   opinion
        19      1019                      0.0824   game
        20        22                      0.0806   network
        21      3285                      0.0754   propagation
        22        74                      0.0741   graph
        23        24                      0.0712   agent
        24      5365                      0.0701   sir
        25       133                      0.0700   algorithm
        26      9469                      0.0655   spreader
        27       647                      0.0641   evolutionary
        28       147                      0.0640   emergence
        29       122                      0.0612   information
        30       618                      0.0602   distribution
--------------------------------------------------------
Sum (all values):                        14.8126
```

### TF-IDF for PLOS ONE 
```
3339. PLOS ONE
```
```
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     27523   90.4350     27523   90.4350 lymphatic
         1      2910    9.5617     30433   99.9967 life
      2910         1    0.0033     30434  100.0000 PLOS ONE
 ----------------------------------------------------------------
       Sum     30434  100.0000
```
```
      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1       291                      0.0841   dynamics
         2        61                      0.0732   complex
         3       317                      0.0670   behavior
         4       504                      0.0667   population
         5       130                      0.0547   spread
         6        10                      0.0538   disease
         7        51                      0.0510   evolution
         8        14                      0.0490   health
         9        82                      0.0488   human
        10       140                      0.0482   pattern
        11       329                      0.0472   risk
        12        22                      0.0471   network
        13       145                      0.0469   scale
        14        23                      0.0468   model
        15       922                      0.0461   cooperation
        16       139                      0.0445   transmission
        17        95                      0.0414   hiv
        18       147                      0.0402   emergence
        19       143                      0.0397   epidemic
        20        92                      0.0390   structure
        21         9                      0.0359   community
        22       332                      0.0356   infection
        23       919                      0.0348   size
        24       785                      0.0342   sex
        25       138                      0.0331   influenza
        26       188                      0.0330   adult
        27       142                      0.0311   infectious
        28       406                      0.0308   individual
        29       128                      0.0307   analysis
        30      1019                      0.0304   game
--------------------------------------------------------
Sum (all values):                        13.7681
```

### TF-IDF for American Journal of Sociology 
```
23. #AM J SOCIOL
```
```
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     29690   97.5554     29690   97.5554 lymphatic
         1       743    2.4413     30433   99.9967 life
       743         1    0.0033     30434  100.0000 #AM J SOCIOL
 ----------------------------------------------------------------
       Sum     30434  100.0000
```
```
      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1        23                      0.0739   model
         2        92                      0.0659   structure
         3      1160                      0.0588   friendship
         4       291                      0.0554   dynamics
         5       280                      0.0552   tie
         6      1232                      0.0540   segregation
         7      3430                      0.0534   interracial
         8        55                      0.0497   organization
         9       206                      0.0470   action
        10       544                      0.0445   market
        11      1760                      0.0435   racial
        12       330                      0.0420   exchange
        13        53                      0.0419   industry
        14        22                      0.0380   network
        15       117                      0.0374   state
        16        56                      0.0366   collective
        17       407                      0.0364   unit
        18       392                      0.0357   logit
        19       240                      0.0354   world
        20       312                      0.0346   small
        21       276                      0.0338   embeddedness
        22      1201                      0.0336   race
        23       213                      0.0335   power
        24       527                      0.0333   diffusion
        25      1231                      0.0320   job
        26      1412                      0.0314   class
        27       634                      0.0309   culture
        28      1523                      0.0309   intergroup
        29        50                      0.0308   structural
        30       306                      0.0304   theory
--------------------------------------------------------
Sum (all values):                         7.7723
```

### TF-IDF for Animal Behavior 
```
1085. #ANIM BEHAV
```
```
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     29370   96.5039     29370   96.5039 woman
         1      1063    3.4928     30433   99.9967 life
      1063         1    0.0033     30434  100.0000 #ANIM BEHAV
 ----------------------------------------------------------------
       Sum     30434  100.0000
```
```
      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1       735                      0.1059   wild
         2      2676                      0.1033   dominance
         3      2456                      0.1012   dolphin
         4       908                      0.0935   animal
         5      1587                      0.0920   fission
         6       503                      0.0883   association
         7      2033                      0.0865   reproductive
         8      2468                      0.0848   bottle
         9      2467                      0.0824   nose
        10      1683                      0.0806   female
        11       291                      0.0774   dynamics
        12        92                      0.0755   structure
        13       317                      0.0742   behavior
        14       140                      0.0720   pattern
        15       124                      0.0717   group
        16       919                      0.0707   size
        17       925                      0.0692   primate
        18       504                      0.0688   population
        19        51                      0.0675   evolution
        20      1591                      0.0666   fusion
        21      6232                      0.0597   baboon
        22      3085                      0.0597   macaque
        23       406                      0.0563   individual
        24      1234                      0.0562   behaviour
        25       542                      0.0531   selection
        26      1746                      0.0527   tit
        27       729                      0.0524   male
        28      2460                      0.0521   bottlenose
        29      2465                      0.0517   tursiop
        30      1589                      0.0501   reticula
--------------------------------------------------------
Sum (all values):                        12.0405
```

