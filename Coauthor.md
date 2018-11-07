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

Choose WAr Simpl     
Info - Rows (70792)      
play macro2p.mcr (Newman`s normalization)      
We got Normalized 2-mode network N`   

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
Vector - Make partition - by intervals - Selected thresholds (8) 
Looked at line values 
This procedure was not so good according to Chinese group 

### Islands   
Line Islands (Simple) [2, 50]    
We got huge number of Islands (14 222), looked at them 
We can extract some islands:

1. look at the largest islands 
Visualy inspect and select the interesting ones
Canonical partition 
Select Islands 1-73 (incl. freq. 12) = 1022 nodes        
Can inspect them later - saved as Ct`_Islands(1-73) + partition           
```
1,2,9,8,11,10,12,17,13,16,18,14,24,26,23,25,22,40,42,37,48,27,31,29,28,44,43,39,62,51,65,72,54,64,53,61,66,69,68,59,58
```
2nd try 
```
1,2,9,8,11,10,13,16,18,14,26,23,25,22,40,42,48,27,31,29,28,44,43,39,62,51,65,72,54,64,53,61,66,69,68,59,58,32,57,60
```
Saved       
Ct`_Islands simple (1-73)_chosen clusters.net               
Ct` Islands (1-73)_chosen clusters.clu          

2. Islands with the most important links (largest weights) 
Identified edges with the largest value of the weights    
Identify corresponding islands    
Look at the End points of these islands       
Partition - Identify the corresponding island number       
Number of Islands ID - Extract them    

Find some names by looking at the Line values - we`ve chosen [7.5]   
Network - Transform - Remove lines with values - Lower then [7.5]    
Make partition - centrality - all 
Extract network               
Save as network, so that we can look at the names    

Make Islands of Ct` - Line weights (Simple) [2, 50]    
Extract the Islands and saved (Operations - Network + Partition)      

Look at the Network and Partition: search for the surnames from network in the network (Info - Vertex label to Vertex Number), and then open the partition and search manualy for the associated clusters numbers.      
New list
```
 1 "BORGATTI_S"  19    13946
 2 "BARABASI_A"   124   13381
 3 "LATKIN_C"     304   13431
 4 "FOWLER_J"    812    14024
 5 "GRABOWSK_A"   826   13418
 6 "CHRISTAK_N"  844    14024
 7 "WANG_Y"   1152     14112
 8 "LITWIN_H"     1319     6439
 9 "DAVEY-RO_M"   1587   13431
10 "PATTISON_P"   1610   14221
11 "ROBINS_G"     1995   14221
12 "CHEN_K"    2773    14210
13 "EVERETT_M" 3101    13946
14 "KOSINSKI_R"   3510   13418
15 "STEINHAU_H"  4451     1409
16 "KIMURA_M"   4545      3956
17 "SAITO_K"      4546     3956
18 "ARENTZE_T"    4719   14031
19 "METZKE_C"  4757     1409
20 "SHEN_H"   4797     14210 
21 "AGUILLO_I" 6957   14220
22 "CARMINAT_B"  12051   8394
23 "MA_J" 12249         14112
24 "MEYBODI_M"    12274    5875
25 "REZVANIA_A" 12280    5875
26 "FERRARI_E" 13717      8394
27 "ORTEGA_J"     13940   14220
28 "TIMMERMA_H"   15323   14031
29 "LISBOA_E"     18052   14222
30 "COUTINHO_C"  18053  14222
31 "POSFAI_M"    33030    13381
32 "STOECKEL_K"  35719   6439
+
SNIJDERS_T   357    13916
```
Extract these clusters as a line: 
```
1409, 3956, 5875, 6439, 8394, 13381, 13418, 13431,  13916, 13946, 14024, 14031, 14112, 14210, 14220, 14221, 14222

```

Saved as Ct`_largest line weights.net


The idea of the analysis: need to find reasonable criteria to extract
- most collaborative 
- largest islands (simple islands)   
- interesting nodes    
- size, shape, weight of lines -> represent some of them    

3. Another thing to do - at first delete the week (or not strong enough) ties from Ct`, and then make clusters - was wrong. 
----- 
For large islands - we can look at AK network (keywords which are used by the certain authors) 

## WAsr 
Shrunk reduced network 
```
==============================================================================
Info on 2-Mode Network 6. C:\Mail.Ru Cloud\ANR HSE\ANR Projects\SNA Vlado Batagelj\Final\Obtained networks\Reduced nets\WAsr.net [2-Mode] (163803)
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
Simplification 
```
==============================================================================
Setting all Line Values to 1
==============================================================================
 Time spent:  0:00:00

==============================================================================
Info on 2-Mode Network 7. All line values of N6 set to 1 (163803)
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
Density [2-Mode] = 0.00003279
Average Degree = 2.63608115
```
## 1 Co 
### Producing 
Transposed WAr Simpl - as 1st network
WAr Simpl - as 2nd network
Multiply
```
==============================================================================
9. Multiplying N8 * N7 [1-Mode] (93011)
==============================================================================
Number of vertices (n): 93011
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1         564734              0
Number of lines with value#1         111819              0
----------------------------------------------------------
Total number of lines                676553              0
----------------------------------------------------------
Number of loops                       93011              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density [loops allowed] = 0.00007820
Average Degree = 14.54780617
```
Delete loops     
Make network symmetric: bidirectional Arcs to Edges [MIN]    
```
==============================================================================
11. Co (93011)
==============================================================================
Number of vertices (n): 93011
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0         251440
Number of lines with value#1              0          40331
----------------------------------------------------------
Total number of lines                     0         291771
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density1 [loops allowed]    = 0.00006745
Density2 [no loops allowed] = 0.00006745
Average Degree = 6.27390309
```
### Most collaborating pairs
Looked at the line values, have chosen threshold 20
Removed lines with value lower then 20
Partition - Indegree
Operation - Network + Partition
Got and saved network CoN_Pairs.net (47 nodes) (folder C:\Mail.Ru Cloud\ANR HSE\ANR Projects\SNA Vlado Batagelj\Final\September 2018\WA new analysis) 

### 2nd Cn
Macro for network is norm2.mcr 
When we use it, we should choose the number of rows, which is in our case (70792)

Select: Transposed Network as 1st netw (from 1st netw - Transposed WAr Simpl)
Select: Normalized Network N as 2nd netw (by norm2.mcr) 
Networks - Multiply Networks -> Cn
```
==============================================================================
15. Cn (93011)
==============================================================================
Number of vertices (n): 93011
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1           9207              0
Number of lines with value#1         667346              0
----------------------------------------------------------
Total number of lines                676553              0
----------------------------------------------------------
Number of loops                       93011              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density [loops allowed] = 0.00007820
Average Degree = 14.54780617
```
### Collaborativeness index
move the diagonal of Cn to a vector (get loops) = total contribution (in sense of fractional approach)
```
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
Vector/Create Constant Vector 
   Constant [1.0000] vector (93011) - по 1.0000 
select the self-sufficiency vector as Second
Vectors/Subtract (First-Second) (1 - self-suff. = collaborativeness]
File/Vector/Change Label [collaborativeness]
```
Ordering

```
Order by Total contribution:
select the Total (self) contribution vector
Vector/Make Permutation - те, у кого больше, оказались с самыми высокими значениями permutation, поэтому: 
Permutation/Mirror Permutation - сделали их на первых местах 
Operations/Network+Permutation/Reorder Network - по этому permutation изменили порядок сети 
File/Network/Change Label: Reordered Collaboration 2 [Cn]]
Operations/Vector+Permutation/Reorder Vector - изменили порядок вектора self-contribution 
File/Vector/Change Label [Ordered self-contribution]
...
select the author's total N of works vector 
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
## 4th Ct`
Choose WAr Simpl 
Info - Rows (70792)
play macro2p.mcr - 70792 (Newmans normalization) We got Normalized 2-mode network N

Standard Normalized netw N - Transpose - > Transposed norm netw N - as 1st network (from the Cn)    
Newmans norm (Normalized 2-mode network N`) - as 2nd network   
Multiply   
```
==============================================================================
19. Multiplying N18 * N17 [1-Mode] (93011)
==============================================================================
Number of vertices (n): 93011
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1           7785              0
Number of lines with value#1         668768              0
----------------------------------------------------------
Total number of lines                676553              0
----------------------------------------------------------
Number of loops                       93011              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density [loops allowed] = 0.00007820
Average Degree = 14.54780617
```
Remove loops
Arcs -> Edges - Bidirectional only - SUM values
-> got the Ct` network
```
==============================================================================
21. Ct` (93011)
==============================================================================
Number of vertices (n): 93011
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0          12540
Number of lines with value#1              0         279231
----------------------------------------------------------
Total number of lines                     0         291771
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density1 [loops allowed]    = 0.00006745
Density2 [no loops allowed] = 0.00006745
Average Degree = 6.27390309
```
### Islands
* Line islands [5, 50] = 2638 islands 
```
==============================================================================
17. Canonized [Decreasing frequencies] C16 (93011)
==============================================================================
Dimension: 93011
The lowest value:     0
The highest value: 2638

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     72525   77.9746     72525   77.9746 PERSON_B
         1        50    0.0538     72575   78.0284 KNOKE_D
         2        47    0.0505     72622   78.0789 PESCOSOL_B
         3        45    0.0484     72667   78.1273 BIONDI_M
         4        42    0.0452     72709   78.1725 GALASKIE_J
         5        41    0.0441     72750   78.2166 LAMBIOTT_R
         6        40    0.0430     72790   78.2596 EKLUND_M
         7        39    0.0419     72829   78.3015 LATORA_V
         8        38    0.0409     72867   78.3423 VOS_E
         9        37    0.0398     72904   78.3821 ROSENTHA_C
        10        37    0.0398     72941   78.4219 HASHEMI_A
        11        35    0.0376     72976   78.4595 DUNBAR_R
        12        35    0.0376     73011   78.4972 WALKER_L
        13        35    0.0376     73046   78.5348 HORTON_D
        14        34    0.0366     73080   78.5714 GILBERT_C
        15        34    0.0366     73114   78.6079 WANG_H
        16        34    0.0366     73148   78.6445 ACKERMAN_D
        17        32    0.0344     73180   78.6789 OLSON_M
        18        31    0.0333     73211   78.7122 CARLEY_K
        19        30    0.0323     73241   78.7444 PEIRCE_R
        20        29    0.0312     73270   78.7756 HASHEMI_S
        21        29    0.0312     73299   78.8068 WANG_B
        22        28    0.0301     73327   78.8369 KHAN_R
        23        28    0.0301     73355   78.8670 MAGEDANZ_T
        24        26    0.0280     73381   78.8950 HEER_J
        25        26    0.0280     73407   78.9229 SCHARF_T
        26        26    0.0280     73433   78.9509 LEVITT_M
        27        26    0.0280     73459   78.9788 RAZ_O
        28        25    0.0269     73484   79.0057 JENSEN_S
        29        25    0.0269     73509   79.0326 HELGESON_V
        30        25    0.0269     73534   79.0595 AHO_A
        31        25    0.0269     73559   79.0863 PARK_H
        32        25    0.0269     73584   79.1132 RIVA_G
        33        24    0.0258     73608   79.1390 BURT_R
        34        24    0.0258     73632   79.1648 STEFANID_A
        35        24    0.0258     73656   79.1906 KORFIATI_N
        36        24    0.0258     73680   79.2164 WALLACE_M
        37        23    0.0247     73703   79.2412 PALAU_J
        38        23    0.0247     73726   79.2659 CASTELLA_J
        39        23    0.0247     73749   79.2906 DAPPORTO_L
        40        23    0.0247     73772   79.3153 NEAIGUS_A
        41        22    0.0237     73794   79.3390 LAKEY_B
        42        22    0.0237     73816   79.3627 RAGHURAM_P
        43        22    0.0237     73838   79.3863 MAURER_H
        44        22    0.0237     73860   79.4100 BURTON_L
        45        22    0.0237     73882   79.4336 JONES_J
        46        22    0.0237     73904   79.4573 CASTRO_L
        47        22    0.0237     73926   79.4809 KLEIN_M
        48        22    0.0237     73948   79.5046 BLOOMQUI_K
        49        22    0.0237     73970   79.5282 JOSHI_Y
        50        21    0.0226     73991   79.5508 BISCHOF_G
        51        21    0.0226     74012   79.5734 GLICK_W
        52        21    0.0226     74033   79.5960 BANSAL_N
        53        21    0.0226     74054   79.6185 TORRE_I
        54        21    0.0226     74075   79.6411 CHAKRABO_S
        55        21    0.0226     74096   79.6637 FUDGE_H
        56        21    0.0226     74117   79.6863 LINK_K
        57        21    0.0226     74138   79.7089 FINSET_A
        58        21    0.0226     74159   79.7314 RAHMAN_M
        59        21    0.0226     74180   79.7540 PATTICHI_C
        60        21    0.0226     74201   79.7766 CARLSSON_M
        61        21    0.0226     74222   79.7992 SIMON_C
        62        20    0.0215     74242   79.8207 GREENFIE_P
        63        20    0.0215     74262   79.8422 THOMSON_M
        64        20    0.0215     74282   79.8637 KNOWLTON_A
        65        20    0.0215     74302   79.8852 PETER_J
        66        20    0.0215     74322   79.9067 LEIMEIST_J
        67        20    0.0215     74342   79.9282 TIMKO_C
        68        20    0.0215     74362   79.9497 BALANDIN_S
        69        20    0.0215     74382   79.9712 HAGHDOOS_A
        70        20    0.0215     74402   79.9927 LI_Y
        71        20    0.0215     74422   80.0142 BERG_D
```

Line Islands (Simple) [2, 50]
* Largest islands 
* Islands with the most important links (largest weights) 

### Situation on Granovetter 
Collaborativeness:   
```
511 GRANOVET_M     8.833333333      11      0.196969697
15640 GRANOVET_     1               2       0.500000000
```
changed to 
```
429	#GRANOVET_M	9.833333333	  11	         0.106060606
```

[[Coauthorship+Keywords|CoauthKeys]]