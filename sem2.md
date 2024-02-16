# Seminar 2. Basic network statistics

Let's work with the following network objects:      
[World trade in miscellaneous manufactures of metal, 1994.](http://vlado.fmf.uni-lj.si/pub/networks/data/esna/metalwt.htm)        
[Informal communication within a sawmill on strike](http://vlado.fmf.uni-lj.si/pub/networks/data/esna/strike.htm)      

## Basic Network Concepts: Global Properties 
### Basic network description 
| Size | Dencity | Average Degree | Distancies | Strength of ties |

**Size | Density | Average Degree**
```
Network - Info - General 
```
(or use the I button next to the window `Networks`)  
(!) if you have lost the `Report` window, open it via (yes, sometimes you have to open it this way):
```
Info - Child Windows - Report Windows - Show 
```
**Network information**
```
==============================================================================
1. Strike.net (24)
==============================================================================
Number of vertices (n): 24
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                     0             38
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------
Density1 [loops allowed]    = 0.13194444
Density2 [no loops allowed] = 0.13768116
Average Degree = 3.16666667
```
What we get:      
* network size (number of vertices)    
* number of arcs, edges, loops, multiple lines    
* network dencity (with and without loops)   
* average degree

**Distances**     
```
Network - Create Vector - Distribution of Distances* [an asterisk means that the execution requires processing power and is best used for small networks]
```
For `strike.paj`: 
```
Distribution of Distances
==============================================================================
 Number of unreachable pairs: 0
 Average distance among reachable pairs: 2.99275
 The most distant vertices: Frank (1) and Russ (20). Distance is 6.
```
For `trade.paj`: 
```
  Distribution of Distances
==============================================================================
 Number of unreachable pairs: 2574
 Average distance among reachable pairs: 2.93833
 The most distant vertices: Turkey (76) and Czech Rep. (17). Distance is 12.
```
What we get:
* geodesic, or distance (shortest path between 2 vertices) between the vertcies in the network 
> Distribution of Distances - open as vector and see the distances in the network - in strike.net we have them from 1 to 6     
* average distance,     
* graph diameter (marked as "The most distant vertices are ... Distance is")   

**Strenght of ties**       
```
Network - Info - Line values [select the number of clusters on which we distribute the weights of connections]
```
For `trade.paj`: 
```
2. Imports_manufactures (80)
==============================================================================
Lowest value of line:             144.00000000
Highest value of line:        3059235.00000000

         Line Values                                   Frequency       Freq%      CumFreq  CumFreq%
---------------------------------------------------------------------------------------------------
 (                       ...              144.0000]            1      0.1000            1    0.1000
 (              144.0000 ...          1019841.0000]          991     99.1000          992   99.2000
 (          1019841.0000 ...          2039538.0000]            6      0.6000          998   99.8000
 (          2039538.0000 ...          3059235.0000]            2      0.2000         1000  100.0000
---------------------------------------------------------------------------------------------------
  Total                                                     1000    100.0000
```
* **Network Dichotomization by Ties Strength**  
For dichotomization, the network must have different link strengths, so we use the `trade.paj` network.      
With dichotomization, the links are divided into two groups - 1 (which are not included in the new network) and 2 (which are included). To determine group 1, you need to set the condition - at what threshold value the indicators of the strength of the link are divided into two groups.
```
Network - Create New Network - Transform - Line values - Recode [specify the threshold value in the opening window]
[let's check]
Network - Info - Line Values [we can see the division into 1 and 2] 
[This may already be enough for our purposes, but it is also possible to reduce the network]  
[remove links related to group 1]
Network - Create new network - Transform - Remove - Lines with value - Lower than [2] [specify a value that is NOT included in the desired range]
[delete the nodes related to the links included in group 1]
Network - Create Partition - Centrality - Degree - All [look at the partition, see cluster\0] 
Operations - Network + Partition - Extract - SubNetwork Induced by Union of Selected Clusters [1-*, do not include cluster 0] 
[we get a subnetwork without isolates - only nodes connected by a kink strength of 2 remains; we can recode it] 
Network - Create New Network - Transform - Line values - Set all line values to 1
```

### Degree distribution 
```
Network - Create partition - Centrality - Degree - All | Indegree | Outdegree
```
You can also make a vector in the similar way and draw its distribution in R. 

### Network Centralization  
At first, we need to get **degree centrality**: 
```
Network> Create Partition> Degree> All
[or]
Network> Create New Network>Transform> Edges→Arcs [if the network contain edges, you count the edges as incoming and outgoing arcs] 
Network> Create New Network>Transform> Remove> Multiple Lines
Network>Create New Network>Transform> Remove> Loops 
Network> Create Partition> Degree> All
```
To get **degree centralization**, we need to calculate the variation of degree scores. For such calculations, **vectors** should be used. Degree centralization of a network is not reported together with the degree partition. We must use the following submenu to obtain degree centralization in the Report screen. This command also stores degree centrality scores of vertices as a vector.    
```
Create Vector> Centrality> Degree 
[Network - All Degree Centralization]
```

### Assortativity and Homophily      

**Degree assortativity** is a phenomenon in social networks when nodes with a high degree of links are associated with nodes with a high degree of links, while nodes with a low degree are associated with nodes with a low degree of links (similar to homophyly - "Birds of a feather flock together", but for numerical (not categorical, as in homophilia) variables). You can compare matching values for "sender" and "recipient".
> The suboptions Input–Input, Input–Output, Output–Input, Output–Output are relevant only for directed networks. Input–Output, for example, calculates the correlation between the indegree of the sending vertex and the outdegree of the receiving vertex. 
```
Network - Info - Degree Assortativity - Input/Output-Input/Output [for directed networks; for undirected, any option is suitable]
```
It returns the **assortative coefficient** - the Pearson correlation between the numerical values of the nodes (their degrees). Maximum value = 1, minimum = -1 (**disassortativity**).

### Network transitivity 

**Triadic census **        
Let's recall what types of triads exist (Triadic Census):           
![image](https://user-images.githubusercontent.com/40298662/203658453-54c62628-ecba-4fef-b2d0-a321b54ca8a7.png)         
Count the number of dyads and triads in the network, determine their reciprocity, find transitive triads:       
```
Network - Info - Triadic Census - [Report with models?] - Yes / No 
```
> The column headed “Number of Triads” shows the triad counts in the example network, and the column “Expected” lists the numbers of triads that are expected by chance in a network of this size containing this number of arcs. If the actual frequencies are close to the expected frequencies, the network conforms to none of the balance theoretic models, and we may conclude that its structure is random from the point of view of balance theory.


Example [Yes]: 
```
  Type    Number of triads (ni)            Expected (ei)             (ni-ei)/ei     Model
----------------------------------------------------------------------------------------------------------
   3 - 102                   664                   63.64                    9.43     Balance [reciprocal ties in a dyad] 
  16 - 300                    12                    0.01                  869.41     Balance [reciprocal ties in a trid] 
----------------------------------------------------------------------------------------------------------
   1 - 003                  1280                  832.18                    0.54     Clusterability
----------------------------------------------------------------------------------------------------------
   4 - 021D                    0                   63.64                   -1.00     Ranked Clusters 
   5 - 021U                    0                   63.64                   -1.00     Ranked Clusters 
```
Example [No]: 
```
   Type    Number of triads (ni)            Expected (ei)             (ni-ei)/ei
--------------------------------------------------------------------------------
   1 - 003                  1280                  832.18                    0.54    [null triad]  
   2 - 012                     0                  797.22                   -1.00     
   3 - 102                   664                   63.64                    9.43    [reciprocal dyad] 
   4 - 021D                    0                   63.64                   -1.00     
   5 - 021U                    0                   63.64                   -1.00     
   6 - 021C                    0                  127.29                   -1.00     
   7 - 111D                    0                   20.32                   -1.00     
   8 - 111U                    0                   20.32                   -1.00     
   9 - 030T                    0                   20.32                   -1.00     
  10 - 030C                    0                    6.77                   -1.00     
  11 - 201                    68                    1.62                   40.91     [forbidden triad] 
  12 - 120D                    0                    1.62                   -1.00     
  13 - 120U                    0                    1.62                   -1.00     
  14 - 120C                    0                    3.24                   -1.00     
  15 - 210                     0                    0.52                   -1.00     
  16 - 300                    12                    0.01                  869.41     [reciprocal triad] 
--------------------------------------------------------------------------------
 Transitive                   12                   23.58
 Intransitive                 68                  180.09
--------------------------------------------------------------------------------
 Chi-Square: 20167.3828***
 6 cells (37.50%) have expected frequencies less than 5.
 The minimum expected cell frequency is 0.01.
```
The number of triads present in the network can be compared with the calculation of their random distribution in this network (and see that some types of triads occur in the network more often than expected).

**Transitivity**     
Transitivity is a clustering coefficient:     
```
Network - Create Vector - Clustering - Coefficients - CC1
```

### Network ties transformation 

Transfoms reciprocal links from directed to undirected
```
Network - Create New Network - Transform - Arcs->Edges - Bidirected Only     
```
For the `strike` network, this item can't be implemented, because the network is undirected (has only edges). With it, you can do the reverse procedure:
```
Network - Create New Network - Transform - Edges->Arcs    
```
## HW2 
Use another dataset [Graph and Digraph Glossary](http://vlado.fmf.uni-lj.si/pub/networks/data/DIC/TG/glossTG.htm) and reproduce everything we have done in class -- describe the network with all possible measures.  

| Size | Dencity | Average Degree | Distancies | Strength of ties |