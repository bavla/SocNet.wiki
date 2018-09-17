# Coauthorship network 
for the future analysis we have WAr network (means reduced) 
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
Before the analysis, Simplification is needed: set all line values = 1
= WAr Simpl
```
==============================================================================
Info on 2-Mode Network 11. WAr Simpl (163804)
==============================================================================
Number of vertices (n): 163804
----------------------------------------------------------
                                       Arcs          Edges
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

## 1st Co
### Producing 
Transposed WAr Simpl - as 1st network   
WAr Simpl - as 2nd network  
Multiply  
Delete loops 
Make network symmetric: bidirectional Arcs to Edges [MIN]  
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
Got the network for future analysis = Co_new (

### Most collaborating pairs  
Looked at the line values, have chosen threshold 20   
Removed lines with value lower then 20   
Partition - Indegree   
Operation - Network + Partition   
Got and saved network Co_Pairs.net (47 nodes)   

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
WAr Simpl 
Info - Rows (70792) 
macro2p 
standard norm netw - transpose
newmans norm - 2nd 
multiply 
remove loops
arcs - edges - sum values 
```
==============================================================================
29. Ct` (93012)
==============================================================================
Number of vertices (n): 93012
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0          12540
Number of lines with value#1              0         279232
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
Vector - Generalized cores - sum - all 
Vector - Create partition - Selected thresholds (13) 

```
        1.          1 - BORGATTI_S
         2.          1 - BARABASI_A
         3.          1 - FOWLER_J
         4.          1 - GRABOWSK_A
         5.          1 - CHRISTAK_N
         6.          1 - WANG_Y
         7.          1 - LITWIN_H
         8.          1 - PATTISON_P
         9.          1 - ROBINS_G
        10.          1 - EVERETT_M
        11.          1 - KOSINSKI_R
        12.          1 - AGUILLO_I
        13.          1 - CARMINAT_B
        14.          1 - MA_J
        15.          1 - MEYBODI_M
        16.          1 - REZVANIA_A
        17.          1 - FERRARI_E
        18.          1 - ORTEGA_J
        19.          1 - LISBOA_E
        20.          1 - COUTINHO_C
        21.          1 - POSFAI_M
        22.          1 - STOECKEL_K
```
```
==============================================================================
Vertex Number and its Label
==============================================================================
19. BORGATTI_S - 13957
124. BARABASI_A -  13433
812. FOWLER_J -  14038
826. GRABOWSK_A -  13394
1153. WANG_Y -  14126
1323. LITWIN_H - 6461
1615. PATTISON_P -  14235 
3514. KOSINSKI_R -  13394
6965. AGUILLO_I -  14234
12063. CARMINAT_B -  12248
12261. MA_J - 14126 
12286. MEYBODI_M - 5894
12292. REZVANIA_A - 5894
13733. FERRARI_E -  12248
13956. ORTEGA_J -  14234
SNIJDERS_T (357) -  13922
```
13957,13433,14038,14126,6461,14235,13394,14234,12248,5894,13922

Reasonable criteria to extract
most collaborative
largest islands (simple islands) not composed of simple islands, which are connected to each other  
interesting nodes 

size, shape, weight of lines -> represent some of them 
Distribution 
