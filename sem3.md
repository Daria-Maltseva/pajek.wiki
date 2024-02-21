# Seminar 3. Important nodes  

Let's work with the following network objects:      
[World trade in miscellaneous manufactures of metal, 1994.](http://vlado.fmf.uni-lj.si/pub/networks/data/esna/metalwt.htm)        
[Informal communication within a sawmill on strike](http://vlado.fmf.uni-lj.si/pub/networks/data/esna/strike.htm)   

### Important nodes in the network       
**Centrality**     
Different measures of centrality:        
```
Network - Create vector - Centrality - Degree - Input \ Output \ All 
Network - Create vector - Centrality - Weighted Degree - Input \ Output \ All [для взвешенных (с разным весом связей) сетей] 
Network - Create vector - Centrality - Closeness
Network - Create vector - Centrality - Betweenness 
...
```
## HW 3
Let's calculate the measures of centrality in the network of Medici. 
### Background
Breiger & Pattison (1986), in their discussion of local role analysis, use a subset of data on the social relations among Renaissance Florentine families (person aggregates) collected by John Padgett from historical documents. The two relations are business ties (PADGB - specifically,recorded financial ties such as loans, credits and joint partnerships) and marriage alliances (PADGM).     

As Breiger & Pattison point out, the original data are symmetrically coded. This is acceptable perhaps for marital ties, but is unfortunate for the 
financial ties (which are almost certainly directed). To remedy this, the financial ties can be recoded as directed relations using some external measure of power - for instance, a measure of wealth. PADGW provides information on (1) each family's net wealth in 1427 (in thousands of lira); (2) the number of priorates (seats on the civic council) held between 1282- 1344; and (3) the total number of business or marriage ties in the total dataset of 116 families (see Breiger & Pattison (1986), p 239).     

Substantively, the data include families who were locked in a struggle for political control of the city of Florence in around 1430. Two factions were dominant in this struggle: one revolved around the infamous Medicis (9), the other around the powerful Strozzis (15).     

* Breiger R. and Pattison P. (1986). Cumulated social roles: The duality of persons and their algebras. Social Networks, 8, 215-256.
* Kent D. (1978). The rise of the Medici: Faction in Florence, 1426-1434. Oxford: Oxford University Press.

### Network 
[Padgett's Florentine Families](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/Padgett.paj)      
Info on network 

```
1. Padgett's Florentine Families (16)
==============================================================================
Multiple Relations Network.
Number of vertices (n): 16
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                    70              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                 16              0
----------------------------------------------------------

Density1 [loops allowed]    = 0.27343750
Density2 [no loops allowed] = 0.29166667
Average Degree = 8.75000000
````

Indegree distribution 
```
==============================================================================
1. Input Degree Partition of N1 (16)
==============================================================================
Dimension: 16
The lowest value:   0
The highest value: 11

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0         1    6.2500         1    6.2500 Pucci
         1         1    6.2500         2   12.5000 Acciaiuoli
         2         1    6.2500         3   18.7500 Pazzi
         3         4   25.0000         7   43.7500 Albizzi
         4         2   12.5000         9   56.2500 Strozzi
         5         1    6.2500        10   62.5000 Lamberteschi
         6         4   25.0000        14   87.5000 Barbadori
         7         1    6.2500        15   93.7500 Peruzzi
        11         1    6.2500        16  100.0000 Medici
 ----------------------------------------------------------------
       Sum        16  100.0000
```
Otdegree distribution is the same, which means that all the ties are symmetrical. 
We might want to transform arcs to edges. 
```
Network - Create new network - Transform - Arcs to Edges - All - 5 [single line if there is a multiple line, even though we don't have them
```

Info on resulting network: 
```
3. Symmetrizing (Single) of N1 (16)
==============================================================================
Multiple Relations Network.
Number of vertices (n): 16
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                     0             35
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              8
----------------------------------------------------------

Density1 [loops allowed]    = 0.27343750
Density2 [no loops allowed] = 0.29166667
Average Degree = 4.37500000
```

Let's count individual measures on the transformed network: 
```
*Vertices 16	    All degree	   Closenness 	     Betweenness
  1 "Acciaiuoli"    1		   0.375000000	     0
  2 "Albizzi"       3		   0.468750000	     0.045749936
  3 "Barbadori"     6		   0.525000000	     0.166464646
  4 "Bischeri"      6		   0.410156250	     0.037238491
  5 "Castellani"    6		   0.452586207	     0.041288515
  6 "Ginori"        3		   0.468750000	     0.007173981
  7 "Guadagni"      6		   0.468750000	     0.115483405
  8 "Lamberteschi"  5		   0.397727273	     0.025607617
  9 "Medici"        11		   0.596590909	     0.419835611
 10 "Pazzi"         2		   0.386029412	     0
 11 "Peruzzi"       7		   0.468750000	     0.059912571
 12 "Pucci"         0		   0		     0
 13 "Ridolfi"       3		   0.504807692	     0.058369408
 14 "Salviati"      3		   0.386029412	     0
 15 "Strozzi"       4		   0.452586207	     0.041067821
 16 "Tornabuoni"    4		   0.486111111	     0.067522282
 ```