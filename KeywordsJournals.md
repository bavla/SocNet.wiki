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
Constant partiton: 32409 with 1 (as JK 2-Mode Network: Rows=8943, Cols=32409)
Binarize - 1st
Constant - 2nd
Fuse patitions
```
==============================================================================
12. Fusion of C10 and C11 (41352)
==============================================================================
Dimension: 41352
The lowest value:  0
The highest value: 2

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0      8942   21.6241      8942   21.6241         1
         1         1    0.0024      8943   21.6265        51
         2     32409   78.3735     41352  100.0000      8944
 ----------------------------------------------------------------
       Sum     41352  100.0000
```
Select JK network
Operations - Extract 1-*
`SOC NETWORKS Keyw`
```
==============================================================================
Info on 2-Mode Network 9. Extracting N6 according to C12 [1-*] (32410)
==============================================================================
Number of vertices (n): 32410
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

2-Mode Network: Rows=1, Cols=32409
Density [2-Mode] = 0.08769169
Average Degree = 0.17537797
```
Weighted Input Degree
Partition into 2 modes 
Operations -- Vector + Partition - Extract 2 
Operations -- Networks + Partition - Extract 2 
```
==============================================================================
13. Extracting from C12 vertices determined by C12 [1-*] (32410)
==============================================================================
Dimension: 32410
The lowest value:  1
The highest value: 2

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1         1    0.0031         1    0.0031 #SOC NETWORKS
         2     32409   99.9969     32410  100.0000 life
 ----------------------------------------------------------------
       Sum     32410  100.0000
```
**Vector** to be used later 

2) 
`SOC NETWORKS Keyw`
Create Indegree partition 
```
==============================================================================
16. Input Degree Partition of N9 (32410)
==============================================================================
Dimension: 32410
The lowest value:     0
The highest value: 2842

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     29567   91.2280     29567   91.2280 lymphatic
         1      2842    8.7689     32409   99.9969 life
      2842         1    0.0031     32410  100.0000 #SOC NETWORKS
 ----------------------------------------------------------------
       Sum     32410  100.0000
```
Create vector -- Constant Vecor: 
Dimetion 32409, constant 2842 

Choose:    
Weighted Indegree 
Constant Vector   
Vectors - Divide = **TF index**  
```
==============================================================================
6. Divide V4 by V5 (32409)
==============================================================================
Dimension: 32409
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

Arithmetic mean:                          0.0002
Standard deviation:                       0.0027
```

## IDF 

1) N of JOURNALS
2) N of journals with keyword k in it 
log of Devide 1) / 2) 


1.) 8943 journals      
2.) `JK` - Indegree partition      
```
==============================================================================
17. Input Degree Partition of N6 (41352)
==============================================================================
Dimension: 41352
The lowest value:     0
The highest value: 7435

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0      1976    4.7785      1976    4.7785 degraded
```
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
```