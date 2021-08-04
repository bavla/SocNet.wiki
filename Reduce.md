# Reduced networks 

## Citation 
CiteN_clean 
```
==============================================================================
Number of vertices (n): 1297133
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines               2753633              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------
Density1 [loops allowed]    = 0.00000164
Density2 [no loops allowed] = 0.00000164
Average Degree = 4.24572191
```
DCn.clu 
```
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0   1226341   94.5424   1226341   94.5424 M NEEDS LATINO YOU 2
         1     70792    5.4576   1297133  100.0000 BAUMEIST_R(1995)117:497
 ----------------------------------------------------------------
       Sum   1297133  100.0000
```
Extract 
CiteR
```
==============================================================================
3. CiteR (70792)
==============================================================================
Number of vertices (n): 70792
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                398199              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------
Density1 [loops allowed]    = 0.00007946
Density2 [no loops allowed] = 0.00007946
Average Degree = 11.24983049
```

## WA
Info: Rows=1297133, Cols=395972   
Make constant partition with the 2nd number (395972) (value = 1)  
Open DC.clu - 1st partition   
Constant partition - 2nd partition   
Fuse partitions   
```
==============================================================================
3. Fusion of C1 and C2 (1693105)
==============================================================================
Dimension: 1693105
The lowest value:  0
The highest value: 2

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0   1226341   72.4315   1226341   72.4315 M NEEDS LATINO YOU 2
         1     70792    4.1812   1297133   76.6127 BAUMEIST_R(1995)117:497
         2    395972   23.3873   1693105  100.0000 PERSON_B
 ----------------------------------------------------------------
       Sum   1693105  100.0000
```
Extract subnetwork according to partition    
```
==============================================================================
Info on 2-Mode Network 2. Extracting N1 according to C3 [1-*] (466764)
==============================================================================
Number of vertices (n): 466764
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1         194228              0
Number of lines with value#1          21673              0
----------------------------------------------------------
Total number of lines                215901              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------
2-Mode Network: Rows=70792, Cols=395972  
Density [2-Mode] = 0.00000770
Average Degree = 0.92509705
```
2-mode partition  
Network - 2-mode networks - Partition into 2 modes 
```
==============================================================================
5. 2-Mode partition of N2 (466764)
==============================================================================
Dimension: 466764
The lowest value:  1
The highest value: 2

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1     70792   15.1666     70792   15.1666 BAUMEIST_R(1995)117:497
         2    395972   84.8334    466764  100.0000 PERSON_B
 ----------------------------------------------------------------
       Sum    466764  100.0000
```
Binarise partition (1) 
```
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0    395972   84.8334    395972   84.8334 PERSON_B
         1     70792   15.1666    466764  100.0000 BAUMEIST_R(1995)117:497
 ----------------------------------------------------------------
       Sum    466764  100.0000
```
Input degree partition   
Max of 2 partitions   
```
==============================================================================
Info on 2-Mode Network 3. Extracting N2 according to C8 [1-*] (163804)
==============================================================================
Number of vertices (n): 163804
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1         194228              0
Number of lines with value#1          21673              0
----------------------------------------------------------
Total number of lines                215901              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=70792, Cols=93012
Density [2-Mode] = 0.00003279
Average Degree = 2.63608947
```
Save as WAr   

## WAr network problem (05.11.2018)
```
#GRANOVET_M(1973)78:1360 (21)
GRANOVET_M
GRANOVET_
```
here is a problem 
```
#WASSERMA_S(1994): (33)
WASSERMA_S
FAUST_K
```
it ok! 
```
#BOYD_D(2007)13:210 (8389)
BOYD_D
ELLISON_N
```
its ok! 

### WAr shrinkning Granovetter 

Read WAr    
Transpose    
Find    
```
GRANOVET_M  - 63
GRANOVET_   - 22953
```
Cluster - Create empty cluster    
Open - Add vertexes   
Cluster - Make partition [dimention - number of authors 93012]   
```
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     93010   99.9978     93010   99.9978         1
         1         2    0.0022     93012  100.0000        63
 ----------------------------------------------------------------
       Sum     93012  100.0000
```
Create Constant partition (70792)
From Cluster - as 1st    
Constant - as 2nd    
Fuse partitions    

Binarize partition (1)
```
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0    163802   99.9988    163802   99.9988 PERSON_B
         1         2    0.0012    163804  100.0000 GRANOVET_M
 ----------------------------------------------------------------
       Sum    163804  100.0000
```
Shrinking  
Transpose network   
Save network    
```
==============================================================================
Info on 2-Mode Network 13. Transpose of N12 [2-Mode] (163803)
==============================================================================
Number of vertices (n): 163803
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1         215897              0
Number of lines with value#1              2              0
----------------------------------------------------------
Total number of lines                215899              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=70792, Cols=93011
Density [2-Mode] = 0.00003279
Average Degree = 2.63608115
```

Saved as WAsr.net (Obtained - Reduced) 


## WK 
Open WKn     
Rows=1297133, Cols=32409      
Constant partition     
Open DCn.clu - 1st partition    
Constant partition - 2nd partition     
Fuse partitions    
```
==============================================================================
3. Fusion of C2 and C1 (1329542)
==============================================================================
Dimension: 1329542
The lowest value:  0
The highest value: 2

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0   1226341   92.2379   1226341   92.2379 M NEEDS LATINO YOU 2
         1     70792    5.3245   1297133   97.5624 BAUMEIST_R(1995)117:497
         2     32409    2.4376   1329542  100.0000 life
 ----------------------------------------------------------------
       Sum   1329542  100.0000
```
Extract subnetwork according to partition
```
2. Extracting N1 according to C3 [1-*] (103201)
==============================================================================
Info on 2-Mode Network 2. Extracting N1 according to C3 [1-*] (103201)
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
2-mode partition
Network - 2-mode networks - Partition into 2 modes
```
==============================================================================
5. 2-Mode partition of N2 (103201)
==============================================================================
Dimension: 103201
The lowest value:  1
The highest value: 2

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1     70792   68.5962     70792   68.5962 BAUMEIST_R(1995)117:497
         2     32409   31.4038    103201  100.0000 life
 ----------------------------------------------------------------
       Sum    103201  100.0000
```
Binarise partition (1)
```
==============================================================================
6. Binarized C5 [1] (103201)
==============================================================================
Dimension: 103201
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     32409   31.4038     32409   31.4038 life
         1     70792   68.5962    103201  100.0000 BAUMEIST_R(1995)117:497
 ----------------------------------------------------------------
       Sum    103201  100.0000
```
Input degree partition    
Binarized partition      
Partition - Max of 2 partitions (First, Second)      
```
==============================================================================
Info on 2-Mode Network 3. Extracting N2 according to C8 [1-*] (103201)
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

## WJ 
Open WJn     
Rows=1297133, Cols=70425       
Make constant partition (70425) with 1       
Open DCn.clu - 1st partition      
Constant partition - 2nd partition     
Fuse partitions     
(Here we take ALL journals - 70425, and only HITS works - 70792)    
```
==============================================================================
11. Fusion of C2 and C10 (1367558)
==============================================================================
Dimension: 1367558
The lowest value:  0
The highest value: 2

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0   1226341   89.6738   1226341   89.6738 M NEEDS LATINO YOU 2
         1     70792    5.1765   1297133   94.8503 BAUMEIST_R(1995)117:497
         2     70425    5.1497   1367558  100.0000 *****
 ----------------------------------------------------------------
       Sum   1367558  100.0000
``` 
Extract subnetwork according to partition (this is a 2-mode network containing hits and all journals)     
```
==============================================================================
Info on 2-Mode Network 5. Extracting N4 according to C11 [1-*] (141217)
==============================================================================
Number of vertices (n): 141217
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1          57671              0
Number of lines with value#1          17262              0
----------------------------------------------------------
Total number of lines                 74933              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------
2-Mode Network: Rows=70792, Cols=70425
Density [2-Mode] = 0.00001503
Average Degree = 1.06124617
```
(Now we need to extract the journals related to hits)       
2-mode partition:              
Network - 2-mode networks - Partition into 2 modes           
```
==============================================================================
13. 2-Mode partition of N5 (141217)
==============================================================================
Dimension: 141217
The lowest value:  1
The highest value: 2

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1     70792   50.1299     70792   50.1299 BAUMEIST_R(1995)117:497
         2     70425   49.8701    141217  100.0000 *****
 ----------------------------------------------------------------
       Sum    141217  100.0000
```
Binarise partition (1) (We mark by "1" the mode of works which will go to our final network)     
```
==============================================================================
14. Binarized C13 [1] (141217)
==============================================================================
Dimension: 141217
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     70425   49.8701     70425   49.8701 *****
         1     70792   50.1299    141217  100.0000 BAUMEIST_R(1995)117:497
 ----------------------------------------------------------------
       Sum    141217  100.0000
```
(Then we need to take only those journals which are related to the hits, and for this we look at their indegree - we will not include the journals with 0 indegree, which appear in cluster "0"; there is no this table below)      
Then we choose:          
Input degree partition as 1st        
Binarized partition as 2nd          
Partition - Max of 2 partitions (First, Second)           
Extract network (we have all hits - 70792 - and only those journals which relate to them - 9219)              
```
==============================================================================
Info on 2-Mode Network 7. Extracting N5 according to C19 [1-*] (80011)
==============================================================================
Number of vertices (n): 80011
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1          57671              0
Number of lines with value#1          17262              0
----------------------------------------------------------
Total number of lines                 74933              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------
2-Mode Network: Rows=70792, Cols=9219
Density [2-Mode] = 0.00011482
Average Degree = 1.87306745
```
Saved as WJsr 

