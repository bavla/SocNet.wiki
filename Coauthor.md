# Coauthorship network 
Simplification: set all line values = 1 
## 1st Co
```
==============================================================================
Info on 2-Mode Network 3. WAr (163804)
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
```
==============================================================================
5. Co (93012)
==============================================================================
Number of vertices (n): 93012
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1         510762              0
Number of lines with value#1         165794              0
----------------------------------------------------------
Total number of lines                676556              0
----------------------------------------------------------
Number of loops                       93012              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density [loops allowed] = 0.00007820
Average Degree = 14.54771427
```
delete loops  
make network symmetric   
```
==============================================================================
7. Bidirected Arcs to Edges (MIN) of N6 (93012)
==============================================================================
Number of vertices (n): 93012
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0         226243
Number of lines with value#1              0          65529
----------------------------------------------------------
Total number of lines                     0         291772
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density1 [loops allowed]    = 0.00006745
Density2 [no loops allowed] = 0.00006745
Average Degree = 6.27385714
```
### 10 most collaborating pairs
Looked at the line values, have chosen threshold 25 
Removed lines with value lower then 25 
Partition - Indegree 
Operation - Network + Partition 
## 2n Cn 
norm2p - (70792)    
### Collaborativeness index 
move the diagonal of Cn to a vector = total contribution   
self-sufficiency [v] = total [v] / indegree [v]
collaborativeness = 1 - self-sufficiency

Total: 
exclude Chinese 
make table for the rest (total (co-author in so many papers) + collaborativeness) - 200 nodes   
order  by fractional contribution to the field  

## 4rd Ct`
Look at the structure, PS-cores and Islands 
