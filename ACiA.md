## Network ACiA
ACiA = WA^T * Cite * WA + normalization    

### Network ACiA   
ACiA = WA^T * Cite * WA      
`WAsrw` and `CiteRw` networks      
Transpose `WAsrw`    
`Cite` - 1-mode to 2-mode    
Multiply (the same as ACi net)       
`WAsrw`        
Multiply     
```
==============================================================================
16. ACiA (93011)
==============================================================================
Number of vertices (n): 93011
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1        1877883              0
Number of lines with value#1         475236              0
----------------------------------------------------------
Total number of lines               2353119              0
----------------------------------------------------------
Number of loops                       11685              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density [loops allowed] = 0.00027200
Average Degree = 50.59872488
```
### Network ACiA'
ACiA' = n(WA)^T * Cite * n(WA) = ACi' * n(WA)   
```
==============================================================================
19. ACiA' (93011)
==============================================================================
Number of vertices (n): 93011
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1          16860              0
Number of lines with value#1        2336259              0
----------------------------------------------------------
Total number of lines               2353119              0
----------------------------------------------------------
Number of loops                       11685              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density [loops allowed] = 0.00027200
Average Degree = 50.59872488
```

### Network ACiA"
ACiA" =  n(WA)^T * n(Cite) * n(WA) = ACi" * n(WA)
``` 
==============================================================================
22. ACiA" (93011)
==============================================================================
Number of vertices (n): 93011
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1            703              0
Number of lines with value#1        2352416              0
----------------------------------------------------------
Total number of lines               2353119              0
----------------------------------------------------------
Number of loops                       11685              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density [loops allowed] = 0.00027200
Average Degree = 50.59872488
```

# Analysis of citations among authors 

## ACiA network 

### Loops 
```
      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1      1592                    589.0000   DUNBAR_R
         2       515                    387.0000   LATKIN_C
         3      1522                    292.0000   CHRISTAK_N
         4       529                    280.0000   VALENTE_T
         5        86                    268.0000   BURT_R
         6       122                    248.0000   NEWMAN_M
         7      3531                    232.0000   ROBINS_G
         8      2814                    224.0000   PATTISON_P
         9      1475                    221.0000   FOWLER_J
        10      1707                    204.0000   CROFT_D
--------------------------------------------------------
Sum (all values):                     48861.0000
```
Saved as ``ACiA_loops``

### Islands - General 
[5, 200]   
```
31. Canonized [Decreasing frequencies] C30 (93011)
==============================================================================
Dimension: 93011
The lowest value:    0
The highest value: 109

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     91979   98.8905     91979   98.8905 PERSON_B
         1       162    0.1742     92141   99.0646 PORTER_M
         2        51    0.0548     92192   99.1195 #GRANOVET_M
         3        37    0.0398     92229   99.1592 KNOWLTON_A
         4        24    0.0258     92253   99.1850 CARPENTE_J
         5        20    0.0215     92273   99.2065 PRONK_M
         6        18    0.0194     92291   99.2259 BAUMGART_M
         7        18    0.0194     92309   99.2453 BORN_G
         8        17    0.0183     92326   99.2635 HOUSE_J
         9        15    0.0161     92341   99.2797 WORRALL_L
        10        14    0.0151     92355   99.2947 MOOS_R
        11        14    0.0151     92369   99.3098 CAIRNS_R
        12        13    0.0140     92382   99.3237 ALONSO_M
        13        12    0.0129     92394   99.3366 HEATH_S
        14        12    0.0129     92406   99.3495 THORUP_A
        15        12    0.0129     92418   99.3624 LEGER_A
        16        11    0.0118     92429   99.3743 ARORA_V
        17        11    0.0118     92440   99.3861 COPELLO_A
        18        10    0.0108     92450   99.3968 MCCRADY_B
        19        10    0.0108     92460   99.4076 BATTIATO_S
        20        10    0.0108     92470   99.4183 GOLBECK_J
```
Saved islands in different files.    
Make sense: clusters 1 (Newman, Animal SNA, Dunbar, Christakis and Fowler), 2 (Latkin). There are some known names also in some clusters (Batagelj, Ferligoj, Doreian et al.).     

Removed loops: the partition on islands is the same  

## Largest line weights
``ACiA`` - removed loops    
```
==============================================================================
34. Deleted loops in N13 (93011)
==============================================================================
Lowest value of line:               1.00000000
Highest value of line:            298.00000000

         Line Values                                   Frequency       Freq%      CumFreq  CumFreq%
---------------------------------------------------------------------------------------------------
 (                       ...                1.0000]      1871589     79.9335      1871589   79.9335
 (                1.0000 ...               16.6316]       466029     19.9036      2337618   99.8370
 (               16.6316 ...               32.2632]         2990      0.1277      2340608   99.9647
 (               32.2632 ...               47.8947]          519      0.0222      2341127   99.9869
 (               47.8947 ...               63.5263]          159      0.0068      2341286   99.9937
 (               63.5263 ...               79.1579]           76      0.0032      2341362   99.9969
 (               79.1579 ...               94.7895]           25      0.0011      2341387   99.9980
 (               94.7895 ...              110.4211]           16      0.0007      2341403   99.9987
 (              110.4211 ...              126.0526]           14      0.0006      2341417   99.9993
 (              126.0526 ...              141.6842]            6      0.0003      2341423   99.9995
 (              141.6842 ...              157.3158]            5      0.0002      2341428   99.9997
 (              157.3158 ...              172.9474]            1      0.0000      2341429   99.9998
 (              172.9474 ...              188.5790]            0      0.0000      2341429   99.9998
 (              188.5790 ...              204.2105]            1      0.0000      2341430   99.9998
 (              204.2105 ...              219.8421]            1      0.0000      2341431   99.9999
 (              219.8421 ...              235.4737]            0      0.0000      2341431   99.9999
 (              235.4737 ...              251.1053]            2      0.0001      2341433  100.0000
 (              251.1053 ...              266.7368]            0      0.0000      2341433  100.0000
 (              266.7368 ...              282.3684]            0      0.0000      2341433  100.0000
 (              282.3684 ...              298.0000]            1      0.0000      2341434  100.0000
---------------------------------------------------------------------------------------------------
  Total                                                  2341434    100.0000
```
Selected trasholds:        
120 - 26 nodes     
110 - 32 nodes     
100 - 39 nodes   
I decided to continue with the network of 32 nodes:     
Found the ID numbers of nodes and the IDs of their clusters 
```
  1 "WASSERMA_S"  105     108
  2 "NEWMAN_M"    122     107
  3 "VLAHOV_D"    168     104 
  4 "BARABASI_A"  207     107 
  5 "LI_Y"        215     107 
  6 "ALBERT_R"    406     107 
  7 "LATKIN_C"    515     104 
  8 "HANDCOCK_M"  599     108 
  9 "SNIJDERS_T"  606     108  
 10 "WANG_X"      867     107 
 11 "WANG_H"      882     107 
 12 "ZHANG_Y"     1037    107 
 13 "MANDELL_W"   1322    104 
 14 "FOWLER_J"    1475    107 
 15 "CHRISTAK_N"  1522    107 
 16 "DUNBAR_R"    1592    107 
 17 "KRAUSE_J"    1670    107  
 18 "CROFT_D"     1707    107
 19 "JAMES_R"     1708    107
 20 "WANG_Y"      2039    107 
 21 "LOMI_A"      2298    108 
 22 "PATTISON_P"  2814    108 
 23 "HILL_R"      2842    107 
 24 "STEGLICH_C"  3086    108 
 25 "ROBINS_G"    3531    108 
 26 "ZHANG_Z"     3814    107 
 27 "LIU_J"       3900    107 
 28 "WANG_P"      4332    108 
 29 "ROBERTS_S"   9609    107 
 30 "ZHANG_X"     14209   107 
 31 "SHELDON_B"   19264   107 
 32 "FARINE_D"    23567   107 
```
Only 3 islands: 107 (162 nodes), 108 (51 nodes), 104 (37 nodes) -- they are the largest islands. 

## ACiA'' network 