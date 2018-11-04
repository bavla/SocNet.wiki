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
