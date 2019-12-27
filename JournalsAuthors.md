# Journals in coauthorship islands 

We are working with reduced networks
nAWsr x nWJr = AJ

WAsr_simpl: Rows=70792, Cols=93011
WJswr: Rows=70792, Cols=8943 
Normalize both with norm2.mcr (70792)  
Transposed nWAsr - as 1st
nWK - as 2nd
Multiply
`AJ`
```
==============================================================================
Info on 2-Mode Network 32. Multiplying N3 * N31 [2-Mode]_AJ (101954)
==============================================================================
Number of vertices (n): 101954
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0          10690
Number of lines with value#1              0         160057
----------------------------------------------------------
Total number of lines                     0         170747
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=93011, Cols=8943
Density [2-Mode] = 0.00020527
Average Degree = 3.34949095
```
Network Ct'and clustering. We choose the following clusters represented by:       
Wasserman - 12563    
Dunbar - 12370     
Newman - 12648    

Choose network Ct': (Islands - choose Network 24 and partition 39)     
Partition - Binarize Partition (mean "Select only authors belonging to given Island")     
Constant partiton with 8943 with 1 (as AJ 2-Mode Network: Rows=70792, Cols=8943)     
Binarize - as 1st     
Constant - as 2nd    
Fuse patitions      
Select AJ network - Operations - Extract 1-*       
WEIGHTED Input degree vector    
Partition   
Operations Vecor+Partition - Extract (take out) 2

To get labels we need to complete this with vector: 
Constant vector of 0 of set A (size of cluster that we search for)
Constant vector
Extracted vector
Fuse vectors
Vector - Info - we can see the labels (most important keywords for certain island)

Results:    
```
Wasserman: 

==============================================================================
78. Fusion of V77 and V76 (8985)
==============================================================================
Dimension: 8985
The lowest value:                         0.0000
The highest value:                      122.6032

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1        93                    122.6032   #SOC NETWORKS
         2       406                     25.1833   #J MATH SOCIOL
         3        96                     10.7500   PSYCHOMETRIKA
         4       592                      8.0833   J MATH PSYCHOL
         5       689                      7.3333   #SOCIOL METHOD RES
         6      1687                      7.1000   J CLASSIF
         7      1609                      7.0833   #QUAL QUANT
         8       521                      5.0417   SOCIOL METHODOL
         9       407                      4.0000   #J AM STAT ASSOC
        10      1091                      4.0000   #CONTEMP SOCIOL
        11        76                      3.9000   #AM SOCIOL REV
        12       619                      3.5929   #LECT NOTES COMPUT SC
        13        65                      3.5833   #AM J SOCIOL
        14       306                      3.5333   SCIENTOMETRICS
        15        78                      3.4000   #SOC FORCES
        16      1944                      3.3750   SOCIOL METHOD
        17       697                      3.1667   #BRIT J MATH STAT PSY
        18       151                      3.0000   #J AM SOC INFORM SCI
        19        69                      2.9762   #ANNU REV SOCIOL
        20       430                      2.7500   #SOC PSYCHOL QUART
        21       146                      2.5000   #INFORM PROCESS MANAG
        22      3381                      2.1863   PLOS ONE
        23      3581                      2.1667   #NETW SCI
        24      1804                      2.0000   POETICS
        25       803                      2.0000   SOCIOL REV
        26       800                      2.0000   #SOC SCI RES
        27      1118                      2.0000   #COMPUT STAT DATA AN
        28      3954                      1.9167   METHODS SER
        29        67                      1.9167   #ORGAN SCI
        30       586                      1.7500   SOCIOL PERSPECT
--------------------------------------------------------
Sum (all values):                       361.4732

Arithmetic mean:                          0.0402
Standard deviation:                       1.3459
```
```
Dunbar 
==============================================================================
82. Fusion of V81 and V80 (8959)
==============================================================================
Dimension: 8959
The lowest value:                         0.0000
The highest value:                        4.6667

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1       603                      4.6667   HUM NATURE-INT BIOS
         2       598                      4.1667   EVOL HUM BEHAV
         3      1654                      3.3333   PHILOS T R SOC B
         4        67                      2.9524   #SOC NETWORKS
         5      1101                      2.7500   #ANIM BEHAV
         6      3636                      2.5667   P ROY SOC B-BIOL SCI
         7      1534                      2.3333   #BIOL LETT-UK
         8       132                      2.2500   J THEOR BIOL
         9      4162                      2.2000   ROY SOC OPEN SCI
        10      1515                      2.0000   PERS INDIV DIFFER
        11      1489                      2.0000   TRENDS COGN SCI
        12       647                      2.0000   BEHAVIOUR
        13      3937                      1.7000   #SCI REP-UK
        14      1714                      1.6667   #COMPUT HUM BEHAV
        15      3355                      1.6190   PLOS ONE
        16       606                      1.5833   HUM NATURE-INT BIOSOC PERSPEC
        17      4552                      1.5714   ADAPT HUM BEHAV PHYS
        18       227                      1.5333   #P NATL ACAD SCI USA
        19      2331                      1.5000   BRIT J PSYCHOL
        20      4419                      1.2500   SOC COGN AFFECT NEUR
        21      7846                      1.0000   INT J DEV DISABIL
        22      1922                      1.0000   GROUP DYN-THEOR RES
        23       828                      1.0000   CURR DIR PSYCHOL SCI
        24      1646                      1.0000   BRIT J DEV PSYCHOL
        25       803                      1.0000   #SOC DEV
        26       775                      1.0000   J COMMUNITY APPL SOC
        27      1531                      1.0000   FOLIA PRIMATOL
        28      3059                      1.0000   HIST HUM SCI
        29      6087                      1.0000   UNDERST COMPLEX SYST
        30      5886                      1.0000   ORIG HUM BEHAV
--------------------------------------------------------
Sum (all values):                        79.8179
```
```
Newman: 
==============================================================================
86. Fusion of V85 and V84 (8956)
==============================================================================
Dimension: 8956
The lowest value:                         0.0000
The highest value:                       35.0167

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1        73                     35.0167   #PHYS REV E
         2       224                      8.6242   #P NATL ACAD SCI USA
         3       128                      5.2500   NATURE
         4       125                      4.7500   PHYS REV LETT
         5        64                      3.0000   #SOC NETWORKS
         6        24                      2.9167   SCIENCE
         7       590                      2.8333   #LECT NOTES COMPUT SC
         8       514                      2.7500   #EUR PHYS J B
         9        36                      2.5000   #AM J SOCIOL
        10       586                      2.0000   J STAT MECH-THEORY EXP
        11      3352                      1.9667   PLOS ONE
        12        75                      1.6667   SIAM REV
        13      2018                      1.3333   RELIAB ENG SYST SAFE
        14      3826                      1.3333   SECUR COMMUN NETW
        15      4182                      1.2500   NAT COMMUN
        16      3711                      1.1167   J COMPUT SCI-NETH
        17       277                      1.0833   SCIENTOMETRICS
        18      2822                      1.0333   J SUPERCOMPUT
        19       117                      1.0000   #INFORM PROCESS MANAG
        20      3654                      1.0000   COMM COM INF SC
        21      6592                      1.0000   SYMMETRY-BASEL
        22      1611                      1.0000   #ELECTRON LIBR
        23       754                      1.0000   CONTEMP PHYS
        24      1491                      1.0000   COMPUT PHYS COMMUN
        25       736                      1.0000   J CONSUM RES
        26       352                      1.0000   #J STAT PHYS
        27        41                      1.0000   #HARVARD BUS REV
        28        40                      1.0000   #ANNU REV SOCIOL
        29      5197                      1.0000   JPN J POLIT SCI
        30       577                      1.0000   PHYS LETT A
--------------------------------------------------------
Sum (all values):                       130.3313
```
