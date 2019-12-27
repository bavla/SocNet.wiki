# Key words in coauthorship islands

File Analysis Reduced(2).paj 

We are working with reduced networks     
nAWr x nWKr = AK       
WAr: Rows=70792, Cols=93012       
WKr: Rows=70792, Cols=32409    
Normalized with norm2.mcr   
Transposed nWAr - as 1st   
nWK - as 2nd   
Multiply   
AK    
```
==============================================================================
Info on 2-Mode Network 12. AK (125421)
==============================================================================
Number of vertices (n): 125421
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0             53
Number of lines with value#1              0        2935937
----------------------------------------------------------
Total number of lines                     0        2935990
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------
2-Mode Network: Rows=93012, Cols=32409
Density [2-Mode] = 0.00097398
Average Degree = 46.81815645
```

## Key words for a given island 
Ct` network 
Ct` clustering with islands (58. Islands [Line Weights /Simple] in N25 [2,50] (93012)) 

## Islands with large weights of lines 
Partition - Binarize Partition (mean "Select only authors belonging to given Island") 
```
==============================================================================
33. Binarized C31 [2] (93012)
==============================================================================
Dimension: 93012
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:  

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     92989   99.9753     92989   99.9753 PERSON_B
         1        23    0.0247     93012  100.0000 NEAIGUS_A
 ----------------------------------------------------------------
       Sum     93012  100.0000
```
Constant partiton with 32409 with 1 (as AK 2-Mode Network: Rows=93012, Cols=32409)  
Binarize - 1st    
Constant - 2nd    
Fuse patitions    
```
==============================================================================
35. Fusion of C33 and C34 (125421)
==============================================================================
Dimension: 125421   
The lowest value:  0
The highest value: 2

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     92989   74.1415     92989   74.1415         1
         1        23    0.0183     93012   74.1598       521
         2     32409   25.8402    125421  100.0000     93013
 ----------------------------------------------------------------
       Sum    125421  100.0000
```
Select AK network   
Operations - Extract 1-*  
this network should be used later     
```
Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1        23    0.0709        23    0.0709 NEAIGUS_A
         2     32409   99.9291     32432  100.0000 life
 ----------------------------------------------------------------
       Sum     32432  100.0000
```

Compute WEIGHTED indegree vector. But we have also values on A, we need to set them =0:  
We need to Extract the K part    

Input WEIGHTED degree vector   
Partition   
Vecor+Partition - Extract (take out) 2   

To get labels we need to complete this with vector   
Constant vector of 0 of set A (size of cluster that we search for)   
Constant vector   
Extracted vector    
Fuse vectors   

Vector - Info - we can see the labels (most important keywords for certain island)  

## Islands with largest number of nodes     
Ct` 
Islands [2,50] Partition     
Canonical partition on complete network    

Identify interesting islands. We decided to look at some largest islands. Look at the distribution, and select +M islands. 
Extracted Islands [1-26]      
Drow the islands      
Visually inspected     
Select some - we selected island 1,2,3 [ID of Island]  

- Take the names and extract the island, and look at the key words 
- To look at the Google Scholar - works of some authors from islands and check if they are connected to key words. 

------
TBD:    

We can make 2-mode Ps-cores in AK (groups of authors strongly connected to certain groups of keywords)

Indegree weighted    
2-modes     
Operations - Vector + Partition     
Got Vector     
Created Constant Vector with N of Rows    
Fused   
Inspected    
 
- Get the key words for each cluster and then make clustering 

# Key words in coauthorship islands with WAsr

We are working with reduced networks     
nAWsr x nWKr = AK 
      
WAsr_simpl: Rows=70792, Cols=93011    
WKr: Rows=70792, Cols=32409 (! set all line values = 1) 
Normalize with norm2.mcr   
Transposed nWAsr - as 1st (46. Transpose of N45 [2-Mode] (163803))     
nWK - as 2nd   
Multiply   
AK_new    
```
==============================================================================
Info on 2-Mode Network 46. Transpose of N45 [2-Mode] (163803)
==============================================================================
Number of vertices (n): 163803
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1          13157              0
Number of lines with value#1         202742              0
----------------------------------------------------------
Total number of lines                215899              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------
2-Mode Network: Rows=93011, Cols=70792
```
```
==============================================================================
Info on 2-Mode Network 7. Normalized network N (103201)
==============================================================================
Number of vertices (n): 103201
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1             15              0
Number of lines with value#1        1167651              0
----------------------------------------------------------
Total number of lines               1167666              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=70792, Cols=32409
```
Result - network AK_new
```
==============================================================================
Info on 2-Mode Network 8. AK_new (125420)
==============================================================================
Number of vertices (n): 125420
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0             12
Number of lines with value#1              0        2935974
----------------------------------------------------------
Total number of lines                     0        2935986
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=93011, Cols=32409
```    

## Key words for a given island
We decided to find the islands (Simple Islands, 2-50, = 14236 nodes) for the following known authors: 
```
"BORGATTI_S" - 31 -   13957
"BARABASI_A" - 207 -  13434
"FOWLER_J" - 1475 -  14038
"PATTISON_P" - 2814 -  14235
"ROBINS_G" - 3531  - XX
"EVERETT_M" - 5567  - XX
"SNIJDERS_T - 606 -  13920
529. VALENTE_T -  14233
5544. CONTRACT_N -  13939
```
Partition - Binarize Partition (mean "Select only authors belonging to given Island")
```
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     93007   99.9957     93007   99.9957 #GRANOVET_M
         1         4    0.0043     93011  100.0000 BORGATTI_S
 ----------------------------------------------------------------
       Sum     93011  100.0000
```
Constant partiton with 32409 with 1 (as AK 2-Mode Network: Rows=93012, Cols=32409)
Binarize - 1st
Constant - 2nd
Fuse patitions
```
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     93007   74.1564     93007   74.1564 #GRANOVET_M
         1         4    0.0032     93011   74.1596 BORGATTI_S
         2     32409   25.8404    125420  100.0000 life
 ----------------------------------------------------------------
       Sum    125420  100.0000
```
Select AK network
Operations - Extract 1-*

WEIGHTED Input degree vector
Partition 
Operations
Vecor+Partition - Extract (take out) 2

To get labels we need to complete this with vector   
Constant vector of 0 of set A (size of cluster that we search for)    
Constant vector    
Extracted vector    
Fuse vectors    

Vector - Info - we can see the labels (most important keywords for certain island)

## Additional search 
```
[2-50]
Skvoretz   3532   14156
Wasserman  105    14165
Doreian    1911   14187

Reg Island Wasserman  12563

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1        25                      3.8058   network
         2       216                      1.6586   power
         3       333                      1.6277   exchange
         4        20                      1.5218   social
         5      1881                      1.2301   bias
         6        26                      1.0751   model
         7      6332                      1.0000   correction
         8        95                      0.9204   structure
         9       309                      0.7765   theory
        10      5776                      0.6341   theorem
        11       283                      0.5001   tie
        12        53                      0.4119   structural
        13       480                      0.3972   weak
        14      3510                      0.3905   approximation
        15       314                      0.3905   simulation
        16      1002                      0.3883   dynamic
        17       246                      0.3436   theoretical
        18       472                      0.3371   strength
        19       131                      0.3108   analysis
        20       460                      0.3105   sociology
--------------------------------------------------------
Sum (all values):                        33.5190


      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1        24                      2.4529   network
         2        19                      1.6875   social
         3      6331                      1.0000   correction
         4       130                      0.9414   analysis
         5        25                      0.7270   model
         6        76                      0.5509   graph
         7        72                      0.4818   datum
         8       487                      0.4595   method
         9       332                      0.4457   exchange
        10       651                      0.4319   stochastic
        11        94                      0.4282   structure
        12      1364                      0.3554   statistical
        13      2600                      0.3501   blockmodel
        14      2114                      0.3438   kinship
        15      2063                      0.3308   equivalence
        16        52                      0.3118   structural
        17       394                      0.3079   logit
        18       377                      0.2666   relation
        19       857                      0.2611   triad
        20      2932                      0.2611   census
--------------------------------------------------------
Sum (all values):                        29.1417

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1        24                      6.0097   network
         2        19                      3.7088   social
         3      2063                      1.5308   equivalence
         4        53                      1.4972   evolution
         5       387                      1.4917   journal
         6        52                      1.2177   structural
         7       446                      1.0395   measure
         8        94                      0.9402   structure
         9       126                      0.8107   group
        10      1862                      0.7987   balance
        11       130                      0.6923   analysis
        12      1465                      0.5395   actor
        13      8573                      0.5067   blockmodeling
        14      4463                      0.4917   utility
        15        25                      0.4870   model
        16      1727                      0.4711   generalized
        17      2853                      0.4667   stand
        18      1720                      0.4339   connectivity
        19      2494                      0.4333   ranking
        20      2947                      0.4238   regular
--------------------------------------------------------
Sum (all values):                        48.1875


      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1        64                     30.0225   network
         2        59                     20.1127   social
         3        65                      8.6241   model
         4       170                      7.3574   analysis
         5       116                      6.0054   graph
         6       134                      5.5047   structure
         7       112                      3.1894   datum
         8        92                      3.0265   structural
         9      6371                      3.0000   correction
        10       372                      2.9594   exchange
        11      2103                      2.7971   equivalence
        12       438                      2.6809   random
        13       348                      2.5432   theory
        14       255                      2.5255   power
        15       794                      2.5081   markov
        16        93                      2.4107   evolution
        17       166                      2.2839   group
        18      1404                      2.2531   statistical
        19       527                      2.1939   method
        20       333                      2.1816   dynamics
        21      1767                      1.8844   generalized
        22       427                      1.8226   journal
        23      2282                      1.8012   regression
        24       437                      1.7816   exponential
        25      2640                      1.7772   blockmodel
        26       434                      1.7639   logit
        27      1902                      1.7326   balance
        28      2422                      1.7253   p
        29       486                      1.6844   measure
        30       175                      1.6639   algorithm
        31       788                      1.6584   cluster
        32       106                      1.6381   approach
        33      1505                      1.6222   actor
        34      2423                      1.5873   logistic
        35       417                      1.5509   relation
        36      1667                      1.5398   introduction
        37      1920                      1.5356   bias
        38      1041                      1.5144   dynamic
        39      8613                      1.4467   blockmodeling
        40      1202                      1.4391   friendship
--------------------------------------------------------
Sum (all values):                       371.7399
```

### Keywords for authors in paper on Keywords
Trace: SNA Vlado Batagelj\Final\September 2018\WA new analysis     

- Simple islands for selected authors - network Ct'_Simple islands_selected clusters (70 nodes) - its not what we need for this article, its for the one on Authors       
- Ct'_Simple islands 1-74 (1037 nodes) - network and clustering - largest islands 1-74    

I took:   
- Ct'
- Ct'_Simple islands    

```
\texttt{BARABASI\_A}  207    13434
\texttt{BORGATTI\_S}   31   13957  
\texttt{SNIJDERS\_T}  606    13920
\texttt{CHRISTAKIS\_K} 1522   14038
\texttt{SKVORETZ\_J}  3532     14156
\texttt{WASSERMAN\_S} 105    14165
\texttt{PATTISON\_P}  2814    14235
\texttt{VALENTE\_T}  529      14233
\texttt{DOREIAN\_P}  1911      14187
```
We saved files in May2019

## December 2019 

We looked at the keywords for selected general islands (Ct' netw):    
Wasserman - 12563     
Dunbar - 12370    
Newman - 12648    

Results 
```
205 WASSERMAN 	cluster 12563 
58. Fusion of V57 and V56 (32451)
==============================================================================
Dimension: 32451
The lowest value:                         0.0000
The highest value:                       30.0225

 Highest values: 
 
       Rank    Vertex                       Value   Id
 --------------------------------------------------------
          1        64                     30.0225   network
          2        59                     20.1127   social
          3        65                      8.6241   model
          4       170                      7.3574   analysis
          5       116                      6.0054   graph
          6       134                      5.5047   structure
          7       112                      3.1894   datum
          8        92                      3.0265   structural
          9      6371                      3.0000   correction
         10       372                      2.9594   exchange
         11      2103                      2.7971   equivalence
         12       438                      2.6809   random
         13       348                      2.5432   theory
         14       255                      2.5255   power
         15       794                      2.5081   markov
         16        93                      2.4107   evolution
         17       166                      2.2839   group
         18      1404                      2.2531   statistical
         19       527                      2.1939   method
         20       333                      2.1816   dynamics
         21      1767                      1.8844   generalized
         22       427                      1.8226   journal
         23      2282                      1.8012   regression
         24       437                      1.7816   exponential
         25      2640                      1.7772   blockmodel
         26       434                      1.7639   logit
         27      1902                      1.7326   balance
         28      2422                      1.7253   p
         29       486                      1.6844   measure
         30       175                      1.6639   algorithm
         31       788                      1.6584   cluster
         32       106                      1.6381   approach
         33      1505                      1.6222   actor
         34      2423                      1.5873   logistic
         35       417                      1.5509   relation
         36      1667                      1.5398   introduction
         37      1920                      1.5356   bias
         38      1041                      1.5144   dynamic
         39      8613                      1.4467   blockmodeling
         40      1202                      1.4391   friendship
 --------------------------------------------------------
Sum (all values):                       371.7399
```
```
DUNBAR cluster 12370 

==============================================================================
62. Fusion of V61 and V60 (32425)
==============================================================================
Dimension: 32425
The lowest value:                         0.0000
The highest value:                        3.8037

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1        33                      3.8037   social
         2        38                      3.5974   network
         3       935                      2.9675   size
         4        98                      1.4113   human
         5        67                      1.3099   evolution
         6       588                      1.1697   brain
         7       140                      1.1334   group
         8       941                      0.8999   primate
         9        22                      0.8423   support
        10       532                      0.7868   perspective
        11      2566                      0.7474   constraint
        12      2376                      0.6928   neocortex
        13       279                      0.6889   relationship
        14       318                      0.6129   communication
        15       563                      0.6010   hypothesis
        16       663                      0.5676   evolutionary
        17       333                      0.5519   behavior
        18       938                      0.5212   cooperation
        19        68                      0.5143   cognitive
        20       269                      0.4904   difference
        21      2128                      0.4731   kinship
        22      1374                      0.4383   altruism
        23      1782                      0.4343   bond
        24        71                      0.4021   organization
        25      1975                      0.3956   emotional
        26      1699                      0.3849   female
        27      2219                      0.3777   closeness
        28       144                      0.3644   analysis
        29       422                      0.3575   individual
        30      6248                      0.3495   baboon
        31       624                      0.3484   internet
        32       307                      0.3470   dynamics
        33       108                      0.3438   structure
        34       452                      0.3427   personal
        35      3784                      0.3325   volume
        36       256                      0.3324   world
        37        25                      0.3192   community
        38      1176                      0.3188   friendship
        39       322                      0.3134   theory
        40      1359                      0.3013   society
--------------------------------------------------------
Sum (all values):                        80.0012
```
```
122 NEWMAN 12648 

==============================================================================
66. Fusion of V65 and V64 (32422)
==============================================================================
Dimension: 32422
The lowest value:                         0.0000
The highest value:                       11.2679

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1        35                     11.2679   network
         2        30                      5.0483   social
         3        74                      4.1315   complex
         4       253                      3.8041   world
         5       325                      3.5443   small
         6        87                      2.6843   graph
         7       105                      2.5105   structure
         8       139                      2.4346   web
         9       621                      2.3104   internet
        10        36                      2.2362   model
        11        22                      1.9588   community
        12      1304                      1.8245   degree
        13       409                      1.4609   random
        14       304                      1.3867   dynamics
        15       141                      1.2844   analysis
        16        39                      1.1586   base
        17      2881                      1.0984   sequence
        18      2498                      1.0296   percolation
        19       523                      0.9332   collaboration
        20       698                      0.9187   online
        21        73                      0.8979   centrality
        22       568                      0.7353   science
        23       759                      0.7020   cluster
        24       391                      0.6880   scientific
        25       146                      0.6708   algorithm
        26       172                      0.6657   access
        27       143                      0.6568   spread
        28       150                      0.6480   control
        29      2554                      0.6398   solution
        30       158                      0.6380   scale
        31        83                      0.6231   datum
        32        86                      0.6027   user
        33       319                      0.5970   theory
        34       631                      0.5906   distribution
        35       181                      0.5645   food
        36       153                      0.5631   pattern
        37       100                      0.5616   use
        38       101                      0.5469   service
        39       276                      0.5332   relationship
        40        23                      0.5178   disease
--------------------------------------------------------
Sum (all values):                       141.1980
```