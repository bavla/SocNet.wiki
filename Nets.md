## Original networks: 
- WA
- WJ
- WK
- Cite 

## New networks: 
We had a problem with Boyd node (2007, 2008), thats why we made shrinkage and got networks for the further analysis:
- WAn
- WJn
- WKn
```
	N of nodes 1	N of nodes 2	N of nodes (sum)	N of arcs 
WKn 	1297133		32409		1329542			1167670
WJn	1297133		70425		1367558			1301276
Wan	1297133		395972		1693105			1442242
```
- CiteN
- CiteN_clean (The network CiteN.net is directed and has 1297133 nodes and 2753767 arcs; 9285 arcs have weight larger than 1. It contains also 134 loops. We removed loops and set all arc weights to 1. The cleaned network has 1297133 nodes and 2753633 arcs).
```
		N nodes 	N arcs 
CiteN		1 297 133	2 753 767
CiteN_clean	1 297 133	2 753 633
```
- DCn.clu
```
works	1297133
works with DC=0	1226341
works with DC=1	70792
```
- NPn.vec

## Boundary network:
- CiteB 
```
			N nodes 	N arcs 		
CiteB			222 086		1 521 434	* Bounded + non cleaned 
CiteB_transformed	222 189		1 521 658	* After preprint transformation 
```
- Boundary.clu

## Reduced networks:
- WAr
- WJr
- WKr
```
	N nodes 	Nodes 1	Nodes 2	N arcs 
WKr	103201	70792	32409	1167666
WJr 	80011	70792	9219	74933
WAr	163804	70792	93012	215901
```
- CiteR
```
			N nodes 	N arcs 	
CiteR 			70 792		398 199	
```

## WJ shrinknig 
We had to shrink the WJ network as there were many same journals written in different way 
- journals.clu 
- WJs_new (shrunk network) = WJsn
```
2-Mode Network: Rows=1297133, Cols=69146, Arcs=720044 
```
- WJs_red (shrunk network reduced) = WJsr
```
2-Mode Network: Rows=70792, Cols=8943, Arcs=61741   
```

## Multiplied networks: 
- AK 
```
2-mode network: Rows=93012, Cols=32409, Edges = 2935990 
```
- ACiteN (normalized version without Wasserman, 1994) 
```
1-mode network: number of nodes = 93012,  Arcs = 2349187              
```
- JJsfn 
```
1-mode network:Number of vertices (n): 8943, Total number of lines 137607 
```
