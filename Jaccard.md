# Bibliographic Coupling - Jaccard for Jornals 
Chapter 2 - p.56   
CiteR    
Play macro BiCon.mcr    
Number of nodes - 70792  

C = n(WA)T * S * n(WA)
Jaccard - 0.1 line cut   
size stays the same, do not delete isolates

## 1st try 
WJsr - norm2 (70792) 
Transpose   

Jaccard
1-mode to 2-mode   

Multiply 
```
==============================================================================
Info on 2-Mode Network 6. 2-Mode Network obtained from N2 (141584)
==============================================================================
Number of vertices (n): 141584
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0         135524
Number of lines with value#1              0       21098116
----------------------------------------------------------
Total number of lines                     0       21233640
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------
2-Mode Network: Rows=70792, Cols=70792
Density [2-Mode] = 0.00423698
Average Degree = 299.94406148
==============================================================================
Multiplying networks
==============================================================================
 Working...
 Lines around vertices in input networks sorted in ascending order.
 Sorting lines........   9.42% finished. Time spent: 0:00:53
 Sorting lines........  18.84% finished. Time spent: 0:02:38
 Sorting lines........  28.26% finished. Time spent: 0:04:35
 Sorting lines........  37.68% finished. Time spent: 0:06:52
 Sorting lines........  47.10% finished. Time spent: 0:10:52
 Sorting lines........  56.51% finished. Time spent: 0:15:26
 Sorting lines........  65.93% finished. Time spent: 0:21:21
 Sorting lines........  75.35% finished. Time spent: 0:26:39
 Sorting lines........  84.77% finished. Time spent: 0:32:39
 Sorting lines........  94.19% finished. Time spent: 0:40:38
 Sorting lines........ 100.00% finished. Time spent: 0:47:06
 Sorting lines........ 100.00% finished. Time spent: 0:00:00
  100.00% finished.
 Time spent:  0:47:34
==============================================================================
Multiplying networks
==============================================================================
 Working...
 Lines around vertices in input networks sorted in ascending order.
 Sorting lines........ 100.00% finished. Time spent: 0:00:00
 Sorting lines........  18.29% finished. Time spent: 0:05:24
 Sorting lines........  36.59% finished. Time spent: 0:10:11
 Sorting lines........  54.88% finished. Time spent: 0:15:01
 Sorting lines........  73.17% finished. Time spent: 0:19:23
 Sorting lines........  91.46% finished. Time spent: 0:24:34
 Sorting lines........ 100.00% finished. Time spent: 0:26:51
  100.00% finished.
 Time spent:  0:38:42
```
Multiplied netw - Arcs to Edges (Bidirectional only - sum) 
Save 
Delete loops   
Cut at the level 300 for arcs (600 for edges) 
Got the network of 34 nodes     
Multiply by 0.01   
Save   

## 2nd try 
same but   
Jaccard - Cut at the level 0.2
Multiply 
Cut 200

##3rd try 
same but 
Jaccard - Cut at the level 0.085
Multiply 
Cut 500, 550, 600 

all saved at SNA Vlado Batagelj\Final\September 2018\Jaccard     

# Bibliographic Coupling - Jaccard for Authors

