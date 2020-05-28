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
Should we count self-citations measures (as = loops / weighted outdegree)? 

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

Removed loops: the partition on islands is the same.   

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
Should I use simple islands for this approach? 

## ACiA'' network 
### Loops 
```
46. Loops from N18 (93011)
==============================================================================
Dimension: 93011
The lowest value:                         0.0000
The highest value:                       17.2891

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1        86                     17.2891   BURT_R
         2      7864                     14.2774   JUNG_J
         3      1592                      9.8323   DUNBAR_R
         4       122                      9.2594   NEWMAN_M
         5      1911                      8.2977   DOREIAN_P
         6       388                      6.6391   WELLMAN_B
         7      1019                      6.3846   LEYDESDO_L
         8       529                      5.0132   VALENTE_T
         9      2321                      4.4660   LITWIN_H
        10      3089                      4.4148   FRIEDKIN_N
--------------------------------------------------------
Sum (all values):                      1148.0449
```
Saved as ``ACiA''_loops``    
Should we count self-citations measures (as = loops / weighted outdegree)? 

### Islands -- general 
Removed loops    
[5, 200] 
```
==============================================================================
53. Canonized [Decreasing frequencies] C52 (93011)
==============================================================================
Dimension: 93011
The lowest value:    0
The highest value: 308

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     90616   97.4250     90616   97.4250 PERSON_B
         1       200    0.2150     90816   97.6401 #GRANOVET_M
         2        43    0.0462     90859   97.6863 PRENSKY_M
         3        36    0.0387     90895   97.7250 JENSEN_M
         4        34    0.0366     90929   97.7616 EISENHAR_K
         5        26    0.0280     90955   97.7895 WARD_S
         6        23    0.0247     90978   97.8142 CASTELLS_M
         7        22    0.0237     91000   97.8379 RHEINGOL_H
         8        19    0.0204     91019   97.8583 KAWACHI_I
         9        18    0.0194     91037   97.8777 BAUMGART_M
        10        17    0.0183     91054   97.8959 ROGERS_E
        11        16    0.0172     91070   97.9132 CLARK_F
        12        16    0.0172     91086   97.9304 PORTES_A
        13        15    0.0161     91101   97.9465 LATOUR_B
        14        15    0.0161     91116   97.9626 COHEN_J
        15        14    0.0151     91130   97.9777 WOOD_P
        16        14    0.0151     91144   97.9927 NOWAKOWS_M
        17        14    0.0151     91158   98.0078 MOOS_R
        18        13    0.0140     91171   98.0217 KUCHARSK_R
        19        13    0.0140     91184   98.0357 WILLIAMS_C
        20        13    0.0140     91197   98.0497 GAMBLE_C
        21        13    0.0140     91210   98.0637 KANTARCI_B
        22        12    0.0129     91222   98.0766 KURIHARA_K
        23        12    0.0129     91234   98.0895 DELUCA_M
        24        12    0.0129     91246   98.1024 WOOD_M
        25        12    0.0129     91258   98.1153 LEGER_A
        26        12    0.0129     91270   98.1282 NUNNALLY_J
        27        11    0.0118     91281   98.1400 VLAHOV_D
        28        11    0.0118     91292   98.1518 DUNBAR_R
        29        11    0.0118     91303   98.1637 TANAKA_S
        30        11    0.0118     91314   98.1755 HEWITT_A
        31        11    0.0118     91325   98.1873 ROSENBER_M
        32        10    0.0108     91335   98.1981 BARTON_A
        33        10    0.0108     91345   98.2088 KANDEL_D
        34        10    0.0108     91355   98.2196 MAJEED_A
        35        10    0.0108     91365   98.2303 MULLER_A
        36        10    0.0108     91375   98.2411 NETTLE_D
        37        10    0.0108     91385   98.2518 FOWLER_J
```
Island of 200 nodes looks interesting, it contains the authors both from SocSci and NetSci. Saved also 2-4, 5-10, 11-31, 32-53. Interesting to find some authors as Latour, Giddens, or O. Koltsova (Russian HSE).     

I decided to use the same approach: extract the islands for the authors with strong ties.     
Line weights 
```
51. Deleted loops in N18 (93011)
==============================================================================
Lowest value of line:               0.00009798
Highest value of line:              3.79259614

         Line Values                                   Frequency       Freq%      CumFreq  CumFreq%
---------------------------------------------------------------------------------------------------
 (                       ...                0.0001]          186      0.0079          186    0.0079
 (                0.0001 ...                0.1997]      2313179     98.7933      2313365   98.8012
 (                0.1997 ...                0.3993]        21217      0.9062      2334582   99.7074
 (                0.3993 ...                0.5989]         4852      0.2072      2339434   99.9146
 (                0.5989 ...                0.7985]          736      0.0314      2340170   99.9460
 (                0.7985 ...                0.9981]          239      0.0102      2340409   99.9562
 (                0.9981 ...                1.1977]          829      0.0354      2341238   99.9916
 (                1.1977 ...                1.3973]           77      0.0033      2341315   99.9949
 (                1.3973 ...                1.5969]           30      0.0013      2341345   99.9962
 (                1.5969 ...                1.7965]           28      0.0012      2341373   99.9974
 (                1.7965 ...                1.9962]           15      0.0006      2341388   99.9980
 (                1.9962 ...                2.1958]           18      0.0008      2341406   99.9988
 (                2.1958 ...                2.3954]            6      0.0003      2341412   99.9991
 (                2.3954 ...                2.5950]            7      0.0003      2341419   99.9994
 (                2.5950 ...                2.7946]            3      0.0001      2341422   99.9995
 (                2.7946 ...                2.9942]            4      0.0002      2341426   99.9997
 (                2.9942 ...                3.1938]            2      0.0001      2341428   99.9997
 (                3.1938 ...                3.3934]            4      0.0002      2341432   99.9999
 (                3.3934 ...                3.5930]            1      0.0000      2341433  100.0000
 (                3.5930 ...                3.7926]            1      0.0000      2341434  100.0000
---------------------------------------------------------------------------------------------------
  Total                                                  2341434    100.0000
```
Treshold 2.2 = 38 nodes 

```
  1 "#GRANOVET_M"    1      308 
  2 "BORGATTI_S"     31     308 
  3 "BURT_R"         86     308 
  4 "WASSERMA_S"     105    308 
  5 "NEWMAN_M"       122    308 
  6 "BARABASI_A"     207    308 
  7 "LI_Y"           215    308 
  8 "ALBERT_R"       406    308 
  9 "WATTS_D"        425    308 
 10 "MARSDEN_P"     519     308 
 11 "SNIJDERS_T"    606     308 
 12 "WANG_J"        771     308 
 13 "WANG_X"        867     308 
 14 "WANG_H"        882     308 
 15 "LEYDESDO_L"    1019    308 
 16 "ZHANG_Y"       1037    308 
 17 "FOWLER_J"      1475    275 
 18 "OSTROM_E"      1491    302 
 19 "STROGATZ_S"    1504    308 
 20 "CHRISTAK_N"    1522    275 
 21 "ROSENBER_M"    1854    281
 22 "DOREIAN_P"     1911    308 
 23 "WANG_Y"        2039    308 
 24 "FRIEDKIN_N"    3089    308 
 25 "SKVORETZ_J"    3532    0 
 26 "ZHANG_J"       3557    308 
 27 "ZHANG_Z"       3814    308 
 28 "LIU_J"         3900    308 
 29 "CHEN_Y"        4204    308 
 30 "LIU_Y"         4692    308 
 31 "EVERETT_M"     5567    308 
 32 "FARARO_T"      5695     0   
 33 "VYGOTSKY_L"    6776     0 
 34 "STEINHAU_H"    8193     281 
 35 "METZKE_C"      8773     281 
 36 "YANG_Y"        9845     308 
 37 "PITT_J"        12343    302 
 38 "CHARBONN_P"    48841    0 
```
Islands: 308 (200 nodes), 275 (10 nodes), 281 (11 nodes), 302 (8 nodes), in total 229 nodes. 
Should I use the simple islands approach instead? 
## Article 
### ACiA
```
I made a cut at level 50 in ACiA - draft picture attached.

I still don't know what to do with ACiA". The islands are not very interesting. I tried cuts at level 1.5 and at level 1.1. The draft pictures attached. Maybe components of cut at 1.1 of size > 3 ?
```
### ACiA''
```
I was analyzing the network ACiA''. Finally, I decided to look at the link islands [10,200]. We get 37 islands. The main island looks interesting. The remaining 36 islands are too many - I would select some interesting ones. I suggest the following changes

ACiAcut50.pdf ->  Figure 4

ACiA''isla(1).pdf  -> Figure 5
blue - initial node, yellow - intermediate, pink - terminal

ACiA''isla(2-37).pdf -> Figure 6
not all; select 6, 8 or 10 islands to be displayed

All three pictures are drafts - to be improved for the final version.
```
### Loops 
```
For loops I would make a Table for first 30 authors
                average     # of        #of     fractional
 n | author   | self-cite | self-cite | works | self-cite
 ---------------------------------------------------
 1   Dunbar R   6.47        589         91      9.83
 ...
ordered by average self-cite. 
```
I added some extra columns (% of self-citations to external citations, weighted outdegree). 