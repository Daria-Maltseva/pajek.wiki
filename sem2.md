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
[Network - All Degree Centralization] (appears automatically while calculating degrees in the Report window) 
```

### Assortativity and Homophily      

**Degree assortativity** is a phenomenon in social networks when nodes with a high degree of links are associated with nodes with a high degree of links, while nodes with a low degree are associated with nodes with a low degree of links (similar to homophyly - "Birds of a feather flock together", but for numerical (not categorical, as in homophily) variables). You can compare matching values for "sender" and "recipient".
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
Look [here](https://ceur-ws.org/Vol-1710/paper38.pdf) for an example of triadic analysis.    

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

Network [GlossTG](https://vlado.fmf.uni-lj.si/pub/networks/data/DIC/TG/glossTG.paj)     


| Size | Dencity | Average Degree | 
```
1. GlossTG (72)
==============================================================================
Number of vertices (n): 72
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                   114              4
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density1 [loops allowed]    = 0.02353395
Density2 [no loops allowed] = 0.02386541
Average Degree = 3.27777778
```
This is a directed network of 72 nodes AND 114 arcs, no loops, density is 0.02 (sparse network) and average degree (number of incoming / outgoing arcs of nodes) is 3.2.

|Distancies| 
```
Number of unreachable pairs: 4763
Average distance among reachable pairs: 2.15759
The most distant vertices: Binary Search Tree (10) and Subgraph (65). Distance is 6.
```
On average, the nodes are connected through 2 "handshakes". What is the graph diameter? Correct, it is 6. 

|Strength of ties|
```
All values of lines are equal to 1.000
```
|Degree distribution|
```
1. Input Degree Partition of N1 (72)
==============================================================================
Dimension: 72
The lowest value:   0
The highest value: 17

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0        37   51.3889        37   51.3889 Acyclic Graph
         1        15   20.8333        52   72.2222 Binary Code
         2         5    6.9444        57   79.1667 Connected Component
         3         5    6.9444        62   86.1111 Adjacent
         4         3    4.1667        65   90.2778 Cycle
         5         1    1.3889        66   91.6667 Rooted Tree
         6         1    1.3889        67   93.0556 Digraph
         7         1    1.3889        68   94.4444 Walk
         8         1    1.3889        69   95.8333 Arc
        11         1    1.3889        70   97.2222 Edge
        16         1    1.3889        71   98.6111 Graph
        17         1    1.3889        72  100.0000 Vertex
 ----------------------------------------------------------------
       Sum        72  100.0000
```
The majority of nodes (37) do not have any incoming ties, and only some have many incoming ties: edge (11), graph (16), and vertex (17). 
```
3. Output Degree Partition of N1 (72)
==============================================================================
Dimension: 72
The lowest value:  0
The highest value: 5

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0        12   16.6667        12   16.6667 Ancestor
         1        22   30.5556        34   47.2222 Adjacency Structure
         2        19   26.3889        53   73.6111 Acyclic Graph
         3        15   20.8333        68   94.4444 Arc List
         4         3    4.1667        71   98.6111 Bipartite Graph
         5         1    1.3889        72  100.0000 Loop
 ----------------------------------------------------------------
       Sum        72  100.0000
```
Many nodes (12) do not have outgoing ties, and some has 4 (3 nodes, including Bipartite Graph, but also 2 more), and 5 (Loop) outgoing ties. 

|Network degree centralization|
```
Network Input Degree Centralization = 0.21860742
Network Output Degree Centralization = 0.04721285
Network All Degree Centralization = 7.57142857
```

|Degree Assortativity |
```
Input-Input Degree Assortativity = 0.11368
Input-Output Degree Assortativity of 1. GlossTG (72)
Input-Output Degree Assortativity = -0.13566
Output-Input Degree Assortativity = 0.18711
Output-Output Degree Assortativity = 0.04904
```

|Transitivity - Triadic closure|
```
Triadic Census 1. GlossTG (72)
==============================================================================
----------------------------------------------------------------------------------------------------------
   Type    Number of triads (ni)            Expected (ei)             (ni-ei)/ei     Model
----------------------------------------------------------------------------------------------------------
   3 - 102                   239                   92.52                    1.58     Balance
  16 - 300                     0                    0.00                   -1.00     Balance
----------------------------------------------------------------------------------------------------------
   1 - 003                 51977                51593.60                    0.01     Clusterability
----------------------------------------------------------------------------------------------------------
   4 - 021D                   47                   92.52                   -0.49     Ranked Clusters
   5 - 021U                  349                   92.52                    2.77     Ranked Clusters
   9 - 030T                   35                    4.52                    6.74     Ranked Clusters
  12 - 120D                    2                    0.06                   35.16     Ranked Clusters
  13 - 120U                    2                    0.06                   35.16     Ranked Clusters
----------------------------------------------------------------------------------------------------------
   2 - 012                  6866                 7568.44                   -0.09     Transitivity
----------------------------------------------------------------------------------------------------------
  14 - 120C                    0                    0.11                   -1.00     Hierarchical Clusters
  15 - 210                     0                    0.00                   -1.00     Hierarchical Clusters
----------------------------------------------------------------------------------------------------------
   6 - 021C                   86                  185.04                   -0.54     Forbidden
   7 - 111D                   33                    4.52                    6.29     Forbidden
   8 - 111U                    4                    4.52                   -0.12     Forbidden
  10 - 030C                    0                    1.51                   -1.00     Forbidden
  11 - 201                     0                    0.06                   -1.00     Forbidden
----------------------------------------------------------------------------------------------------------
 Transitive                   39                    4.63
 Intransitive                123                  195.76
----------------------------------------------------------------------------------------------------------
 Chi-Square: 1609.4063***
 10 cells (62.50%) have expected frequencies less than 5.
 The minimum expected cell frequency is 0.00.
```
Some types of models are present in network more often than randomly (Number of triads (ni) in comparison with Expected (ei)).  

|Transitivity|
```
 Watts-Strogatz Clustering Coefficient: 0.17327281
 Network Clustering Coefficient (Transitivity): 0.09512579
```
The clustering coefficient is not really high. 