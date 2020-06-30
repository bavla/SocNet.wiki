# WKbm net 
We used `WKwr2` - reduced network without multiple lines. 
```
==============================================================================
Info on 2-Mode Network 2. C:\Mail.Ru Cloud\ANR HSE\ANR Projects\SNA Vlado Batagelj\Final\Obtained networks\Reduced nets\WKwr2.net [2-Mode] (103201)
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
```
Partition - Binarize partition [1894-2012]
```
==============================================================================
6. Binarized C1 [1894-2012] (70792)
==============================================================================
Dimension: 70792
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     43725   61.7655     43725   61.7655      8241
         1     27067   38.2345     70792  100.0000         1
 ----------------------------------------------------------------
       Sum     70792  100.0000
```
Create constant partition of 32409 [1]      
Fuse partitions    
```
==============================================================================
7. Fusion of C6 and C3 (103201)
==============================================================================
Dimension: 103201
The lowest value:  0
The highest value: 2

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     43725   42.3688     43725   42.3688      8241
         1     27067   26.2275     70792   68.5962         1
         2     32409   31.4038    103201  100.0000     70793
 ----------------------------------------------------------------
       Sum    103201  100.0000
```
Operations - Network + Partition - Extract subnetwork [1-*]
```
==============================================================================
Info on 2-Mode Network 6. Extracting N2 according to C7 [1-*] (59476)
==============================================================================
Number of vertices (n): 59476
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                414526              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=27067, Cols=32409
Density [2-Mode] = 0.00047255
Average Degree = 13.93926962
```
Choose network - 2-mode networks - Partition into 2 modes
```
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1     27067   45.5091     27067   45.5091 BAUMEIST_R(1995)117:497
         2     32409   54.4909     59476  100.0000 life
 ----------------------------------------------------------------
       Sum     59476  100.0000
```
Binarise partition [1]
```
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     32409   54.4909     32409   54.4909 life
         1     27067   45.5091     59476  100.0000 BAUMEIST_R(1995)117:497
 ----------------------------------------------------------------
       Sum     59476  100.0000
```
Input degree partition    
Choose Binarized partition     
Partitions - Max of 2 partitions (First, Second)    
Operations - Network + Partition - Extract subnetwork [1-*]
```
==============================================================================
Info on 2-Mode Network 8. Extracting N6 according to C13 [1-*] (45460)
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
`WKbm.net`

# WAbm net 
We used `WAsrw` - reduced shrunk network without multiple lines. 
```
==============================================================================
Info on 2-Mode Network 5. C:\Mail.Ru Cloud\ANR HSE\ANR Projects\SNA Vlado Batagelj\Final\Obtained networks\Reduced nets\WAsrw.net [2-Mode] (163803)
==============================================================================
Number of vertices (n): 163803
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                215899              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=70792, Cols=93011
```
Choose Binarized partition [1894-2012]
Create constant partition of 93011 [1]      
Fuse partitions  
```
==============================================================================
17. Fusion of C6 and C16 (163803)
==============================================================================
Dimension: 163803
The lowest value:  0
The highest value: 2

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     43725   26.6937     43725   26.6937 BARNES_R(2017)43:37
         1     27067   16.5241     70792   43.2178 BAUMEIST_R(1995)117:497
         2     93011   56.7822    163803  100.0000 #GRANOVET_M
 ----------------------------------------------------------------
       Sum    163803  100.0000
```
Operations - Network + Partition - Extract subnetwork [1-*]
```
==============================================================================
Info on 2-Mode Network 9. Extracting N5 according to C17 [1-*] (120078)
==============================================================================
Number of vertices (n): 120078
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                 75340              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=27067, Cols=93011
Density [2-Mode] = 0.00002993
Average Degree = 1.25485101
```
Choose network - 2-mode networks - Partition into 2 modes
```
==============================================================================
19. 2-Mode partition of N9 (120078)
==============================================================================
Dimension: 120078
The lowest value:  1
The highest value: 2

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1     27067   22.5412     27067   22.5412 BAUMEIST_R(1995)117:497
         2     93011   77.4588    120078  100.0000 #GRANOVET_M
 ----------------------------------------------------------------
       Sum    120078  100.0000
```
Binarise partition [1]
```
==============================================================================
20. Binarized C19 [1] (120078)
==============================================================================
Dimension: 120078
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     93011   77.4588     93011   77.4588 #GRANOVET_M
         1     27067   22.5412    120078  100.0000 BAUMEIST_R(1995)117:497
 ----------------------------------------------------------------
       Sum    120078  100.0000
```
Input degree partition    
Choose Binarized partition     
Partitions - Max of 2 partitions (First, Second)    
Operations - Network + Partition - Extract subnetwork [1-*]
```
==============================================================================
Info on 2-Mode Network 10. Extracting N9 according to C23 [1-*] (68024)
==============================================================================
Number of vertices (n): 68024
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                 75340              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=27067, Cols=40957
Density [2-Mode] = 0.00006796
Average Degree = 2.21510055
```
`WAbm.net`

# Year 
`yearR.clu`      
Binarized partition [`894-2012]      
Partitions - Extract Subpartition (Second from First) [1]      
`yearBM.clu`    