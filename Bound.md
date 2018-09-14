# Citation network with boundary
[Link](http://vladowiki.fmf.uni-lj.si/doku.php?id=notes:bm2:biba)  
[Data collection and cleaning](http://vladowiki.fmf.uni-lj.si/doku.php?id=notes:bm2:data)   
[Citation analysis](http://vladowiki.fmf.uni-lj.si/doku.php?id=notes:bm2:cita)   
[Derived networks analysis](http://vladowiki.fmf.uni-lj.si/doku.php?id=notes:bm2:dera)   
[biblio macros](https://github.com/bavla/biblio/tree/master/Pajek/macro)

Key words
```
‘‘[ANON’’,
‘‘WORLD_’’, OK 
‘‘INSTITUT_’’, OK
‘‘U_S’’, OK
‘‘*US’’, OK
‘‘WHO_’’, OK
‘‘*WHO’’, OK
‘‘WHO(’’. 
‘‘AMERICAN_’’, OK 
‘‘DEPARTME_’’, OK 
‘‘*DEP’’, OK 
‘‘NATIONAL_’’, OK 
‘‘UNITED_’’, ‘‘CENTERS_’’, OK 
‘‘INTERNAT_’’, OK 
‘‘EUROPEAN_’’.OK 
```
Create Partition - Mathcing regular expression - ^[ANON
```
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0   1293985   99.7573   1293985   99.7573 M NEEDS LATINO YOU 2
         1      3148    0.2427   1297133  100.0000 [ANON]_(2005)22:25
 ----------------------------------------------------------------
       Sum   1297133  100.0000
```


