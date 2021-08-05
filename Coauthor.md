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
## Islands
### Line islands 
[5, 50] = 2638 islands    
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

### Line Islands (Simple) 
[2, 50]  
```
==============================================================================
21. Canonized [Decreasing frequencies] C20 (93011)
==============================================================================
Dimension: 93011
The lowest value:      0
The highest value: 14236

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     47446   51.0112     47446   51.0112 BAUMEIST_R
         1        35    0.0376     47481   51.0488 HORTON_D
         2        23    0.0247     47504   51.0735 NEAIGUS_A
         3        21    0.0226     47525   51.0961 SIMON_C
         4        19    0.0204     47544   51.1165 D'AMATO_M
         5        18    0.0194     47562   51.1359 ALAMSYAH_A
         6        18    0.0194     47580   51.1552 GROSSO_G
         7        17    0.0183     47597   51.1735 CAVUS_N
         8        17    0.0183     47614   51.1918 BERTOLI_M
         9        17    0.0183     47631   51.2101 MASSEY_D
        10        16    0.0172     47647   51.2273 GUTMAN_I
        11        16    0.0172     47663   51.2445 HAGGLUND_K
        12        16    0.0172     47679   51.2617 MONTES_F
        13        15    0.0161     47694   51.2778 HOLZNER_B
        14        15    0.0161     47709   51.2939 SAFAR_M
        15        15    0.0161     47724   51.3101 LITWIN_H
        16        15    0.0161     47739   51.3262 MORELLI_M
        17        15    0.0161     47754   51.3423 TORRE_I
        18        15    0.0161     47769   51.3584 BENCIC_A
        19        15    0.0161     47784   51.3746 KLEIN_M
        20        15    0.0161     47799   51.3907 ABDO_A
        21        14    0.0151     47813   51.4057 VISMARA_M
        22        14    0.0151     47827   51.4208 SAHIN_A
        23        14    0.0151     47841   51.4359 MORALES_M
        24        14    0.0151     47855   51.4509 HOLT_D
        25        14    0.0151     47869   51.4660 PALONEN_T
        26        14    0.0151     47883   51.4810 FRATERNA_P
        27        14    0.0151     47897   51.4961 THOMPSON_G
        28        13    0.0140     47910   51.5100 ORBAEK_P
        29        13    0.0140     47923   51.5240 SIXSMITH_A
        30        13    0.0140     47936   51.5380 STRUHAL_W
        31        13    0.0140     47949   51.5520 HEMINGWA_H
        32        13    0.0140     47962   51.5659 CHABROL_H
        33        13    0.0140     47975   51.5799 MOORE_A
        34        13    0.0140     47988   51.5939 WILLIAMS_A
        35        13    0.0140     48001   51.6079 NEWMAN_M
        36        13    0.0140     48014   51.6219 CEYHAN_E
        37        13    0.0140     48027   51.6358 FRIEDMAN_S
        38        13    0.0140     48040   51.6498 LABARBER_D
        39        13    0.0140     48053   51.6638 BAUER_R
        40        13    0.0140     48066   51.6778 COHEN_S
        41        13    0.0140     48079   51.6917 ALTAMURA_A
        42        13    0.0140     48092   51.7057 BERTHE_A
        43        13    0.0140     48105   51.7197 HOX_J
        44        13    0.0140     48118   51.7337 JARVENPA_S
        45        13    0.0140     48131   51.7476 VAZQUEZ_M
        46        13    0.0140     48144   51.7616 REQUENA_G
        47        13    0.0140     48157   51.7756 WILLIAMS_E
        48        13    0.0140     48170   51.7896 NOBILE_C
        49        13    0.0140     48183   51.8036 EGELE_M
        50        12    0.0129     48195   51.8165 WIDMER_E
        51        12    0.0129     48207   51.8294 PUIG_J
        52        12    0.0129     48219   51.8423 MAZZOCCO_K
        53        12    0.0129     48231   51.8552 GOETZMAN_L
        54        12    0.0129     48243   51.8681 METCALFE_S
        55        12    0.0129     48255   51.8810 HAMULIC_I
        56        12    0.0129     48267   51.8939 KYRIAZIS_D
        57        12    0.0129     48279   51.9068 LINDSAY_D
        58        12    0.0129     48291   51.9197 WILLIAMS_D
        59        12    0.0129     48303   51.9326 RICHARDS_L
        60        12    0.0129     48315   51.9455 BERG_D
        61        12    0.0129     48327   51.9584 AXELROD_R
        62        12    0.0129     48339   51.9713 GIANI_U
        63        12    0.0129     48351   51.9842 STANLEY_M
        64        12    0.0129     48363   51.9971 AMRI_C
        65        12    0.0129     48375   52.0100 NIJKAMP_P
        66        12    0.0129     48387   52.0229 SAJJADI_H
        67        12    0.0129     48399   52.0358 HELMINEN_A
        68        12    0.0129     48411   52.0487 FRANCHIN_L
        69        12    0.0129     48423   52.0616 WINKLER_D
        70        12    0.0129     48435   52.0745 RUIZ_M
        71        12    0.0129     48447   52.0874 TEKLI_J
        72        12    0.0129     48459   52.1003 ALEXANDR_F
        73        12    0.0129     48471   52.1132 CASTELLA_G
        74        12    0.0129     48483   52.1261 JONES_N
 ----------------------------------------------------------------
       Sum     93011   52.4218
```
* Extract Islands 1-74 (1037 nodes) 
Save network and clustering to produce pictures with general structure 

* Search for non-trivial structures: 
at the picture:   
Options - Mark vertices using clusters on 2nd partition 
```
1,2,9,7,10,11,15,20,16,17,27,23,44,43,39,47,33,46,36,49,32,37,29,45,35,57,64,59,58,60,74,56,62,74,73,69
```
*search for islands with largest line weights:     
Indegree    
Operations - Network + Partition - Extract Network [1]     
Then choose the Partition again:     
Operations - Vector + Partition - Extract Vector [1]     
Network - Info - Line values      
```
==============================================================================
37. Extracting N25 according to C19 [1] (35)
==============================================================================
Lowest value of line:               0.01818182
Highest value of line:              2.00000000

         Line Values                                   Frequency       Freq%      CumFreq  CumFreq%
---------------------------------------------------------------------------------------------------
 (                       ...                0.0182]            0      0.0000            0    0.0000
 (                0.0182 ...                0.6788]          134     97.8102          134   97.8102
 (                0.6788 ...                1.3394]            1      0.7299          135   98.5401
 (                1.3394 ...                2.0000]            2      1.4599          137  100.0000
---------------------------------------------------------------------------------------------------
  Total                                                      137    100.0000
```
```
==============================================================================
38. Extracting N21 according to C19 [2] (23)
==============================================================================
Lowest value of line:               0.03571429
Highest value of line:              2.20238095

         Line Values                                   Frequency       Freq%      CumFreq  CumFreq%
---------------------------------------------------------------------------------------------------
 (                       ...                0.0357]            0      0.0000            0    0.0000
 (                0.0357 ...                0.7579]            2      8.3333            2    8.3333
 (                0.7579 ...                1.4802]           18     75.0000           20   83.3333
 (                1.4802 ...                2.2024]            4     16.6667           24  100.0000
---------------------------------------------------------------------------------------------------
  Total                                                       24    100.0000
```
```
==============================================================================
39. Extracting N21 according to C19 [3] (21)
==============================================================================
Lowest value of line:               0.00584795
Highest value of line:              1.00000000

         Line Values                                   Frequency       Freq%      CumFreq  CumFreq%
---------------------------------------------------------------------------------------------------
 (                       ...                0.0059]          171     98.8439          171   98.8439
 (                0.0059 ...                0.3372]            0      0.0000          171   98.8439
 (                0.3372 ...                0.6686]            0      0.0000          171   98.8439
 (                0.6686 ...                1.0000]            2      1.1561          173  100.0000
---------------------------------------------------------------------------------------------------
  Total                                                      173    100.0000
```
```
==============================================================================
40. Extracting N25 according to C19 [4] (19)
==============================================================================
Lowest value of line:               0.02222222
Highest value of line:              0.33095238

         Line Values                                   Frequency       Freq%      CumFreq  CumFreq%
---------------------------------------------------------------------------------------------------
 (                       ...                0.0222]            0      0.0000            0    0.0000
 (                0.0222 ...                0.1251]           81     89.0110           81   89.0110
 (                0.1251 ...                0.2280]            9      9.8901           90   98.9011
 (                0.2280 ...                0.3310]            1      1.0989           91  100.0000
---------------------------------------------------------------------------------------------------
  Total                                                       91    100.0000
```
```
==============================================================================
41. Extracting N25 according to C19 [5] (18)
==============================================================================
Lowest value of line:               0.10000000
Highest value of line:              2.10000000

         Line Values                                   Frequency       Freq%      CumFreq  CumFreq%
---------------------------------------------------------------------------------------------------
 (                       ...                0.1000]            6     18.7500            6   18.7500
 (                0.1000 ...                0.7667]           22     68.7500           28   87.5000
 (                0.7667 ...                1.4333]            3      9.3750           31   96.8750
 (                1.4333 ...                2.1000]            1      3.1250           32  100.0000
---------------------------------------------------------------------------------------------------
  Total                                                       32    100.0000
```
* Interesting authors     
(look at those with high level of collaborativeness) 
```
529. VALENTE_T -  14233
95. PARK_H   -  14005
PARK_S (844)  -  13980
CHRISTAK_N (1522)  -  14038
KAZIENKO_P (8378)  -  14019
JOHNSON_J (1601)  -   7190
3531. ROBINS_G -  14235
1103. RAHMAN_M -  12936
2814. PATTISON_P - 14235
416. GONZALEZ_M -  13434
5218. RODRIGUE_J -  13092
11100. SINGH_A -  14024
642. BERKMAN_L -  13472
319. SMITH_A -   7024
5544. CONTRACT_N -  13939
2894. GONZALEZ_A -   6980
1577. PENTLAND_A -  14163
1172. SMITH_M -   9434
5024. RODRIGUE_M - 6551
4813. RICE_E -  13081
```
```
14233,14005,13980,14038,14019,7190,14235,12936,14235,13434,13092,14024,13472,7024,13939,6980,14163,9434,6551,13081
```

* Islands with the most important links (largest weights) 
Find some names by looking at the Line values - we have chosen [7.5]    
Network - Transform - Remove lines with values - Lower then [7.5]
Make partition - Сentrality - all - Extract network
Save as network, so that we can look at the names (Ct`_largest line weights) 

Look at the Islands of Ct` (Line weights (Simple) [2, 50]) 
Extract the Islands and saved (Operations - Network + Partition)

Look at the Network and Partition: search for the surnames from network in the network (Info - Vertex label to Vertex Number), and then open the partition and search manualy for the associated clusters numbers (look at the network, so not to seach for 2 people in each pair). 
```
1 "BORGATTI_S" - 31 -   13957
2 "BARABASI_A" - 207 -  13434
3 "LATKIN_C"  - 515 -  13443
4 "FOWLER_J" - 1475 -  14038
5 "GRABOWSK_A" - 1498 -  13381
6 "CHRISTAK_N" - 1522 - XX 
7 "WANG_Y" - 2039 -  14126
8 "LITWIN_H" - 2321 -   6311
9 "DAVEY-RO_M" - 2781 - XX  
10 "PATTISON_P" - 2814 -  14235
11 "ROBINS_G" - 3531  - XX
12 "CHEN_K" - 4955  -  14224
13 "EVERETT_M" - 5567  - XX
14 "KOSINSKI_R" - 6388 - XX
15 "STEINHAU_H" - 8193 -   1265
16 "KIMURA_M" - 8380 -   4166
17 "SAITO_K" - 8381  - XX
18 "ARENTZE_T" - 8709 -  14045
19 "METZKE_C" - 8773  - XX
20 "SHEN_H" - 8848  - XX
21 "AGUILLO_I" - 13323 -  14234
22 "CARMINAT_B" - 24235 -  11638
23 "MA_J" - 24611 -  XX
24 "MEYBODI_M" - 24657 -  14234
25 "REZVANIA_A" - 24665  - XX
26 "FERRARI_E" - 27447  - XX
27 "ORTEGA_J" - 27877  - XX
28 "TIMMERMA_H" - 30661  - XX
29 "LISBOA_E" - 35813 -  14236
30 "COUTINHO_C" - 35814  - XX
31 "POSFAI_M" - 66143   - XX
32 "STOECKEL_K" - 71495  - XX
SNIJDERS_T - 606 -  13920
```
Line of clusters 
```
1265,4166,6311,13381,13434,13443,13920,13957,14038,14045,14126,14224,14234,14235,14236,14234,11638

```

## Situation on Granovetter 
Collaborativeness:   
```
511 GRANOVET_M     8.833333333      11      0.196969697
15640 GRANOVET_     1               2       0.500000000
```
changed to 
```
429	#GRANOVET_M	9.833333333	  11	         0.106060606
```

# Additional analysis on collaboration 
## Co net 

We tried to make line cuts at different levels:     
```
level 15 - 114 nodes    
level 10 - 420 nodes   
level 12 - 242 nodes 
```  
We saved the files for levels 10 and 12. 

### December 2019 
we decided to look at the level 11 - got 308 nodes. 
saved as 'Co_LineCut11'

## Ct' 
Non-simple islands    
[2,50] = 13200  
```
Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     45020   48.4029     45020   48.4029 BAUMEIST_R
         1        49    0.0527     45069   48.4556 KNOKE_D
         2        47    0.0505     45116   48.5061 PESCOSOL_B
         3        45    0.0484     45161   48.5545 BIONDI_M
         4        42    0.0452     45203   48.5996 GALASKIE_J
         5        41    0.0441     45244   48.6437 LAMBIOTT_R
         6        40    0.0430     45284   48.6867 EKLUND_M
         7        39    0.0419     45323   48.7286 LATORA_V
         8        38    0.0409     45361   48.7695 VOS_E
         9        37    0.0398     45398   48.8093 HASHEMI_A
        10        37    0.0398     45435   48.8491 ROSENTHA_C
        11        35    0.0376     45470   48.8867 WALKER_L
        12        35    0.0376     45505   48.9243 HORTON_D
        13        34    0.0366     45539   48.9609 ACKERMAN_D
        14        34    0.0366     45573   48.9974 GILBERT_C
        15        32    0.0344     45605   49.0318 OLSON_M
        16        30    0.0323     45635   49.0641 CARLEY_K
        17        30    0.0323     45665   49.0963 PEIRCE_R
        18        29    0.0312     45694   49.1275 HASHEMI_S
        19        28    0.0301     45722   49.1576 WANG_B
        20        28    0.0301     45750   49.1877 WANG_H
        21        28    0.0301     45778   49.2178 KHAN_R
        22        28    0.0301     45806   49.2479 MAGEDANZ_T
        23        26    0.0280     45832   49.2759 LEVITT_M
        24        26    0.0280     45858   49.3038 SCHARF_T
        25        26    0.0280     45884   49.3318 HEER_J
        26        25    0.0269     45909   49.3587 AHO_A
        27        25    0.0269     45934   49.3856 JENSEN_S
        28        25    0.0269     45959   49.4124 PARK_H
        29        25    0.0269     45984   49.4393 RIVA_G
        30        25    0.0269     46009   49.4662 HELGESON_V
        31        24    0.0258     46033   49.4920 RAZ_O
        32        24    0.0258     46057   49.5178 BURT_R
        33        24    0.0258     46081   49.5436 STEFANID_A
        34        24    0.0258     46105   49.5694 WALLACE_M
        35        24    0.0258     46129   49.5952 KORFIATI_N
        36        23    0.0247     46152   49.6199 DAPPORTO_L
        37        23    0.0247     46175   49.6447 NEAIGUS_A
        38        23    0.0247     46198   49.6694 CASTELLA_J
        39        23    0.0247     46221   49.6941 PALAU_J
        40        22    0.0237     46243   49.7178 JOSHI_Y
        41        22    0.0237     46265   49.7414 LAKEY_B
        42        22    0.0237     46287   49.7651 BLOOMQUI_K
        43        22    0.0237     46309   49.7887 JONES_J
        44        22    0.0237     46331   49.8124 BURTON_L
        45        22    0.0237     46353   49.8360 RAGHURAM_P
        46        22    0.0237     46375   49.8597 MAURER_H
        47        22    0.0237     46397   49.8833 KLEIN_M
        48        22    0.0237     46419   49.9070 CASTRO_L
        49        21    0.0226     46440   49.9296 FINSET_A
        50        21    0.0226     46461   49.9522 GLICK_W
        51        21    0.0226     46482   49.9747 CHAKRABO_S
        52        21    0.0226     46503   49.9973 FUDGE_H
        53        21    0.0226     46524   50.0199 TORRE_I
        54        21    0.0226     46545   50.0425 BANSAL_N
        55        21    0.0226     46566   50.0650 LINK_K
        56        21    0.0226     46587   50.0876 BISCHOF_G
        57        21    0.0226     46608   50.1102 CARLSSON_M
        58        21    0.0226     46629   50.1328 RAHMAN_M
        59        21    0.0226     46650   50.1554 PATTICHI_C
        60        21    0.0226     46671   50.1779 SIMON_C
        61        20    0.0215     46691   50.1994 BALANDIN_S
        62        20    0.0215     46711   50.2209 PETER_J
        63        20    0.0215     46731   50.2424 TIMKO_C
        64        20    0.0215     46751   50.2639 KNOWLTON_A
        65        20    0.0215     46771   50.2855 HAGHDOOS_A
        66        20    0.0215     46791   50.3070 GREENFIE_P
        67        20    0.0215     46811   50.3285 THOMSON_M
        68        20    0.0215     46831   50.3500 LI_Y
        69        20    0.0215     46851   50.3715 BERG_D
        70        20    0.0215     46871   50.3930 LEIMEIST_J
        71        19    0.0204     46890   50.4134 AHLGREN_C
        72        19    0.0204     46909   50.4338 INOUE_K
        73        19    0.0204     46928   50.4542 MEAD_N
        74        19    0.0204     46947   50.4747 ATKIN_K
        75        19    0.0204     46966   50.4951 D'AMATO_M
        76        19    0.0204     46985   50.5155 KONDO_N
        77        18    0.0194     47003   50.5349 GUBANOV_D
        78        18    0.0194     47021   50.5542 CHATMAN_E
        79        18    0.0194     47039   50.5736 WEBER_A
        80        18    0.0194     47057   50.5929 RATLIFF_T
        81        18    0.0194     47075   50.6123 ZHAN_H
        82        18    0.0194     47093   50.6316 GOMES_A
        83        18    0.0194     47111   50.6510 HUCKFELD_R
        84        18    0.0194     47129   50.6704 MAHMUD_Y
        85        18    0.0194     47147   50.6897 MILLIGAN_C
        86        18    0.0194     47165   50.7091 ALAMSYAH_A
        87        18    0.0194     47183   50.7284 KHAN_H
        88        18    0.0194     47201   50.7478 PETERS_J
        89        18    0.0194     47219   50.7671 GROSSO_G
        90        18    0.0194     47237   50.7865 GALLAND_S
        91        18    0.0194     47255   50.8058 BASTANI_S
        92        18    0.0194     47273   50.8252 SMITH_D
        93        18    0.0194     47291   50.8445 MARTINOV_M
        94        17    0.0183     47308   50.8628 HINTIKKA_J
        95        17    0.0183     47325   50.8811 SARMIENT_S
        96        17    0.0183     47342   50.8994 MURRAY_A
        97        17    0.0183     47359   50.9176 TUSHMAN_M
        98        17    0.0183     47376   50.9359 GABARRO_J
        99        17    0.0183     47393   50.9542 BERTOLI_M
 ----------------------------------------------------------------
       Sum     93011   50.9542
```
[10,50] =  514 islands  
```
Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     85637   92.0719     85637   92.0719 #GRANOVET_M
         1        49    0.0527     85686   92.1246 KNOKE_D
         2        47    0.0505     85733   92.1751 PESCOSOL_B
         3        45    0.0484     85778   92.2235 BIONDI_M
         4        42    0.0452     85820   92.2687 GALASKIE_J
         5        41    0.0441     85861   92.3127 LAMBIOTT_R
         6        40    0.0430     85901   92.3557 EKLUND_M
         7        39    0.0419     85940   92.3977 LATORA_V
         8        38    0.0409     85978   92.4385 VOS_E
         9        37    0.0398     86015   92.4783 ROSENTHA_C
        10        37    0.0398     86052   92.5181 HASHEMI_A
        11        35    0.0376     86087   92.5557 WALKER_L
        12        35    0.0376     86122   92.5933 HORTON_D
        13        34    0.0366     86156   92.6299 ACKERMAN_D
        14        34    0.0366     86190   92.6665 GILBERT_C
        15        32    0.0344     86222   92.7009 OLSON_M
        16        30    0.0323     86252   92.7331 CARLEY_K
        17        30    0.0323     86282   92.7654 PEIRCE_R
        18        29    0.0312     86311   92.7966 HASHEMI_S
        19        28    0.0301     86339   92.8267 KHAN_R
        20        28    0.0301     86367   92.8568 MAGEDANZ_T
        21        28    0.0301     86395   92.8869 WANG_H
        22        28    0.0301     86423   92.9170 WANG_B
        23        26    0.0280     86449   92.9449 SCHARF_T
        24        26    0.0280     86475   92.9729 LEVITT_M
        25        26    0.0280     86501   93.0008 HEER_J
        26        25    0.0269     86526   93.0277 RIVA_G
        27        25    0.0269     86551   93.0546 AHO_A
        28        25    0.0269     86576   93.0815 PARK_H
        29        25    0.0269     86601   93.1083 JENSEN_S
        30        25    0.0269     86626   93.1352 HELGESON_V
        31        24    0.0258     86650   93.1610 RAZ_O
        32        24    0.0258     86674   93.1868 KORFIATI_N
        33        24    0.0258     86698   93.2126 STEFANID_A
        34        24    0.0258     86722   93.2384 WALLACE_M
        35        24    0.0258     86746   93.2642 BURT_R
        36        23    0.0247     86769   93.2890 NEAIGUS_A
        37        23    0.0247     86792   93.3137 DAPPORTO_L
        38        23    0.0247     86815   93.3384 CASTELLA_J
        39        23    0.0247     86838   93.3632 PALAU_J
        40        22    0.0237     86860   93.3868 JONES_J
        41        22    0.0237     86882   93.4105 BURTON_L
        42        22    0.0237     86904   93.4341 MAURER_H
        43        22    0.0237     86926   93.4578 CASTRO_L
        44        22    0.0237     86948   93.4814 BLOOMQUI_K
        45        22    0.0237     86970   93.5051 JOSHI_Y
        46        22    0.0237     86992   93.5287 KLEIN_M
        47        22    0.0237     87014   93.5524 RAGHURAM_P
        48        22    0.0237     87036   93.5760 LAKEY_B
        49        21    0.0226     87057   93.5986 FUDGE_H
        50        21    0.0226     87078   93.6212 RAHMAN_M
        51        21    0.0226     87099   93.6438 BISCHOF_G
        52        21    0.0226     87120   93.6663 TORRE_I
        53        21    0.0226     87141   93.6889 BANSAL_N
        54        21    0.0226     87162   93.7115 FINSET_A
        55        21    0.0226     87183   93.7341 LINK_K
        56        21    0.0226     87204   93.7567 CHAKRABO_S
        57        21    0.0226     87225   93.7792 SIMON_C
        58        21    0.0226     87246   93.8018 GLICK_W
        59        21    0.0226     87267   93.8244 CARLSSON_M
        60        21    0.0226     87288   93.8470 PATTICHI_C
        61        20    0.0215     87308   93.8685 PETER_J
        62        20    0.0215     87328   93.8900 GREENFIE_P
        63        20    0.0215     87348   93.9115 TIMKO_C
        64        20    0.0215     87368   93.9330 THOMSON_M
        65        20    0.0215     87388   93.9545 LI_Y
        66        20    0.0215     87408   93.9760 LEIMEIST_J
        67        20    0.0215     87428   93.9975 HAGHDOOS_A
        68        20    0.0215     87448   94.0190 BERG_D
        69        20    0.0215     87468   94.0405 KNOWLTON_A
        70        20    0.0215     87488   94.0620 BALANDIN_S
        71        19    0.0204     87507   94.0824 ATKIN_K
        72        19    0.0204     87526   94.1028 AHLGREN_C
        73        19    0.0204     87545   94.1233 MEAD_N
        74        19    0.0204     87564   94.1437 D'AMATO_M
        75        19    0.0204     87583   94.1641 KONDO_N
        76        19    0.0204     87602   94.1846 INOUE_K
        77        18    0.0194     87620   94.2039 MILLIGAN_C
        78        18    0.0194     87638   94.2233 WEBER_A
        79        18    0.0194     87656   94.2426 GUBANOV_D
        80        18    0.0194     87674   94.2620 PETERS_J
        81        18    0.0194     87692   94.2813 MARTINOV_M
        82        18    0.0194     87710   94.3007 MAHMUD_Y
        83        18    0.0194     87728   94.3200 SMITH_D
        84        18    0.0194     87746   94.3394 ZHAN_H
        85        18    0.0194     87764   94.3587 GOMES_A
        86        18    0.0194     87782   94.3781 GALLAND_S
        87        18    0.0194     87800   94.3974 KHAN_H
        88        18    0.0194     87818   94.4168 GROSSO_G
        89        18    0.0194     87836   94.4361 CHATMAN_E
        90        18    0.0194     87854   94.4555 RATLIFF_T
        91        18    0.0194     87872   94.4748 BASTANI_S
        92        18    0.0194     87890   94.4942 HUCKFELD_R
        93        18    0.0194     87908   94.5136 ALAMSYAH_A
        94        17    0.0183     87925   94.5318 GREENWAL_A
        95        17    0.0183     87942   94.5501 MASSEY_D
        96        17    0.0183     87959   94.5684 KIMURA_M
        97        17    0.0183     87976   94.5867 JOHNSON_S
        98        17    0.0183     87993   94.6049 BAKER_T
        99        17    0.0183     88010   94.6232 MARTINEZ_A
 ----------------------------------------------------------------
       Sum     93011   94.6232
```
[20,100] = 70 
```
Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     91040   97.8809     91040   97.8809 #GRANOVET_M
         1        96    0.1032     91136   97.9841 WANG_B
         2        80    0.0860     91216   98.0701 CRESTANI_F
         3        49    0.0527     91265   98.1228 KNOKE_D
         4        47    0.0505     91312   98.1733 PESCOSOL_B
         5        45    0.0484     91357   98.2217 BIONDI_M
         6        42    0.0452     91399   98.2669 GALASKIE_J
         7        41    0.0441     91440   98.3110 LAMBIOTT_R
         8        40    0.0430     91480   98.3540 EKLUND_M
         9        39    0.0419     91519   98.3959 LATORA_V
        10        38    0.0409     91557   98.4367 VOS_E
        11        37    0.0398     91594   98.4765 HASHEMI_A
        12        37    0.0398     91631   98.5163 ROSENTHA_C
        13        35    0.0376     91666   98.5539 WALKER_L
        14        35    0.0376     91701   98.5916 HORTON_D
        15        34    0.0366     91735   98.6281 ACKERMAN_D
        16        34    0.0366     91769   98.6647 GILBERT_C
        17        32    0.0344     91801   98.6991 OLSON_M
        18        30    0.0323     91831   98.7313 CARLEY_K
        19        30    0.0323     91861   98.7636 PEIRCE_R
        20        29    0.0312     91890   98.7948 HASHEMI_S
        21        28    0.0301     91918   98.8249 MAGEDANZ_T
        22        28    0.0301     91946   98.8550 KHAN_R
        23        26    0.0280     91972   98.8829 HEER_J
        24        26    0.0280     91998   98.9109 LEVITT_M
        25        26    0.0280     92024   98.9388 SCHARF_T
        26        25    0.0269     92049   98.9657 JENSEN_S
        27        25    0.0269     92074   98.9926 HELGESON_V
        28        25    0.0269     92099   99.0195 PARK_H
        29        25    0.0269     92124   99.0463 RIVA_G
        30        25    0.0269     92149   99.0732 AHO_A
        31        24    0.0258     92173   99.0990 KORFIATI_N
        32        24    0.0258     92197   99.1248 RAZ_O
        33        24    0.0258     92221   99.1506 WALLACE_M
        34        24    0.0258     92245   99.1764 STEFANID_A
        35        24    0.0258     92269   99.2022 BURT_R
        36        23    0.0247     92292   99.2270 DAPPORTO_L
        37        23    0.0247     92315   99.2517 CASTELLA_J
        38        23    0.0247     92338   99.2764 PALAU_J
        39        23    0.0247     92361   99.3012 NEAIGUS_A
        40        22    0.0237     92383   99.3248 MAURER_H
        41        22    0.0237     92405   99.3485 RAGHURAM_P
        42        22    0.0237     92427   99.3721 BURTON_L
        43        22    0.0237     92449   99.3958 BLOOMQUI_K
        44        22    0.0237     92471   99.4194 KLEIN_M
        45        22    0.0237     92493   99.4431 JOSHI_Y
        46        22    0.0237     92515   99.4667 JONES_J
        47        22    0.0237     92537   99.4904 LAKEY_B
        48        22    0.0237     92559   99.5140 CASTRO_L
        49        21    0.0226     92580   99.5366 PATTICHI_C
        50        21    0.0226     92601   99.5592 FUDGE_H
        51        21    0.0226     92622   99.5818 CARLSSON_M
        52        21    0.0226     92643   99.6043 TORRE_I
        53        21    0.0226     92664   99.6269 LINK_K
        54        21    0.0226     92685   99.6495 GLICK_W
        55        21    0.0226     92706   99.6721 FINSET_A
        56        21    0.0226     92727   99.6947 CHAKRABO_S
        57        21    0.0226     92748   99.7172 SIMON_C
        58        21    0.0226     92769   99.7398 BISCHOF_G
        59        21    0.0226     92790   99.7624 RAHMAN_M
        60        21    0.0226     92811   99.7850 BANSAL_N
        61        20    0.0215     92831   99.8065 KNOWLTON_A
        62        20    0.0215     92851   99.8280 LEIMEIST_J
        63        20    0.0215     92871   99.8495 LI_Y
        64        20    0.0215     92891   99.8710 TIMKO_C
        65        20    0.0215     92911   99.8925 HAGHDOOS_A
        66        20    0.0215     92931   99.9140 PETER_J
        67        20    0.0215     92951   99.9355 BALANDIN_S
        68        20    0.0215     92971   99.9570 GREENFIE_P
        69        20    0.0215     92991   99.9785 THOMSON_M
        70        20    0.0215     93011  100.0000 BERG_D
 ----------------------------------------------------------------
       Sum     93011  100.0000
```
[20,50] = 70 
```
Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     91160   98.0099     91160   98.0099 #GRANOVET_M
         1        49    0.0527     91209   98.0626 KNOKE_D
         2        47    0.0505     91256   98.1131 PESCOSOL_B
         3        45    0.0484     91301   98.1615 BIONDI_M
         4        42    0.0452     91343   98.2067 GALASKIE_J
         5        41    0.0441     91384   98.2507 LAMBIOTT_R
         6        40    0.0430     91424   98.2938 EKLUND_M
         7        39    0.0419     91463   98.3357 LATORA_V
         8        38    0.0409     91501   98.3765 VOS_E
         9        37    0.0398     91538   98.4163 ROSENTHA_C
        10        37    0.0398     91575   98.4561 HASHEMI_A
        11        35    0.0376     91610   98.4937 WALKER_L
        12        35    0.0376     91645   98.5314 HORTON_D
        13        34    0.0366     91679   98.5679 ACKERMAN_D
        14        34    0.0366     91713   98.6045 GILBERT_C
        15        32    0.0344     91745   98.6389 OLSON_M
        16        30    0.0323     91775   98.6711 CARLEY_K
        17        30    0.0323     91805   98.7034 PEIRCE_R
        18        29    0.0312     91834   98.7346 HASHEMI_S
        19        28    0.0301     91862   98.7647 MAGEDANZ_T
        20        28    0.0301     91890   98.7948 KHAN_R
        21        28    0.0301     91918   98.8249 WANG_H
        22        28    0.0301     91946   98.8550 WANG_B
        23        26    0.0280     91972   98.8829 LEVITT_M
        24        26    0.0280     91998   98.9109 HEER_J
        25        26    0.0280     92024   98.9388 SCHARF_T
        26        25    0.0269     92049   98.9657 HELGESON_V
        27        25    0.0269     92074   98.9926 JENSEN_S
        28        25    0.0269     92099   99.0195 RIVA_G
        29        25    0.0269     92124   99.0463 PARK_H
        30        25    0.0269     92149   99.0732 AHO_A
        31        24    0.0258     92173   99.0990 KORFIATI_N
        32        24    0.0258     92197   99.1248 RAZ_O
        33        24    0.0258     92221   99.1506 WALLACE_M
        34        24    0.0258     92245   99.1764 BURT_R
        35        24    0.0258     92269   99.2022 STEFANID_A
        36        23    0.0247     92292   99.2270 DAPPORTO_L
        37        23    0.0247     92315   99.2517 CASTELLA_J
        38        23    0.0247     92338   99.2764 PALAU_J
        39        23    0.0247     92361   99.3012 NEAIGUS_A
        40        22    0.0237     92383   99.3248 MAURER_H
        41        22    0.0237     92405   99.3485 RAGHURAM_P
        42        22    0.0237     92427   99.3721 BURTON_L
        43        22    0.0237     92449   99.3958 BLOOMQUI_K
        44        22    0.0237     92471   99.4194 JOSHI_Y
        45        22    0.0237     92493   99.4431 KLEIN_M
        46        22    0.0237     92515   99.4667 JONES_J
        47        22    0.0237     92537   99.4904 LAKEY_B
        48        22    0.0237     92559   99.5140 CASTRO_L
        49        21    0.0226     92580   99.5366 PATTICHI_C
        50        21    0.0226     92601   99.5592 FUDGE_H
        51        21    0.0226     92622   99.5818 CARLSSON_M
        52        21    0.0226     92643   99.6043 TORRE_I
        53        21    0.0226     92664   99.6269 LINK_K
        54        21    0.0226     92685   99.6495 SIMON_C
        55        21    0.0226     92706   99.6721 CHAKRABO_S
        56        21    0.0226     92727   99.6947 GLICK_W
        57        21    0.0226     92748   99.7172 FINSET_A
        58        21    0.0226     92769   99.7398 BISCHOF_G
        59        21    0.0226     92790   99.7624 RAHMAN_M
        60        21    0.0226     92811   99.7850 BANSAL_N
        61        20    0.0215     92831   99.8065 KNOWLTON_A
        62        20    0.0215     92851   99.8280 LEIMEIST_J
        63        20    0.0215     92871   99.8495 LI_Y
        64        20    0.0215     92891   99.8710 TIMKO_C
        65        20    0.0215     92911   99.8925 HAGHDOOS_A
        66        20    0.0215     92931   99.9140 PETER_J
        67        20    0.0215     92951   99.9355 GREENFIE_P
        68        20    0.0215     92971   99.9570 BALANDIN_S
        69        20    0.0215     92991   99.9785 THOMSON_M
        70        20    0.0215     93011  100.0000 BERG_D
 ----------------------------------------------------------------
       Sum     93011  100.0000
```
[2,100] = 13182 islands 
```
        1        96    0.1032     45078   48.4652 WANG_B
        2        80    0.0860     45158   48.5512 CRESTANI_F
        3        49    0.0527     45207   48.6039 KNOKE_D
```
[10,100] = 513 islands 
```
         1        96    0.1032     85623   92.0569 WANG_B
         2        80    0.0860     85703   92.1429 CRESTANI_F
         3        49    0.0527     85752   92.1955 KNOKE_D
```
In [20,50]:      
WANG_B - 69 (28 nodes)      
Wasserman - 63     
In [2,50]
Barabasi [207] - island 12637 (8 nodes)     

```
1240,1361,3064,6415,10984,12264,12574,12579,12594,12637,12655,12697,12799,13078,13079,13200
209,219,338,452,493,501,503,504,507,513,514
63,65,67,69,70
```

1) 249 
```
Frequency distribution of cluster values:
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
      1240        17    6.8273        17    6.8273 KIMURA_M
      1361        10    4.0161        27   10.8434 MEYER_A
      3064        15    6.0241        42   16.8675 MIRSALEH_M
      6415        15    6.0241        57   22.8916 LITWIN_H
     10984         7    2.8112        64   25.7028 CARMINAT_B
     12264        12    4.8193        76   30.5221 JEON_S
     12574        42   16.8675       118   47.3896 GALASKIE_J
     12579        12    4.8193       130   52.2088 BORGATTI_S
     12594        20    8.0321       150   60.2410 KNOWLTON_A
     12637         8    3.2129       158   63.4538 BARABASI_A
     12655         4    1.6064       162   65.0602 GRABOWSK_A
     12697        25   10.0402       187   75.1004 PARK_H
     12799         4    1.6064       191   76.7068 KRETSCHM_H
     13078        28   11.2450       219   87.9518 WANG_B
     13079        28   11.2450       247   99.1968 WANG_H
     13200         2    0.8032       249  100.0000 LISBOA_E
 ----------------------------------------------------------------
       Sum       249  100.0000
```
2) 224
```
Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
       209        17    7.5893        17    7.5893 KIMURA_M
       219        10    4.4643        27   12.0536 MEYER_A
       338        15    6.6964        42   18.7500 MIRSALEH_M
       452        15    6.6964        57   25.4464 LITWIN_H
       493        12    5.3571        69   30.8036 JEON_S
       501        42   18.7500       111   49.5536 GALASKIE_J
       503        12    5.3571       123   54.9107 BORGATTI_S
       504        20    8.9286       143   63.8393 KNOWLTON_A
       507        25   11.1607       168   75.0000 PARK_H
       513        28   12.5000       196   87.5000 WANG_B
       514        28   12.5000       224  100.0000 WANG_H
 ----------------------------------------------------------------
       Sum       224  100.0000
```
3) 143 
```
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
        63        42   29.3706        42   29.3706 GALASKIE_J
        65        20   13.9860        62   43.3566 KNOWLTON_A
        67        25   17.4825        87   60.8392 PARK_H
        69        28   19.5804       115   80.4196 WANG_B
        70        28   19.5804       143  100.0000 WANG_H
 ----------------------------------------------------------------
       Sum       143  100.0000
```

### Ct' selected authors 
```
Name  --------- Id net -- Simple --- Reg Island 
Kazienko	8378	14006	13074
Lazega	3095	13687	12851
Watts	425	13417	12648
Krackhard	705	13978	12565
Carley	54	13514	12565
Batagelj	1516	14209	12563
Doreian 	1911	14170	12563
Wasserman	105	14151	12563
Skvoretz	3532	14142	12563
Snijders 	606	13909	12563
Moody	1190	14096	12518
Bonachich	1479	13177	12479
Valente	529	14219	12406
Dunbar	1592	13297	12370
Brandes	3302	12806	12211
Freeman	89	0	
Breiger	697	0	
White	709	0	

```
```
12806,13297,13417,13514,13687,13909,13978,14006,14096,14142,14151,14170,14219,13177,14209
```

## New selection of clusters in Dec 2019 

We decided to extract as the "interesting" the clusters to where the authors from Table on collaborativenness (Co) belong. 
We work in folder ANR HSE\ANR Projects\SNA Vlado Batagelj\Final\September 2018\WA new analysis\Additional analysis\2019. 
We made a list of those authors which appeared in largest islands and islands with largest line weights. Then we manually checked the numbers for the authors and their clusters (based on the Network of Simple islands [2,50] = 14,222 nodes)
```
47 authors: 
VALENTE_T	529	14219	
DUNBAR_R	1592	13297	
CHRISTAK_N	1522	14024	
DOREIAN_P	1911	14170	
CARLEY_K	54	13514	
BURT_R		86	12954	
KAZIENKO_P	8378	14006	
WELLMAN_B	388	13453	
FALOUTSO_C	6849	13435	
RAHMAN_M	1103	12921	
MARTINEZ_M	4006	14115	
RODRIGUE_J	5218	13114	
SCHNEIDE_J	160	13772	
LEYDESDO_L	1019	13993	
RICE_E		4813	13065	
BONACICH_P	1479	13177	
RODRIGUE_M	5024	6539	
NGUYEN_H	15155	0	
CROFT_D 	1707	13660	
MORRIS_M	2934    13469
CONTRACT_N	5544    13927
WHITE_H		709	0	
SKVORETZ_J	3532	14142	
PENTLAND_A	1577	14148	
MOODY_J		1190	14096	
SMITH_A		319	9516	
MARSDEN_P	519	13965	
BERKMAN_L	642	13461	
SMITH_M		1172	7266	
KRACKHAR_D	705	13978	
JACKSON_M	36	14181	
THELWALL_M	3337	14186	
FRIEDKIN_N	3089	14069	
SINGH_A		11100	14009	
WASSERMA_S	105	14151	
BRANDES_U	3302	12806	
GONZALEZ_A	2894	6950	
KLEINBER_J	874	13455	
FARINE_D	23567	12815	
BATAGELJ_V	1516	14209	
BREIGER_R	697	0	
WILLIAMS_A	4043    7617
SCOTT_J		962     0 
MASUDA_N	3819	6397
FREEMAN_L       89	0
LAZEGA_E        3095	13687
FAUST_K		1719	14151
```
(5 authors do not belong to clusters)     

The string for extraction is: 
```
14219,14209,14186,14181,14170,14151,14148,14142,14115,14096,14069,14024,14009,14006,13993,13978,13965,13927,13772,13687,13660,13514,13469,13461,13455,13453,13435,13297,13177,13114,13065,12954,12921,12815,12806,9516,7617,7266,6950,6539,6397
```
We ectracted the subnetwork(s) with 189 nodes 
Saved as `Ct'_selected islands from Table1` (net + clu) (additional analysis - 2019)  

[[Coauthorship+Keywords|CoauthKeys]]