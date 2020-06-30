## WKl 

```
==============================================================================
Info on 2-Mode Network 1. C:\Mail.Ru Cloud\ANR HSE\ANR Projects\SNA Vlado Batagelj\Comparison\LietzSN\WKl.net [2-Mode] (48787)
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
Indegree
```
==============================================================================
9. Input Degree of N1 (48787)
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

(The following analysis was done in December 2019) 
# KK network 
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