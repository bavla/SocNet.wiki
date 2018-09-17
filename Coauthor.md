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
16. Co_new (93012)
==============================================================================
Number of vertices (n): 93012
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0         251440
Number of lines with value#1              0          40332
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
Got the network for future analysis = Co_new

### Most collaborating pairs  
Looked at the line values, have chosen threshold 20   
Removed lines with value lower then 20   
Partition - Indegree   
Operation - Network + Partition   
Got and saved network Co_Pairs.net (47 nodes)   

## 2nd Cn 
Macro for network is norm2.mcr wWhen we use it, we should choose the number of rows, which is in our case (70792)   
- Select: Transposed Network as 1st netw   (from 1st netw - Transposed WAr Simpl) 
- Select: Normalized Network N as 2nd netw (by norm2.mcr) 
Networks - Multiply Networks
-> Cn
```
==============================================================================
10. Cn (93012)
==============================================================================
Number of vertices (n): 93012
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1           9210              0
Number of lines with value#1         667346              0
----------------------------------------------------------
Total number of lines                676556              0
----------------------------------------------------------
Number of loops                       93012              0
Number of multiple lines                  0              0
----------------------------------------------------------
Density [loops allowed] = 0.00007820
Average Degree = 14.54771427
```

### Collaborativeness index 
move the diagonal of Cn to a vector (get loops) = total contribution (in sense of fractional approach)  
```
==============================================================================
22. Total contribution (93012)
==============================================================================
Dimension: 93012
The lowest value:                         0.0079
The highest value:                      126.6439

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1      2039                    126.6439   WANG_Y
         2       867                     98.1635   WANG_X
         3      4204                     97.7171   CHEN_Y
         4      1037                     94.4992   ZHANG_Y
         5      4692                     91.2658   LIU_Y
         6       215                     85.6072   LI_Y
         7      3557                     85.2785   ZHANG_J
         8      3077                     83.1227   LI_J
         9       882                     81.6722   WANG_H
        10       803                     79.2968   LEE_J
        11      5840                     77.4610   LI_X
        12       982                     74.9424   LEE_S
        13       771                     72.8416   WANG_J
        14      2719                     70.5825   KIM_J
        15      1055                     65.1341   CHEN_H
        16      3900                     64.2472   LIU_J
        17      3817                     61.4511   WANG_L
        18     14209                     59.5294   ZHANG_X
        19      2749                     57.7679   KIM_H
        20        86                     55.7338   BURT_R
        21      3814                     54.0982   ZHANG_Z
        22      3580                     53.9214   CHEN_C
        23      3584                     51.9278   LIU_X
        24      1965                     51.4290   WU_J
        25      6272                     51.1730   WANG_S
        26      1175                     50.9889   WANG_C
        27        87                     50.7532   CHEN_L
        28      9183                     50.6584   LI_H
        29       122                     50.0167   NEWMAN_M
        30      3391                     49.4898   CHEN_X
        31      7864                     49.1012   JUNG_J
        32       434                     47.9155   KIM_S
        33      5282                     47.8651   ZHANG_L
        34      2939                     47.0504   KIM_Y
        35      5844                     46.3858   YANG_J
        36      1911                     46.1875   DOREIAN_P
        37       774                     46.0288   CHEN_J
        38      1017                     44.6334   WANG_W
        39      1677                     44.3685   CHEN_W
        40      3556                     43.9575   WANG_Z
        41      5600                     43.6040   LI_Z
        42        95                     41.9385   PARK_H
        43      6906                     41.2250   LI_C
        44      2008                     41.2143   LIU_H
        45      4075                     41.1250   ZHANG_H
        46      3574                     40.5198   ZHANG_C
        47      3816                     40.2577   LIU_L
        48      1592                     40.0230   DUNBAR_R
        49      4266                     39.5945   WU_Y
        50      9845                     39.5476   YANG_Y
--------------------------------------------------------
Sum (all values):                     70748.0000

```
self-sufficiency [v] = total [v] (total contribution) / indegree [v] (author`s N of works) 
I had a code, rewrote it:
```
select the WAr Simpl
Network/Create Vector/Centrality/Degree/Input
Network/2-Mode Network/Partition into 2 Modes
select the 2-Mode partition
Operations/Vector+Partition/Extract SubVector [2]
File/Vector/Change Label [author's total N of works]
- select the Total contribution vector as First
- select the author's total N of works vector as Second
Vectors/Divide (First/Second)
File/Vector/Change Label [self-sufficiency]
```
collaborativeness = 1 - self-sufficiency
```
select the Collaboration Cn network
Vector/Create Constant Vector [OK]
   Constant [1.0000] vector (93012) - по 1.0000 
select the self-sufficiency vector as Second
Vectors/Subtract (First-Second) (1 - self-suff. = collaborativeness]
File/Vector/Change Label [collaborativeness]
```
Ordering
```
Order by Total contribution:
select the Total contribution vector
Vector/Make Permutation - те, у кого больше, оказались с самыми высокими значениями permutation, поэтому: 
Permutation/Mirror Permutation - сделали их на первых местах 
Operations/Network+Permutation/Reorder Network - по этому permutation изменили порядок сети 
File/Network/Change Label: Reordered Collaboration 2 [Cn]]
Operations/Vector+Permutation/Reorder Vector - изменили порядок вектора self-contribution 
File/Vector/Change Label [Ordered self-contribution]
...
select the author's total vector 
Operations/Vector+Permutation/Reorder Vector - то же самое с вектором  author's total N of works 
File/Vector/Change Label [Ordered total N]
...
select the collaborativeness vector 
Operations/Vector+Permutation/Reorder Vector
File/Vector/Change Label [Ordered collaborativness]
...
the result is a table of 
- ordered total contribution 
- ordered total N of works 
- ordered collaborativeness
Save them as vectors 
Save the reordered network    
Insert into Excel 
```
Made a table with all nodes
Excluded Chinese authors, made table for the rest ones (total (co-author in so many papers) + collaborativeness) - order  by fractional contribution to the field  
[table Collaborativeness](https://github.com/bavla/SocNet/blob/master/analysis/collaboration/Collaborativeness%20table.xlsx)

## 4th Ct`
Idea for analysis: Look at the structure, PS-cores and Islands 

Chjose WAr Simpl 
Info - Rows (70792) 
play macro2p.mcr (Newman`s normalization)    
= Normalized 2-mode network N`   

Standard Normalized netw N - Transpose - > Transposed norm netw N - as 1st network (from the Cn) 
Newmans norm (Normalized 2-mode network N`) - as 2nd network 
Multiply 
```
==============================================================================
14. Multiplying N13 * N12 [1-Mode] (93012)
==============================================================================
Number of vertices (n): 93012
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1           7788              0
Number of lines with value#1         668768              0
----------------------------------------------------------
Total number of lines                676556              0
----------------------------------------------------------
Number of loops                       93012              0
Number of multiple lines                  0              0
----------------------------------------------------------
Density [loops allowed] = 0.00007820
Average Degree = 14.54771427
```
Remove loops
Arcs -> Edges - Bidirectional only - SUM values
-> got the Ct` network  
```
==============================================================================
Ct` (93012)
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

### Generalized cores 
Network - Create Vector - Generalized cores - Sum - All 
```
21. All Sum Pcore of N16 (93012)
```
Vector - Make partition - by intervals - Selected thresholds (13) 
?? How we have chosen this threshold? 

### Islands
Line Islands (Simple) [5, 50] 
Canonical partition 
```
==============================================================================
9. Canonized [Decreasing frequencies] C8 (93012)
==============================================================================
Dimension: 93012
The lowest value:     0
The highest value: 2195

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     78785   84.7041     78785   84.7041 PERSON_B
         1        35    0.0376     78820   84.7418 HORTON_D
         2        23    0.0247     78843   84.7665 NEAIGUS_A
         3        21    0.0226     78864   84.7891 SIMON_C
         4        19    0.0204     78883   84.8095 D'AMATO_M
         5        18    0.0194     78901   84.8288 ALAMSYAH_A
         6        18    0.0194     78919   84.8482 GROSSO_G
         7        17    0.0183     78936   84.8665 MASSEY_D
         8        17    0.0183     78953   84.8847 BERTOLI_M
         9        17    0.0183     78970   84.9030 CAVUS_N
        10        16    0.0172     78986   84.9202 HAGGLUND_K
        11        16    0.0172     79002   84.9374 GUTMAN_I
        12        16    0.0172     79018   84.9546 MONTES_F
        13        15    0.0161     79033   84.9708 KLEIN_M
        14        15    0.0161     79048   84.9869 SAFAR_M
        15        15    0.0161     79063   85.0030 LITWIN_H
        16        15    0.0161     79078   85.0191 HOLZNER_B
        17        15    0.0161     79093   85.0353 MORELLI_M
        18        15    0.0161     79108   85.0514 TORRE_I
        19        15    0.0161     79123   85.0675 BENCIC_A
        20        15    0.0161     79138   85.0836 ABDO_A
...
```
Select Islands 1-74 (incl. freq. 12) = 1037 nodes 
Can inspect them later (saved as Ct`_Islands(1-74). 

Another thing to do - at first delete the week (or not strong enough) ties from Ct`, and then make clusters.
? Look at the line values, select treshold
? Delete all line values lower then...
? Partotion - Degree - All 
? Network - Extract Subnetwork 
? Delete links between components 
? Simple Islands 

Also we can find some interesting nodes:
? How we got this list? We should count the islands before? 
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
Then we need to find the number of clusters these authors belong to: 
Info - Vertex label -> Vertex Number 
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
Extract these clusters: 
13957,13433,14038,14126,6461,14235,13394,14234,12248,5894,13922

-----
For future analysis: need to find reasonable criteria to extract
- most collaborative
- largest islands (simple islands) not composed of simple islands, which are connected to each other  
- interesting nodes    
- size, shape, weight of lines -> represent some of them    

Add distribution of Islands    
