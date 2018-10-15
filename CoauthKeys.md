# Key words in coauthorship islands

File Analysis Reduced(2).paj 

We are working with reduced networks     
nAWr x nWKr = AK       
WAr: Rows=70792, Cols=93012       
WKr: Rows=70792, Cols=32409    
Normalized with norm2.mcr   
Transposed nWAr - as 1st   
nWK - as 2nd   
Multiply   
AK    
```
==============================================================================
Info on 2-Mode Network 12. AK (125421)
==============================================================================
Number of vertices (n): 125421
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0             53
Number of lines with value#1              0        2935937
----------------------------------------------------------
Total number of lines                     0        2935990
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------
2-Mode Network: Rows=93012, Cols=32409
Density [2-Mode] = 0.00097398
Average Degree = 46.81815645
```

## Key words for a given island 
Ct` network 
Ct` clustering with islands (58. Islands [Line Weights /Simple] in N25 [2,50] (93012)) 

## Islands with large weights of lines 
Partition - Binarize Partition (mean "Select only authors belonging to given Island") 
```
==============================================================================
33. Binarized C31 [2] (93012)
==============================================================================
Dimension: 93012
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:  

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     92989   99.9753     92989   99.9753 PERSON_B
         1        23    0.0247     93012  100.0000 NEAIGUS_A
 ----------------------------------------------------------------
       Sum     93012  100.0000
```
Constant partiton with 32409 with 1 (as AK 2-Mode Network: Rows=93012, Cols=32409)  
Binarize - 1st    
Constant - 2nd    
Fuse patitions    
```
==============================================================================
35. Fusion of C33 and C34 (125421)
==============================================================================
Dimension: 125421   
The lowest value:  0
The highest value: 2

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     92989   74.1415     92989   74.1415         1
         1        23    0.0183     93012   74.1598       521
         2     32409   25.8402    125421  100.0000     93013
 ----------------------------------------------------------------
       Sum    125421  100.0000
```
Select AK network   
Operations - Extract 1-*  
this network should be used later     
```
Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1        23    0.0709        23    0.0709 NEAIGUS_A
         2     32409   99.9291     32432  100.0000 life
 ----------------------------------------------------------------
       Sum     32432  100.0000
```

Compute weighted indegree vector. But we have also values on A, we need to set them =0:  
We need to Extract the K part    

Input degree vector   
Partition   
Vecor+Partition - Extract (take out) 2   

To get labels we need to complete this with vector   
Constant vector of 0 of set A (size of cluster that we search for)   
Constant vector   
Extracted vector    
Fuse vectors   

Vector - Info - we can see the labels (most important keywords for certain island) 

```
Barabasi 
         1        30                      8.0000   network
         2        31                      7.0000   model
         3       246                      7.0000   time
         4        25                      7.0000   social
         5       153                      7.0000   scale
         6       299                      7.0000   dynamics
         7        17                      7.0000   community
         8       134                      7.0000   web
         
Borgatti

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1       244                      4.0000   world
         2        14                      4.0000   disease
         3        27                      4.0000   model
         4        54                      4.0000   structural
         5        26                      4.0000   network
         6        96                      4.0000   structure
         7        95                      4.0000   role
         8        21                      4.0000   social
         9       334                      4.0000   exchange
        10        78                      4.0000   graph
--------------------------------------------------------
Sum (all values):                       880.0000

Fowler, Christakis 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1       127                      3.0000   group
         2       507                      3.0000   population
         3       506                      3.0000   association
         4       991                      3.0000   mobilization
         5       977                      3.0000   facebook
         6       975                      3.0000   ownership
         7       486                      3.0000   child
         8      1946                      3.0000   weight
         9       242                      3.0000   national
        10       120                      3.0000   state
--------------------------------------------------------
Sum (all values):                      1250.0000

Robins and Pattison 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1        63                      2.0000   complex
         2       255                      2.0000   difference
         3      4081                      2.0000   wireless
         4       126                      2.0000   group
         5       506                      2.0000   population
         6       505                      2.0000   association
         7      1011                      2.0000   ground
         8      2018                      2.0000   chain
         9       501                      2.0000   perceive
        10       248                      2.0000   similarity
--------------------------------------------------------
Sum (all values):                       856.0000

Snijders

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1       250                      4.0000   similarity
         2       452                      4.0000   peer
         3        27                      4.0000   model
         4        26                      4.0000   network
         5       431                      4.0000   family
         6      1479                      4.0000   orient
         7        91                      4.0000   use
         8      1467                      4.0000   actor
         9        21                      4.0000   social
        10       321                      4.0000   behavior
--------------------------------------------------------
Sum (all values):                       947.0000

Grabowska 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1        26                      8.0000   network
         2       242                      7.0000   time
         3        27                      7.0000   model
         4        13                      7.0000   community
         5        21                      7.0000   social
         6       149                      7.0000   scale
         7       295                      7.0000   dynamics
         8       130                      7.0000   web
         9       244                      6.0000   world
        10       321                      6.0000   behavior
--------------------------------------------------------
Sum (all values):                      1351.0000

Ma J. 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1        28                      6.0000   network
         2        23                      6.0000   social
         3      2498                      6.0000   ranking
         4        15                      5.0000   community
         5       124                      5.0000   link
         6       246                      5.0000   world
         7       241                      5.0000   framework
         8        29                      5.0000   model
         9        57                      5.0000   evolution
        10      1848                      5.0000   attack
--------------------------------------------------------
Sum (all values):                      4184.0000


Litwin 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1        32                     14.0000   social
         2       206                     13.0000   older
         3        37                     13.0000   network
         4        29                     12.0000   health
         5        21                     12.0000   support
         6        16                     12.0000   life
         7       245                     11.0000   people
         8       203                     10.0000   adult
         9      2724                     10.0000   israel
        10       442                      9.0000   family
--------------------------------------------------------
Sum (all values):                      1015.0000
```

## Islands with largest number of nodes     
Ct` 
Islands [2,50] Partition     
Canonical partition on complete network    

Identify interesting islands. We decided to look at some largest islands. Look at the distribution, and select +M islands. 
Extracted Islands [1-26]      
Drow the islands      
Visually inspected     
Select some - we selected island 1,2,3 [ID of Island]  

Island 2     
```
      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1        40                     21.0000   social
         2        45                     20.0000   network
         3       313                     12.0000   new
         4       110                     11.0000   use
         5        29                      9.0000   support
         6       115                      9.0000   structure
         7        54                      9.0000   knowledge
         8       352                      9.0000   risk
         9       320                      9.0000   networking
        10        32                      9.0000   community
        11        25                      8.0000   woman
        12       151                      8.0000   analysis
        13       147                      8.0000   group
        14       286                      8.0000   relationship
        15       129                      8.0000   drug
        16      1009                      7.0000   resource
        17       491                      7.0000   education
        18       118                      7.0000   hiv
        19       438                      7.0000   survey
        20        96                      7.0000   user
        21        46                      7.0000   model
        22       708                      7.0000   online
        23       353                      7.0000   exchange
        24       341                      7.0000   share
        25       340                      7.0000   behavior
        26       305                      7.0000   intervention
        27       145                      7.0000   information
        28       527                      7.0000   population
        29       249                      6.0000   city
        30       495                      6.0000   integration
        31       119                      6.0000   factor
        32       117                      6.0000   man
        33       114                      6.0000   role
        34       435                      6.0000   abuse
        35       105                      6.0000   human
        36        49                      6.0000   base
        37       781                      6.0000   young
        38        93                      6.0000   datum
        39       370                      6.0000   self
        40       709                      6.0000   site
        41        87                      6.0000   approach
        42        84                      6.0000   complex
        43       163                      6.0000   pattern
        44       325                      6.0000   communication
        45       648                      6.0000   environment
        46        37                      6.0000   health
        47       142                      6.0000   international
        48       140                      6.0000   state
        49       555                      6.0000   transition
        50       124                      5.0000   injection
--------------------------------------------------------
Sum (all values):                      2272.0000
```
Island 1 (35 nodes)
```
      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1      1845                     22.0000   uganda
         2        52                     21.0000   social
         3        57                     20.0000   network
         4       776                     18.0000   south
         5       291                     15.0000   experience
         6        99                     14.0000   approach
         7       235                     11.0000   epidemiology
         8      1852                     11.0000   match
         9       230                     11.0000   case
        10      3654                     11.0000   overlap
        11       451                     11.0000   rural
        12      7004                     11.0000   tb
        13      3355                     11.0000   molecular
        14      1639                     11.0000   metaanalysis
        15     12826                     11.0000   pmca
        16       799                     11.0000   prevalence
        17       193                     11.0000   africa
        18       185                     11.0000   development
        19      2926                     11.0000   tuberculosis
        20      2924                     11.0000   mycobacterium
        21        44                     11.0000   community
        22       709                     11.0000   area
        23       174                     11.0000   transmission
        24      5580                     11.0000   genotype
        25       622                     11.0000   spatial
        26       153                     11.0000   link
        27       580                     11.0000   innovation
        28       579                     11.0000   market
        29     18558                     11.0000   seemingly
        30     18557                     11.0000   unconnected
        31      1151                     11.0000   learn
        32        70                     11.0000   high
        33      2207                     11.0000   capacity
        34       130                     11.0000   hiv
        35      1045                     11.0000   develop
        36      1043                     11.0000   agricultural
        37      2051                     11.0000   chain
        38       352                      8.0000   behavior
        39       160                      8.0000   collaborative
        40      1987                      7.0000   location
        41      1907                      7.0000   preventive
        42       227                      7.0000   trial
        43       108                      7.0000   user
        44       213                      7.0000   randomize
        45      1613                      7.0000   saharan
        46       781                      7.0000   cluster
        47       763                      7.0000   issue
        48      6023                      7.0000   resistant
        49      5615                      7.0000   multidisciplinary
        50      2797                      7.0000   sub
        51       166                      7.0000   identify
        52     10669                      7.0000   isoniazid
        53       326                      7.0000   dynamics
        54      1209                      7.0000   recent
        55       141                      7.0000   drug
        56       134                      7.0000   therapy
        57      4270                      7.0000   incidence
        58       157                      6.0000   information
        59      1127                      6.0000   media
        60      1627                      5.0000   preference
        61      1584                      5.0000   setting
        62       791                      5.0000   behavioral
        63       390                      5.0000   natural
        64        90                      5.0000   organization
        65      1389                      5.0000   reciprocity
        66       339                      5.0000   technology
        67      1316                      5.0000   agreement
        68      1293                      5.0000   synthesis
        69      1244                      5.0000   crisis
        70      1193                      5.0000   elementary
        71      2222                      5.0000   situation
        72      8458                      5.0000   coercive
        73      2107                      5.0000   emergency
        74       518                      5.0000   child
        75       514                      5.0000   school
        76     31269                      4.0000   socialstory
        77     31268                      4.0000   storyboard
        78        58                      4.0000   model
        79      3704                      4.0000   consideration
        80      1842                      4.0000   green
        81       114                      4.0000   influence
        82      3661                      4.0000   storytelling
        83       448                      4.0000   exposure
        84      1748                      4.0000   owner
        85      1661                      4.0000   special
        86       774                      4.0000   acceptance
        87      1546                      4.0000   intention
        88      6144                      4.0000   emission
        89       758                      4.0000   cohort
        90       353                      4.0000   share
        91       172                      4.0000   control
        92       171                      4.0000   impact
        93     10839                      4.0000   elearning
        94        41                      4.0000   support
        95      5218                      4.0000   car
        96      2547                      4.0000   operative
        97      1180                      4.0000   attitude
        98      4717                      4.0000   air
        99      9160                      4.0000   twitter
       100      4569                      4.0000   vehicle
--------------------------------------------------------
Sum (all values):                       932.0000
```
Island 3 
```
      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1      3717                     19.0000   radiation
         2       222                     19.0000   public
         3      1356                     19.0000   open
         4      1298                     19.0000   measurement
         5       646                     19.0000   environment
         6       626                     19.0000   project
         7       146                     19.0000   collaborative
         8     17722                     19.0000   radioactivity
         9        30                      2.0000   community
        10      7598                      2.0000   multimedia
        11      3749                      2.0000   ethics
        12       460                      2.0000   characteristic
        13      7352                      2.0000   computerized
        14       448                      2.0000   family
        15       108                      2.0000   use
        16        94                      2.0000   user
        17      1513                      2.0000   cancer
        18      1474                      2.0000   clinical
        19        44                      2.0000   model
        20      2728                      2.0000   medicine
        21       339                      2.0000   share
        22      2679                      2.0000   autonomy
        23       325                      2.0000   technology
        24       323                      2.0000   communication
        25       639                      2.0000   distribution
        26       629                      2.0000   internet
        27       143                      2.0000   information
        28      1113                      2.0000   media
        29       270                      2.0000   live
        30      4132                      2.0000   indirect
  ---------------------------------------------------
```

- Take the names and extract the island, and look at the key words 
- To look at the Google Scholar - works of some authors from islands and check if they are connected to key words. 

------
TBD:    

We can make 2-mode Ps-cores in AK (groups of authors strongly connected to certain groups of keywords)

(???)    
Indegree weighted    
2-modes     
Operations - Vector + Partition     
Got Vector     
Created Constant Vector with N of Rows    
Fused   
Inspected    
```
==============================================================================
32. Fusion of V31 and V30 (125421)
==============================================================================
Dimension: 125421
The lowest value:                         0.0000
The highest value:                     4244.0460

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1     93029                   4244.0460   social
         2     93034                   3964.1050   network
         3     93140                    896.4772   analysis
         4     93035                    732.6370   model
         5     93021                    603.4492   community
         6     93038                    589.4807   base
         7     93099                    556.5547   use
         8     93134                    526.7545   information
         9     93697                    513.9851   online
        10     93309                    474.0482   networking
        11     94104                    422.2906   media
        12     93329                    414.1860   behavior
        13     93026                    395.8495   health
        14     93082                    380.6070   datum
        15     93314                    358.2221   communication
        16     93086                    344.3420   graph
        17     93018                    337.8947   support
        18     93221                    329.4570   study
        19     93085                    306.7610   user
        20     93138                    306.1206   web
        21     93620                    303.2895   internet
        22     93986                    294.3583   facebook
        23     93530                    276.3267   management
        24     93104                    274.1605   structure
        25     93043                    268.7364   knowledge
        26     93698                    268.2910   site
        27     93316                    257.4453   technology
        28     93303                    251.5354   dynamics
        29     93073                    248.0051   complex
        30     93100                    246.8650   service
        31     94128                    244.6078   learn
        32     93145                    239.3638   algorithm
        33     93091                    235.1132   influence
        34     93399                    224.9429   research
        35     93301                    222.9670   mobile
        36     93359                    219.5610   self
        37     93051                    217.3431   performance
        38     93318                    213.0252   theory
        39     93013                    203.2704   life
        40     95200                    202.5328   privacy
        41     93076                    200.3947   approach
        42     93947                    198.2428   student
        43     93480                    197.9245   education
        44     93067                    194.6448   organization
        45     93148                    190.1547   impact
        46     93528                    189.7698   perspective
        47     93275                    187.9016   relationship
        48     95310                    185.7904   detection
        49     93292                    185.3114   tie
        50     93916                    183.8485   trust
        51     93136                    182.8219   group
        52    102137                    181.3427   twitter
        53     93072                    180.3935   centrality
        54     93341                    179.4482   risk
        55     94682                    174.1896   mining
        56     93252                    170.6818   world
        57     93103                    165.3020   role
        58     93152                    163.6708   pattern
        59     93557                    159.4020   innovation
        60     93443                    157.6399   effect
        61     93207                    154.4973   case
        62     93497                    151.6381   method
        63     93439                    151.2610   family
        64     93083                    148.3963   application
        65     93162                    147.0314   development
        66     93405                    146.4014   interaction
        67     93302                    146.1715   new
        68     93539                    145.0546   diffusion
        69     93063                    144.1924   evolution
        70     93115                    142.2137   care
        71     93420                    141.6632   adolescent
        72     93200                    141.5280   adult
        73     93242                    140.7146   people
        74     93217                    139.3277   capital
        75     93157                    139.2384   scale
        76     93522                    138.5779   collaboration
        77     93846                    138.0329   recommendation
        78     93049                    136.8751   strategy
        79     93129                    136.4882   state
        80     93567                    133.3602   science
        81     93213                    130.4203   public
        82     93758                    130.0986   cluster
        83     93637                    128.8987   environment
        84     93250                    127.8838   time
        85     93014                    127.3756   woman
        86     93247                    127.3100   framework
        87     93222                    125.9300   participation
        88     94031                    124.0163   game
        89     93495                    122.7597   child
        90     93094                    122.5691   human
        91     93074                    122.5217   design
        92     93270                    121.5923   context
        93     94214                    121.5153   digital
        94     93426                    119.1885   gender
        95     93460                    118.8594   peer
        96     93556                    118.5481   market
        97     93017                    118.4241   quality
        98     93108                    117.8958   factor
        99     93529                    117.8175   learning
       100     93561                    116.0246   search
--------------------------------------------------------
Sum (all values):                     80305.2633

Arithmetic mean:                          0.6403
Standard deviation:                      18.3698
```
 
- Get the key words for each cluster and then make clustering 





 

