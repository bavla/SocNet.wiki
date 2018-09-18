# Key words in coauthorship islands

We are working with reduced networks     
nAWr x nWKr = AK       
WAr: Rows=70792, Cols=93012       
WKr: Rows=70792, Cols=32409    
Normalized with norm2.mcr   
Transposed WAr - as 1st   
WK - as 2nd   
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

Ct` 
Islands [2,50] 
Partition 
Canonical partition on complete network 

Identify interesting islands. We decided to look at some largest islands. Look at the distribution, and select +M islands. 
Extracted Islands [1-26]   
Drow the islands   
Visually inspected   
Select some - we selected N2   [ID of Island] 

### Key words for a given island 
Partition - Binarize Partition (mean "Select only authors belonging to given Island) 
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
Constant partiton with 32409    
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
this partition should be used later     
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
Constant vector of 0 of set A (size of cluster)   
Constant vector   
Extracted vector    
Fuse vectors   

Vector - Info - we can see the labels (most important keywords for certain island) 

- To look at the Google Scholar - works of some authors from islands and check if they are connected to key words. 
- Take the names and extract the island, and look at the key words 

------
For future research: we can make 2-mode Ps-cores in AK (groups of authors strongly connected to certain groups of keywords)
   

 

