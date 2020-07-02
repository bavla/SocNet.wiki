# WKbm
```
==============================================================================
Info on 2-Mode Network 8. WKbm (45460)
==============================================================================
Number of vertices (n): 45460
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                414526              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=27067, Cols=18393
Density [2-Mode] = 0.00083264
Average Degree = 18.23695557
```
Indegree 
```
==============================================================================
3. Input Degree of N8 (45460)
==============================================================================
Dimension: 45460
The lowest value:                         0.0000
The highest value:                    18833.0000

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1     27084                  18833.0000   social
         2     27089                  17626.0000   network
         3     27195                   3690.0000   analysis
         4     27090                   3357.0000   model
         5     27076                   3123.0000   community
         6     27081                   2940.0000   health
         7     27073                   2665.0000   support
         8     27154                   2412.0000   use
         9     27384                   2342.0000   behavior
        10     27189                   2221.0000   information
        11     27093                   1942.0000   base
        12     27276                   1805.0000   study
        13     27364                   1796.0000   networking
        14     27193                   1766.0000   web
        15     27068                   1699.0000   life
        16     27098                   1645.0000   knowledge
        17     27369                   1621.0000   communication
        18     27159                   1561.0000   structure
        19     27752                   1557.0000   online
        20     27396                   1470.0000   risk
        21     27585                   1464.0000   management
        22     27494                   1315.0000   family
        23     27122                   1306.0000   organization
        24     27358                   1305.0000   dynamics
        25     27371                   1277.0000   technology
        26     27155                   1277.0000   service
        27     27414                   1276.0000   self
        28     27675                   1256.0000   internet
        29     27141                   1250.0000   graph
        30     27106                   1239.0000   performance
--------------------------------------------------------
Sum (all values):                    414526.0000
```
# KK network 

## KK regular 

WKbm        
Transpose, choose as 1st netw       
WKl - choose as 2nd         
Multiply    
```
==============================================================================
12. Multiplying N11 * N8 [1-Mode] (18393)
==============================================================================
Number of vertices (n): 18393
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1        1753938              0
Number of lines with value#1         804369              0
----------------------------------------------------------
Total number of lines               2558307              0
----------------------------------------------------------
Number of loops                       18393              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density [loops allowed] = 0.00756219
Average Degree = 278.18267819
```   
Loops are the same as WK indegree    
Arcs to Edges -- Bidirected only, MIN -- Remove loops   
`KK_regBM`
```
==============================================================================
14. KK_regBM (18393)
==============================================================================
Number of vertices (n): 18393
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0         872563
Number of lines with value#1              0         397394
----------------------------------------------------------
Total number of lines                     0        1269957
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density1 [loops allowed]    = 0.00750782
Density2 [no loops allowed] = 0.00750823
Average Degree = 138.09133910
```

Reduction: 
Line values 
```
==============================================================================
14. KK_regBM (18393)
==============================================================================
Lowest value of line:               1.00000000
Highest value of line:          15268.00000000

         Line Values                                   Frequency       Freq%      CumFreq  CumFreq%
---------------------------------------------------------------------------------------------------
 (                       ...                1.0000]       872563     68.7081       872563   68.7081
 (                1.0000 ...              392.4615]       397121     31.2704      1269684   99.9785
 (              392.4615 ...              783.9231]          204      0.0161      1269888   99.9946
 (              783.9231 ...             1175.3846]           39      0.0031      1269927   99.9976
 (             1175.3846 ...             1566.8462]           14      0.0011      1269941   99.9987
 (             1566.8462 ...             1958.3077]            7      0.0006      1269948   99.9993
 (             1958.3077 ...             2349.7692]            3      0.0002      1269951   99.9995
 (             2349.7692 ...             2741.2308]            3      0.0002      1269954   99.9998
 (             2741.2308 ...             3132.6923]            2      0.0002      1269956   99.9999
 (             3132.6923 ...             3524.1539]            0      0.0000      1269956   99.9999
 (             3524.1539 ...             3915.6154]            0      0.0000      1269956   99.9999
 (             3915.6154 ...             4307.0769]            0      0.0000      1269956   99.9999
 (             4307.0769 ...             4698.5385]            0      0.0000      1269956   99.9999
 (             4698.5385 ...             5090.0000]            0      0.0000      1269956   99.9999
 (             5090.0000 ...             5481.4615]            0      0.0000      1269956   99.9999
 (             5481.4615 ...             5872.9231]            0      0.0000      1269956   99.9999
 (             5872.9231 ...             6264.3846]            0      0.0000      1269956   99.9999
 (             6264.3846 ...             6655.8462]            0      0.0000      1269956   99.9999
 (             6655.8462 ...             7047.3077]            0      0.0000      1269956   99.9999
 (             7047.3077 ...             7438.7692]            0      0.0000      1269956   99.9999
 (             7438.7692 ...             7830.2308]            0      0.0000      1269956   99.9999
 (             7830.2308 ...             8221.6923]            0      0.0000      1269956   99.9999
 (             8221.6923 ...             8613.1539]            0      0.0000      1269956   99.9999
 (             8613.1539 ...             9004.6154]            0      0.0000      1269956   99.9999
 (             9004.6154 ...             9396.0769]            0      0.0000      1269956   99.9999
 (             9396.0769 ...             9787.5385]            0      0.0000      1269956   99.9999
 (             9787.5385 ...            10179.0000]            0      0.0000      1269956   99.9999
 (            10179.0000 ...            10570.4615]            0      0.0000      1269956   99.9999
 (            10570.4615 ...            10961.9231]            0      0.0000      1269956   99.9999
 (            10961.9231 ...            11353.3846]            0      0.0000      1269956   99.9999
 (            11353.3846 ...            11744.8462]            0      0.0000      1269956   99.9999
 (            11744.8462 ...            12136.3077]            0      0.0000      1269956   99.9999
 (            12136.3077 ...            12527.7692]            0      0.0000      1269956   99.9999
 (            12527.7692 ...            12919.2308]            0      0.0000      1269956   99.9999
 (            12919.2308 ...            13310.6923]            0      0.0000      1269956   99.9999
 (            13310.6923 ...            13702.1539]            0      0.0000      1269956   99.9999
 (            13702.1539 ...            14093.6154]            0      0.0000      1269956   99.9999
 (            14093.6154 ...            14485.0769]            0      0.0000      1269956   99.9999
 (            14485.0769 ...            14876.5385]            0      0.0000      1269956   99.9999
 (            14876.5385 ...            15268.0000]            1      0.0001      1269957  100.0000
---------------------------------------------------------------------------------------------------
  Total                                                  1269957    100.0000
```
Remove lines with values lower then (500)     
Got the network of 99 nodes     
![KK_regBM Link cut Picture](https://github.com/bavla/SocNet/blob/master/comparison/KK_regBM_LineCut.png) 

Islands [2,100]: 1 island of 100, and others are of 2 nodes. 
Picture is almost the same.  

## KK norm 
WKbm - Normalize with macro norm2.mcr (27,067)  
Transpose Normalized network     

Select Transposed normalized as 1st     
Select Normalized as 2nd        
Multiply      
```
==============================================================================
25. Multiplying N24 * N23 [1-Mode] (18393)
==============================================================================
Number of vertices (n): 18393
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0              0
Number of lines with value#1        2558307              0
----------------------------------------------------------
Total number of lines               2558307              0
----------------------------------------------------------
Number of loops                       18393              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density [loops allowed] = 0.00756219
Average Degree = 278.18267819
```
In our paper, Towards a systematic description of the field using keywords analysis: main topics in social networks, we used fractional approach (norm2.mcr; not Newman), and the loops were deleted and bidirected arcs were transformed to edges (with the SUMMATION of the arc weights). We also excluded the keywords "social", "network", and "analysis" from the network. 

Arcs to Edges -- Bidirected only, SUM     
Get Loops + 30 
```
      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1        17                    167.8328   social
         2        22                    166.4917   network
         3       128                     26.2232   analysis
         4         9                     19.9095   community
         5        23                     19.4855   model
         6       297                     19.2574   networking
         7       126                     13.4064   web
         8        87                     13.0863   use
         9        26                     12.8783   base
        10       122                     12.8041   information
        11        74                     12.3949   graph
        12         6                     12.0035   support
        13       685                     11.9685   online
        14        14                     11.1536   health
        15        92                     11.0400   structure
        16       302                      9.9237   communication
        17       209                      8.8204   study
        18        70                      8.6751   datum
        19        61                      8.3859   complex
        20        31                      8.1883   knowledge
        21       317                      8.0915   behavior
        22       240                      7.9496   world
        23       608                      7.9369   internet
        24       306                      7.8849   theory
        25        88                      7.8057   service
        26       518                      7.1976   management
        27       291                      7.1706   dynamics
        28         1                      7.0578   life
        29       427                      6.6607   family
        30        55                      6.6442   organization
--------------------------------------------------------
Sum (all values):                      2364.2553
```  
Remove loops  
`KK_normBM`
```
==============================================================================
27. KK_normBM (18393)
==============================================================================
Number of vertices (n): 18393
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0              0
Number of lines with value#1              0        1269957
----------------------------------------------------------
Total number of lines                     0        1269957
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density1 [loops allowed]    = 0.00750782
Density2 [no loops allowed] = 0.00750823
Average Degree = 138.09133910
```

### KK norm with all words
I decided to start from Islands    
Islands [2,100]: 80 islands
```
         1       100    0.5437     18225   99.0866 life
         2         4    0.0217     18229   99.1084 pleasure
         3         3    0.0163     18232   99.1247 screen
         4         3    0.0163     18235   99.1410 muscular
         5         3    0.0163     18238   99.1573 unique
         6         3    0.0163     18241   99.1736 disadvantaged
         7         3    0.0163     18244   99.1899 progressive
         8         3    0.0163     18247   99.2062 lankan
         9         3    0.0163     18250   99.2225 smallpox
        10         3    0.0163     18253   99.2388 look
```
Others are pairs of keywords. 
The picture of the main island looks very similar to the line cut:       
![KK norm BM Main island picture](https://github.com/bavla/SocNet/blob/master/comparison/KK_normBM_MainIsland.png)

### KK norm with some words excluded 
17. social        
22. network    
128. analysis       
Removed them, the new network is:  
```
==============================================================================
30. KK_normBM_SNAdel (18390)
==============================================================================
Number of vertices (n): 18390
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0              0
Number of lines with value#1              0        1235209
----------------------------------------------------------
Total number of lines                     0        1235209
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------
```
Islands [2,100]: 270 islands, from 37 - 260 are pairs.      
```
         1       100    0.5438     17807   96.8298 life
         2         6    0.0326     17813   96.8624 century
         3         5    0.0272     17818   96.8896 monkey
         4         4    0.0218     17822   96.9114 pleasure
         5         4    0.0218     17826   96.9331 trade
         6         4    0.0218     17830   96.9549 medieval
         7         4    0.0218     17834   96.9766 mary
         8         4    0.0218     17838   96.9984 net
         9         3    0.0163     17841   97.0147 unique
        10         3    0.0163     17844   97.0310 collective
        11         3    0.0163     17847   97.0473 resemblance
        12         3    0.0163     17850   97.0636 representation
        13         3    0.0163     17853   97.0799 screen
        14         3    0.0163     17856   97.0962 gss
        15         3    0.0163     17859   97.1126 progressive
        16         3    0.0163     17862   97.1289 manufacture
        17         3    0.0163     17865   97.1452 disadvantaged
        18         3    0.0163     17868   97.1615 corporate
        19         3    0.0163     17871   97.1778 way
        20         3    0.0163     17874   97.1941 drift
        21         3    0.0163     17877   97.2104 construct
        22         3    0.0163     17880   97.2268 lankan
        23         3    0.0163     17883   97.2431 idea
        24         3    0.0163     17886   97.2594 muscular
        25         3    0.0163     17889   97.2757 cp
        26         3    0.0163     17892   97.2920 urbanisation
        27         3    0.0163     17895   97.3083 southwest
        28         3    0.0163     17898   97.3246 tax
        29         3    0.0163     17901   97.3409 smallpox
        30         3    0.0163     17904   97.3573 history
        31         3    0.0163     17907   97.3736 issue
        32         3    0.0163     17910   97.3899 court
        33         3    0.0163     17913   97.4062 fairness
        34         3    0.0163     17916   97.4225 tie
        35         3    0.0163     17919   97.4388 look
        36         3    0.0163     17922   97.4551 false
```
Main island (100 nodes): 
![KK_norm_BM_SNAdel Main Island](https://github.com/bavla/SocNet/blob/master/comparison/KK_normBM_SNAdel_MainIsland.png)
Other islands 2-36 (115 nodes):      
![KK_norm_BM_SNAdel Islands](https://github.com/bavla/SocNet/blob/master/comparison/KK_normBM_SNAdel_Islands.png) 
It seems like this approach with SNA keywords deleted is much better. We can see different topics as well: social networking cites (social media, internet technologies), information retrieval, support, network structure (including complex, large scale, random networks), graph (measures, centrality, betweenness), education, health (HIV, drug). 
