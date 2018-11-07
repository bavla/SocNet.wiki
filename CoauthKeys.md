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

Compute WEIGHTED indegree vector. But we have also values on A, we need to set them =0:  
We need to Extract the K part    

Input WEIGHTED degree vector   
Partition   
Vecor+Partition - Extract (take out) 2   

To get labels we need to complete this with vector   
Constant vector of 0 of set A (size of cluster that we search for)   
Constant vector   
Extracted vector    
Fuse vectors   

Vector - Info - we can see the labels (most important keywords for certain island)  

## Islands with largest number of nodes     
Ct` 
Islands [2,50] Partition     
Canonical partition on complete network    

Identify interesting islands. We decided to look at some largest islands. Look at the distribution, and select +M islands. 
Extracted Islands [1-26]      
Drow the islands      
Visually inspected     
Select some - we selected island 1,2,3 [ID of Island]  

- Take the names and extract the island, and look at the key words 
- To look at the Google Scholar - works of some authors from islands and check if they are connected to key words. 

------
TBD:    

We can make 2-mode Ps-cores in AK (groups of authors strongly connected to certain groups of keywords)

Indegree weighted    
2-modes     
Operations - Vector + Partition     
Got Vector     
Created Constant Vector with N of Rows    
Fused   
Inspected    
 
- Get the key words for each cluster and then make clustering 

# Key words in coauthorship islands with WAsr

We are working with reduced networks     
nAWsr x nWKr = AK 
      
WAsr_simpl: Rows=70792, Cols=93011    
WKr: Rows=70792, Cols=32409 (! set all line values = 1) 
Normalize with norm2.mcr   
Transposed nWAsr - as 1st (46. Transpose of N45 [2-Mode] (163803))     
nWK - as 2nd   
Multiply   
AK_new    
```
==============================================================================
Info on 2-Mode Network 46. Transpose of N45 [2-Mode] (163803)
==============================================================================
Number of vertices (n): 163803
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1          13157              0
Number of lines with value#1         202742              0
----------------------------------------------------------
Total number of lines                215899              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------
2-Mode Network: Rows=93011, Cols=70792
```
```
==============================================================================
Info on 2-Mode Network 7. Normalized network N (103201)
==============================================================================
Number of vertices (n): 103201
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1             15              0
Number of lines with value#1        1167651              0
----------------------------------------------------------
Total number of lines               1167666              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=70792, Cols=32409
```
Result - network AK_new
```
==============================================================================
Info on 2-Mode Network 8. AK_new (125420)
==============================================================================
Number of vertices (n): 125420
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0             12
Number of lines with value#1              0        2935974
----------------------------------------------------------
Total number of lines                     0        2935986
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=93011, Cols=32409
```    

## Key words for a given island
We decided to find the islands (Simple Islands, 2-50, = 14236 nodes) for the following known authors: 
```
"BORGATTI_S" - 31 -   13957
"BARABASI_A" - 207 -  13434
"FOWLER_J" - 1475 -  14038
"PATTISON_P" - 2814 -  14235
"ROBINS_G" - 3531  - XX
"EVERETT_M" - 5567  - XX
"SNIJDERS_T - 606 -  13920
529. VALENTE_T -  14233
5544. CONTRACT_N -  13939
```
Partition - Binarize Partition (mean "Select only authors belonging to given Island")
```
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     93007   99.9957     93007   99.9957 #GRANOVET_M
         1         4    0.0043     93011  100.0000 BORGATTI_S
 ----------------------------------------------------------------
       Sum     93011  100.0000
```
Constant partiton with 32409 with 1 (as AK 2-Mode Network: Rows=93012, Cols=32409)
Binarize - 1st
Constant - 2nd
Fuse patitions
```
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     93007   74.1564     93007   74.1564 #GRANOVET_M
         1         4    0.0032     93011   74.1596 BORGATTI_S
         2     32409   25.8404    125420  100.0000 life
 ----------------------------------------------------------------
       Sum    125420  100.0000
```
Select AK network
Operations - Extract 1-*

Input WEIGHTED degree vector
Partition
Vecor+Partition - Extract (take out) 2

To get labels we need to complete this with vector
Constant vector of 0 of set A (size of cluster that we search for)
Constant vector
Extracted vector
Fuse vectors

Vector - Info - we can see the labels (most important keywords for certain island)
