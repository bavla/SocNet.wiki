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

