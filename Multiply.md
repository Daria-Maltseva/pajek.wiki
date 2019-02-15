## Two-mode networks and multiplications
[Vlado`s lecture. Two-mode networks and multiplication](http://vladowiki.fmf.uni-lj.si/lib/exe/fetch.php?media=ru:hse:rnet:pdf:rnet7.pdf)    

Network normalization - [macros](https://github.com/bavla/biblio/tree/master/Pajek/macro)

## WA network multiplication 

(WA)T x WA = AA     

[Choose WAr network] (in directory, Code)     
```
==============================================================================
Info on 2-Mode Network 12. WAr [1-*] (6475)
==============================================================================
Number of vertices (n): 6475
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                  5062              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                821              0
----------------------------------------------------------
2-Mode Network: Rows=3282, Cols=3193
```
If there are multiple lines (number of lines with value=1, number of lines with value#1), Simplification is needed: set all line values = 1 (WArSimple)     
Network - Transform - Line values - Set all line values = 1     

Choose WAr network (or WArSimple)    
Transpose it:    
Network - 2-mode network - Transpose 2 mode     
```
==============================================================================
Info on 2-Mode Network 13. Transpose of N12 [2-Mode] (6475)
==============================================================================
Number of vertices (n): 6475
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                  5062              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                821              0
----------------------------------------------------------
2-Mode Network: Rows=3193, Cols=3282
```
Choose transposed network as 1st     
Choose transposed network as 2nd    
Networks - Multiply Networks     
```
==============================================================================
14. Multiplying N13 * N12 [1-Mode] (3193)
==============================================================================
Number of vertices (n): 3193
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1           4920              0
Number of lines with value#1           1483              0
----------------------------------------------------------
Total number of lines                  6403              0
----------------------------------------------------------
Number of loops                        3193              0
Number of multiple lines                  0              0
----------------------------------------------------------
```
Transform obtained network:    
Delete loops     
Make network symmetric:     
Network - Transform - Arcs -> Edges - Bdirected only [MIN]     
```
==============================================================================
36. Bidirected Arcs to Edges (MIN) of N35 (3193)
==============================================================================
Number of vertices (n): 3193
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0           1289
Number of lines with value#1              0            316
----------------------------------------------------------
Total number of lines                     0           1605
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------
```

