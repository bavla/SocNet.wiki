# LietzSN dataset 

[Here](https://github.com/bavla/SocNet/tree/master/Lietz) we have a dataset collected by Lietz.     
Vlado translated it to Pajek format.   
We got:    
* `WA net` 
* `WK net` 
* `year.clu`
* `type.clu`
* `domain.clu`

## Keywords analysis 

```
==============================================================================
Info on 2-Mode Network 1. C:\Mail.Ru Cloud\ANR HSE\ANR Projects\SNA Vlado Batagelj\Comparison\LietzSN\WK.net [2-Mode] (48787)
==============================================================================
Number of vertices (n): 48787
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                202181              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=25760, Cols=23027
Density [2-Mode] = 0.00034085
Average Degree = 8.28831451
```
### Indegree
```
==============================================================================
1. Input Degree of N1 (48787)
==============================================================================
Dimension: 48787
The lowest value:                         0.0000
The highest value:                     3091.0000

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1     28832                   3091.0000   COMMUNITY
         2     47810                   2806.0000   USER
         3     44894                   2239.0000   SOCIAL_NETWORK_ANALYSIS
         4     44532                   1681.0000   SOCIAL_CAPITAL
         5     33154                   1598.0000   FRIEND
         6     45181                   1452.0000   SOCIAL_SUPPORT
         7     35952                   1310.0000   INTERNET
         8     40285                   1185.0000   OPPORTUNITY
         9     47381                   1170.0000   TRUST
        10     48304                    993.0000   WEB
        11     44787                    940.0000   SOCIAL_INTERACTION
        12     40381                    908.0000   ORGANIZATIONAL
        13     35422                    872.0000   INNOVATION
        14     28519                    848.0000   COLLABORATION
        15     39497                    824.0000   NETWORK_STRUCTURE
        16     32319                    742.0000   EVOLVE
        17     32521                    738.0000   FACEBOOK
        18     26967                    733.0000   AVERAGE
        19     29612                    728.0000   COOPERATION
        20     47962                    728.0000   VARIETY_OF
        21     29077                    715.0000   COMPLEX_NETWORK
        22     45092                    679.0000   SOCIAL_RELATIONSHIP
        23     44991                    650.0000   SOCIAL_NETWORK_SITE
        24     45173                    649.0000   SOCIAL_STRUCTURE
        25     33170                    613.0000   FRIENDSHIP
        26     39215                    611.0000   NETWORK_ANALYSIS
        27     40487                    599.0000   ORGANIZE
        28     40134                    598.0000   ONLINE_SOCIAL_NETWORK
        29     25761                    573.0000   
        30     27912                    555.0000   CENTRALITY
--------------------------------------------------------
Sum (all values):                    202181.0000
```
### Outdegree
```
==============================================================================
Output degree centrality of 1. C:\Mail.Ru Cloud\ANR HSE\ANR Projects\SNA Vlado Batagelj\Comparison\LietzSN\WK.net [2-Mode] (48787)
==============================================================================
 Time spent:  0:00:00

==============================================================================
2. Output Degree of N1 (48787)
==============================================================================
Dimension: 48787
The lowest value:                         0.0000
The highest value:                       31.0000

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1     12482                     31.0000   HUSTAD_2008_PROCEEDINGS_323
         2      6827                     30.0000   ROMERO_2003_S_76
         3     21794                     30.0000   VASILEIA_2011_PROCEEDINGS_447
         4     14661                     29.0000   HARUECHA_2009_JCDL_391
         5     24164                     29.0000   MARCA_2012_C_3
         6     20095                     29.0000   GHAZNAVI_2011_PROCEEDINGS_681
         7     18275                     28.0000   PETRAITE_2010_PROCEEDINGS_351
         8     25146                     27.0000   SWAN_2012_J_10.2196/jmir.1988
         9     10457                     27.0000   ELENURM_2007_PROCEEDINGS_285
        10     20704                     27.0000   LI_2011_C_364
        11      2351                     27.0000   NEAIGUS_1994_S_67
        12     18539                     27.0000   SHOIKOVA_2010_INTERNATIONAL_5768
        13     17406                     27.0000   HENRY_2010_INTERNATIONAL_5106
        14     12772                     26.0000   LIVIERAT_2008_PROCEEDINGS_279
        15     24078                     26.0000   LU_2012_D_44
        16     12008                     26.0000   CHUN_2008_IMC'08_57
        17     11968                     26.0000   CHARLTON_2008_ITICSE_342
        18     11652                     26.0000   ZHOU_2007_I_460
        19     23158                     26.0000   FRIEMEL_2012_S_346
        20     22677                     26.0000   CHENG_2012_I_1558
        21     18598                     26.0000   ST_2010_C_1926
        22     17209                     26.0000   GALLEN_2010_INTERNATIONAL_3733
        23     16409                     26.0000   ABBAS_2010_INTERNATIONAL_3965
        24     16035                     25.0000   ULIERU_2009_IEEE_17
        25     15809                     25.0000   SHNEIDER_2009_C_7
        26     22387                     25.0000   BHASKAR_2012_INTERNATIONAL_3378
        27      5390                     25.0000   OLSSON_2001_E_85
        28     10177                     25.0000   BOULOS_2007_H_2
        29     20265                     25.0000   HEIDLER_2011_M_461
        30     20225                     25.0000   HAMPTON_2011_N_1031
--------------------------------------------------------
Sum (all values):                    202181.0000
```

## KK network 

### KK regular 

WKr
Transpose, choose as 1st netw     
WKr - choose as 2nd     
Multiply     
KK
```
==============================================================================
3. Multiplying N2 * N1 [1-Mode] (23027)
==============================================================================
Number of vertices (n): 23027
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1         998879              0
Number of lines with value#1         230216              0
----------------------------------------------------------
Total number of lines               1229095              0
----------------------------------------------------------
Number of loops                       23027              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density [loops allowed] = 0.00231799
Average Degree = 106.75250793
```
Arcs to Edges -- Bidirected only, MIN -- Remove loops   
`KKreg`

Reduction: 
Look at line values    
Remove lines with values lower then (60)     
Got the network of 117 nodes    

Islands [2, 50]     
Got 138 islands    
```
      1        50    0.2171     22721   98.6711 BLOG
         2         7    0.0304     22728   98.7015 ACETYL_CHOLINE_ESTERASE
         3         5    0.0217     22733   98.7232 BRIDGE_DECK
         4         4    0.0174     22737   98.7406 COMPLETE_RESIDUATED_LATTICE
         5         4    0.0174     22741   98.7580 GAP_OF2SUBSPACE
         6         4    0.0174     22745   98.7754 CHAIN_REFERRAL_SAMPLE
         7         4    0.0174     22749   98.7927 HEADQUARTERS
         8         4    0.0174     22753   98.8101 ATRIAL_FIBRILLATION
         9         4    0.0174     22757   98.8275 ACYLASE_LIPASE
        10         3    0.0130     22760   98.8405 CANDECOMP
        11         3    0.0130     22763   98.8535 DUP
        12         3    0.0130     22766   98.8665 ACTOR_NETWORK
        13         3    0.0130     22769   98.8796 INJECTION_DRUG_USE
        14         3    0.0130     22772   98.8926 DELAY_TOLERANT_NETWORK
        15         3    0.0130     22775   98.9056 COMPLETE_INFLUENCE
        16         3    0.0130     22778   98.9187 AZEOTROPE
        17         3    0.0130     22781   98.9317 AEROASSISTED_SPACE_RENDEZVOUS
        18         3    0.0130     22784   98.9447 GIDDEN
        19         3    0.0130     22787   98.9577 CORPORATE_SOCIAL_RESPONSIBILITY
        20         3    0.0130     22790   98.9708 DIRECT&INDIRECT_TIE
        21         3    0.0130     22793   98.9838 BURNE_MOUTH_DISORDER
```
Others are pairs    

21 islands of 122 nodes    

## KK normalized

WK.net   
Play macro norm2.mcr (25760)     
Normalized network Transpose 2-mode     
`KKnorm network`    
```
==============================================================================
13. Multiplying N12 * N11 [1-Mode] (23027)
==============================================================================
Number of vertices (n): 23027
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1             11              0
Number of lines with value#1        1229084              0
----------------------------------------------------------
Total number of lines               1229095              0
----------------------------------------------------------
Number of loops                       23027              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density [loops allowed] = 0.00231799
Average Degree = 106.75250793
```
Arcs to Edges -- Bidirected only, MIN 
Get Loops + 30    
```
==============================================================================
10. Loops from N14 (23027)
==============================================================================
Dimension: 23027
The lowest value:                         0.0012
The highest value:                      573.0000

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1         1                    573.0000   
         2     19421                    163.0826   SOCIAL_SUPPORT
         3     19134                    105.6536   SOCIAL_NETWORK_ANALYSIS
         4      3072                     73.7967   COMMUNITY
         5     18772                     50.1255   SOCIAL_CAPITAL
         6      7394                     45.9935   FRIEND
         7     22050                     43.5851   USER
         8     19413                     35.8713   SOCIAL_STRUCTURE
         9      2152                     27.3791   CENTRALITY
        10      9662                     26.0541   INNOVATION
        11     21621                     25.9971   TRUST
        12     14621                     25.7954   ORGANIZATIONAL
        13     19332                     25.7138   SOCIAL_RELATIONSHIP
        14     19027                     24.8978   SOCIAL_INTERACTION
        15     14525                     23.4166   OPPORTUNITY
        16     10192                     22.8595   INTERNET
        17     13737                     21.7220   NETWORK_STRUCTURE
        18      1207                     21.2707   AVERAGE
        19      7410                     19.9492   FRIENDSHIP
        20     19426                     19.3222   SOCIAL_SUPPORT_NETWORK
        21     22544                     18.9125   WEB
        22     11604                     17.5033   LONELINESS
        23     13455                     16.9493   NETWORK_ANALYSIS
        24     19328                     16.8651   SOCIAL_RELATION
        25      3317                     16.6638   COMPLEX_NETWORK
        26     19359                     16.2166   SOCIAL_SCIENCE
        27     19453                     15.7832   SOCIAL_TIE
        28     22202                     14.6690   VARIETY_OF
        29      3544                     14.5803   CONNECTIVITY
        30      3852                     13.9333   COOPERATION
--------------------------------------------------------
Sum (all values):                      5524.7835
```
Remove loops  
`KKnorm`

Reduction:    
Line cut at 1 - 84 nodes      
Islands [2, 50] -- 429 islands
```
      1        50    0.2171     22013   95.5965 AVERAGE
         2         7    0.0304     22020   95.6269 ACETYL_CHOLINE_ESTERASE
         3         5    0.0217     22025   95.6486 ENERGY_INFRASTRUCTURE
         4         5    0.0217     22030   95.6703 ATPG
         5         5    0.0217     22035   95.6920 JOINT_ATTENTION
         6         5    0.0217     22040   95.7137 NEUPAL_NETWOPK
         7         5    0.0217     22045   95.7354 COLLECTIVENESS
         8         5    0.0217     22050   95.7572 CONTEXTUALIZED_RESEARCH
         9         5    0.0217     22055   95.7789 BRIDGE_DECK
        10         5    0.0217     22060   95.8006 DIPTERA
        11         5    0.0217     22065   95.8223 EXCHANGE_NETWORK
```
of size 4 -- 12-39 clusters
of size 3 -- 40-109 clusters
others are pairs    

Islands 1-11: 102 nodes    




