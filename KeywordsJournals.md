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
