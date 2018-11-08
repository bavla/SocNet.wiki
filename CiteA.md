# Citations among authors
Chapter 2, p.44   
Acite=t(WAr) * nCiteR * WAr    

The value of element Acite[u;v] is equal to the number of citations from works coauthored by u to works coauthored by v.

CiteR      
norm1.mcr (70792)    
Transform - 1-mode to 2-mode    

Transposed + Transformed CiteR to 2-mode - Multiply     
Multiplied + WAr - Multiply   
```
==============================================================================
9. Multiplying N6 * N3 [1-Mode] (93012)
==============================================================================
Number of vertices (n): 93012
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1          80172              0
Number of lines with value#1        2280700              0
----------------------------------------------------------
Total number of lines               2360872              0
----------------------------------------------------------
Number of loops                       11685              0
Number of multiple lines                  0              0
----------------------------------------------------------
Density [loops allowed] = 0.00027289
Average Degree = 50.76489055

```
! Get loops = self-citation. To get the idea we need to devide this number by weighted outdegree / indegree 

Remove Loops 

```
==============================================================================
10. ACite (93012)
==============================================================================
Number of vertices (n): 93012
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1          79335              0
Number of lines with value#1        2269852              0
----------------------------------------------------------
Total number of lines               2349187              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------
Density1 [loops allowed]    = 0.00027154
Density2 [no loops allowed] = 0.00027155
Average Degree = 50.51363265
``` 

### Islands 
Looked

## Network without Wasserman(1994) 
### Not normalized version    
CiteR - delete node 33   
WAr - delete node 33   
the same procedure (without norm)   

```
==============================================================================
8. Multiplying N7 * N4 [1-Mode] (93012)
==============================================================================
Number of vertices (n): 93012
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1        1171271              0
Number of lines with value#1        1172385              0
----------------------------------------------------------
Total number of lines               2343656              0
----------------------------------------------------------
Number of loops                       11685              0
Number of multiple lines                  0              0
----------------------------------------------------------
Density [loops allowed] = 0.00027090
Average Degree = 50.39470176
``` 
Remove Loops    
Look for Islands   

Largest island: combination of large N of citations (to Wasserman, Granovetter, Boyd, Newman) blured with the Chinese cloud. This contatains well-known researchers from social networks and complex networks fields.   

### Normalized version 
Then we made normalized version without Wasserman and run the same procedures. Islands [5, 200] 
```
==============================================================================
13. ACiteN (93012)
==============================================================================
Number of vertices (n): 93012
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1          80309              0
Number of lines with value#1        2251662              0
----------------------------------------------------------
Total number of lines               2331971              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density1 [loops allowed]    = 0.00026955
Density2 [no loops allowed] = 0.00026956
Average Degree = 50.14344386
```
* saved Main Island
* saved Islands from 2 to 22 (up to 10 size) 

# Citations among authors - with WAsr network 

CiteA_new=t(WAsr) * nCiteR * WAsr     

WAsr - simplified network - Tranpose 

CiteR
```
==============================================================================
2. C:\Mail.Ru Cloud\ANR HSE\ANR Projects\SNA Vlado Batagelj\Final\Obtained networks\Reduced nets\CiteR.net (70792)
==============================================================================
Number of vertices (n): 70792
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                398199              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density1 [loops allowed]    = 0.00007946
Density2 [no loops allowed] = 0.00007946
Average Degree = 11.24983049
```
norm1.mcr (70792)
Transform - 1-mode to 2-mode
```
==============================================================================
Info on 2-Mode Network 5. 2-Mode Network obtained from N4 (141584)
==============================================================================
Number of vertices (n): 141584
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1           8838              0
Number of lines with value#1         389361              0
----------------------------------------------------------
Total number of lines                398199              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------
2-Mode Network: Rows=70792, Cols=70792
```
Transposed WAsr net + Transformed CiteR to 2-mode - Multiply networks 
```
==============================================================================
Info on 2-Mode Network 6. Multiplying N3 * N5 [2-Mode] (163803)
==============================================================================
Number of vertices (n): 163803
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0          22787
Number of lines with value#1              0         975640
----------------------------------------------------------
Total number of lines                     0         998427
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------
2-Mode Network: Rows=93011, Cols=70792
```
Multiplied + WAr - Multiply
```
==============================================================================
7. Multiplying N6 * N1 [1-Mode] (93011)
==============================================================================
Number of vertices (n): 93011
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1          69341              0
Number of lines with value#1        2283778              0
----------------------------------------------------------
Total number of lines               2353119              0
----------------------------------------------------------
Number of loops                       11685              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density [loops allowed] = 0.00027200
Average Degree = 50.59872488
```
= CiteA_new      
loops     
loops/ weighted indegree   
(saved vectors)    

delete loops
```
==============================================================================
8. Deleted loops in N7 (93011)
==============================================================================
Number of vertices (n): 93011
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1          68438              0
Number of lines with value#1        2272996              0
----------------------------------------------------------
Total number of lines               2341434              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density1 [loops allowed]    = 0.00027065
Density2 [no loops allowed] = 0.00027066
Average Degree = 50.34746428
```

## General Islands [5,200]
414 islands   
```
==============================================================================
2. Canonized [Decreasing frequencies] C1 (93011)
==============================================================================
Dimension: 93011
The lowest value:    0
The highest value: 414

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     89593   96.3252     89593   96.3252 PERSON_B
         1       200    0.2150     89793   96.5402 #GRANOVET_M
         2        66    0.0710     89859   96.6112 MAGLIANO_L
         3        41    0.0441     89900   96.6552 MOOS_R
         4        26    0.0280     89926   96.6832 KNOWLTON_A
         5        25    0.0269     89951   96.7101 BOURDIEU_P
         6        24    0.0258     89975   96.7359 CARPENTE_J
         7        24    0.0258     89999   96.7617 SMITH_A
         8        24    0.0258     90023   96.7875 LIMA_J
         9        23    0.0247     90046   96.8122 HAN_S
        10        21    0.0226     90067   96.8348 LOCKE_J
        11        20    0.0215     90087   96.8563 MARSHALL_S
        12        20    0.0215     90107   96.8778 CARPENTE_S
        13        19    0.0204     90126   96.8982 FINSET_A
        14        18    0.0194     90144   96.9176 BORN_G
        15        18    0.0194     90162   96.9369 MARTINEZ_M
        16        18    0.0194     90180   96.9563 BAUMGART_M
        17        17    0.0183     90197   96.9746 ROZANSKI_A
        18        17    0.0183     90214   96.9928 KARLSEN_S
        19        17    0.0183     90231   97.0111 MOON_A
        20        16    0.0172     90247   97.0283 EKLUND_M
        21        15    0.0161     90262   97.0444 ADEWOLE_K
        22        14    0.0151     90276   97.0595 MOORE_E
        23        14    0.0151     90290   97.0745 BEHRMAN_J
        24        14    0.0151     90304   97.0896 STARR_J
        25        14    0.0151     90318   97.1046 KURIHARA_K
        26        14    0.0151     90332   97.1197 TAYLOR_S
        27        13    0.0140     90345   97.1337 WEINSTEI_A
        28        13    0.0140     90358   97.1476 WOOD_D
        29        13    0.0140     90371   97.1616 DOMHOFF_G
        30        13    0.0140     90384   97.1756 SEMENZA_J
        31        13    0.0140     90397   97.1896 FIGUEROA_J
        32        13    0.0140     90410   97.2036 ARORA_V
        33        13    0.0140     90423   97.2175 GIANFRED_V
        34        13    0.0140     90436   97.2315 VIVACQUA_A
        35        13    0.0140     90449   97.2455 TORVIK_V
        36        13    0.0140     90462   97.2595 SUGIYAMA_M
        37        13    0.0140     90475   97.2734 ALONSO_M
        38        12    0.0129     90487   97.2863 PEREIRA_D
        39        12    0.0129     90499   97.2992 TUCKER_J
        40        12    0.0129     90511   97.3121 GAGLIARD_C
        41        12    0.0129     90523   97.3250 DELUCA_M
        42        12    0.0129     90535   97.3379 GOSLING_S
        43        12    0.0129     90547   97.3509 MARTINEZ_N
        44        12    0.0129     90559   97.3638 SOKHEY_A
        45        12    0.0129     90571   97.3767 ROMANELL_F
        46        12    0.0129     90583   97.3896 LEGER_A
        47        12    0.0129     90595   97.4025 BRENDGEN_M
        48        12    0.0129     90607   97.4154 GOLBECK_J
        49        11    0.0118     90618   97.4272 ADAM_B
        50        11    0.0118     90629   97.4390 SWANSON_D
        51        11    0.0118     90640   97.4508 BLAND_S
        52        11    0.0118     90651   97.4627 BAREFOOT_J
        53        11    0.0118     90662   97.4745 FINFGELD_D
        54        11    0.0118     90673   97.4863 HEWITT_A
        55        11    0.0118     90684   97.4981 LUIS_L
        56        11    0.0118     90695   97.5100 BANDIERA_O
        57        11    0.0118     90706   97.5218 MOSTAFA_M
        58        11    0.0118     90717   97.5336 SILVERTO_J
        59        11    0.0118     90728   97.5455 KRAUSE_J
        60        11    0.0118     90739   97.5573 HEATHERL_R
```
Loops    
Loops/Weighted indegree     
saved as vectors     
