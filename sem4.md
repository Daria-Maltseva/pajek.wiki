# Seminar 4. Subnetworks

Let's work with the following network objects:      
[World trade in miscellaneous manufactures of metal, 1994.](http://vlado.fmf.uni-lj.si/pub/networks/data/esna/metalwt.htm)        
[Informal communication within a sawmill on strike](http://vlado.fmf.uni-lj.si/pub/networks/data/esna/strike.htm)   

### Subgroups in networks       
**Extraction of groups by attributes**        
Let's look at the network `strike.paj` and select a group of Spanish-speaking workers (Strike_groups.clu: classification of the (24) employees according to age and ethnic group: 1 - Spanish-speaking employees, 2 - young (30 or younger) English-speaking employees, 3 - old (over 30) English- speaking employees). 
```
Partition - Info
[we get] 
1. Strike_groups.clu (24)
==============================================================================
Dimension: 24
The lowest value:  1
The highest value: 3
Frequency distribution of cluster values:
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1         4   16.6667         4   16.6667 Alejandro
         2         9   37.5000        13   54.1667 Frank
         3        11   45.8333        24  100.0000 Norm
 ----------------------------------------------------------------
       Sum        24  100.0000
```
Select group 1: 
```
Operations - Network + Partition - Extract - SubNetwork Induced by Union of Selected Clusters [1]     
```
![Spanish2](https://user-images.githubusercontent.com/40298662/203666545-4461eef2-89d7-4346-bf02-a33159fecccf.jpg)

**Extraction of groups by network charasteristics**     
* **Components**         
```
Network - Create Partition - Components [Weak/ Strong] 
```
What is the difference between weak and strong components?  

* **k-Core**    
k-core - subgraph where each node is adjacent to at least the minimum number k of other nodes in the subgroup (in-, out-, all). 
If we recursively remove from the graph all nodes and links incident to them, of degree less than k, the remaining graph is a k-core.      
```
Network - Create Partition - k-Core 
```
Result for network `strike.paj`: 
```
9. All core partition of N1 (24, core=3)
==============================================================================
Dimension: 24
The lowest value:  1
The highest value: 3
Frequency distribution of cluster values:
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1         1    4.1667         1    4.1667 Frank
         2        19   79.1667        20   83.3333 Gill
         3         4   16.6667        24  100.0000 Alejandro
 ----------------------------------------------------------------
       Sum        24  100.000
```
* **Islands Approach**
```
Network - Create Partition - Islands - Generate Networks with Islands [choose this option]
Network - Create Partition - Islands - Line Weights [specify the minimum and maximum sizes of subgroups; it is recommended to do the minimum >=2]
```
Network `trade.paj` - size [2, 10]     
```
15. Islands [Line Weights] in N2 [2,10] (80, Islands=3)
==============================================================================
Dimension: 80
The lowest value:  0
The highest value: 3
Frequency distribution of cluster values:
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0        65   81.2500        65   81.2500 Algeria
         1         2    2.5000        67   83.7500 Argentina
         2         7    8.7500        74   92.5000 Austria
         3         6    7.5000        80  100.0000 Canada
 ----------------------------------------------------------------
       Sum        80  100.000
```
Extract subgroups: 
```
Operations - Network + Partition - Extract - SubNetwork Induced by Union of Selected Clusters [1-*]    
```
![Islands](https://user-images.githubusercontent.com/40298662/203669540-b87f3a16-ede7-483e-acc7-0d4b4cd4d4b9.jpg)

* **Cliques and complete subgraphs in network**       
Clique is the most connected subgroup in network, consisting of 3+ nodes. Cliques of size 3 can be found using the Triadic Census procedure.

* **Community detection**       
```
Network - Create Partition - Communities [Louvain Method / VOS Clustering] 
```

### Line cut 

Make a line cut for network, and remove the isolated nodes (node cut)     
```
[Look at the line values]
Network - Info - Line values [write the number of clusters to which you`d like to split the line values]
[Choose the threshold]
Network - Create new network - Transform - Remove - Lines with value - Lower than [treshold]
[To remove isolates]
Network - Create Partition - Centrality - Degree - All [look at partition, see cluster 0] 
Operations - Network + Partition - Extract - SubNetwork Induced by Union of Selected Clusters [1-*, i.e. don't include cluster 0] 
We get the network without isolates. 
```
For the network `strike` this option is not possible to implement, as the network is not weighted (strength of ties  = 1, as can be seen from the file).

## Communities 
Community detection is a significant research issue with respect to complex networks, and the goal of community detection is to discover the communities in networks. A community in a network is a group of cohesive nodes having dense connections within the group and sparse connections with other groups. Generally, nodes of the same community have the same or similar features due to their strong cohesiveness. Therefore, community detection plays a very important role in the analysis of complex networks. [Read more.](https://www.hindawi.com/journals/mpe/2021/1485592/)        

The **Louvain method for community detection** is a method to extract non-overlapping communities from large networks created by Blondel et al. from the University of Louvain. The inspiration for this method of community detection is the optimization of modularity as the algorithm progresses. Modularity is a scale value between −0.5 (non-modular clustering) and 1 (fully modular clustering) that measures the relative density of edges inside communities with respect to edges outside communities. Optimizing this value theoretically results in the best possible grouping of the nodes of a given network. [Read more](https://en.wikipedia.org/wiki/Louvain_method).       

In Pajek, the Louvain Method is available via: 
```
Network - Create Partition - Communities - Louvain Method
```
Line values are taken into account. Algorithm runs in several levels. If network is signed (at least one line has a negative value) a special version of algorithm is called. Resolution as additional parameter can be entered (resolution 1 means standard Louvain method, higher resolutions produce larger number of clusters, lower resolutions produce lower number of clusters). There are two algorithms available:      
* Multi-Level Coarsening + Single Refinement - which performs only refinement of the partition obtained in the last level (the coarsest partition).
* Multi-Level Coarsening + Multi-Level Refinement - which iteratively performs coarsening and later refinement phases for each obtained level. Modularities obtained by this algorithm are usually higher. For details of this algorithm see [here](http://dl.acm.org/citation.cfm?id=1970376).     

**VOS Clustering** is similar to Louvain method: both methods have resolution parameter, but in Louvain method modularity is optimized while in VOS Clustering VOS quality function is optimized. For details see [VOSviewer page](http://www.vosviewer.com/).     
Line values are always taken as positive, therefore this algorithm is not suitable for signed networks. Two algorithms are available as well:
* Multi-Level Coarsening + Single Refinement - which performs only refinement of the partition obtained in the last level (the coarsest partition).
* Multi-Level Coarsening + Multi-Level Refinement - which iteratively performs coarsening and later refinement phases for each obtained level. VOS qualities obtained by this algorithm are usually higher.  

For the network `strike` with the option "Multi-Level Coarsening + Single Refinement" we got the following results and partition: 
```
==============================================================================
 Final partition after additional refinement
==============================================================================
 Number of Clusters: 4
 Modularity: 0.561981

 Maximum Number of Levels in each Iteration reached:     3
 Maximum Number of Repetitions in each Level reached:    5
```
```
4. Louvain Communities in N3 (24, Res=1.000000, Q=0.561981, NC=4)
==============================================================================
Dimension: 24
The lowest value:  1
The highest value: 4

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1         4   16.6667         4   16.6667 Alejandro
         2         9   37.5000        13   54.1667 Frank
         3         8   33.3333        21   87.5000 Norm
         4         3   12.5000        24  100.0000 Sam
 ----------------------------------------------------------------
       Sum        24  100.0000
```
<img width="934" alt="image" src="https://github.com/Daria-Maltseva/pajek/assets/40298662/3fb19f2a-bf83-41ac-9aea-16b270398847">

We see that one of the groups forms two groups (with Sam, Wendie, and Xavier).       

With the option option "Multi-Level Coarsening + Single Refinement" we get the following results and partition:    
```
Final partition after additional refinement
==============================================================================
 Number of Clusters: 5
 VOS Quality: 0.7040485616

 Maximum Number of Levels in each Iteration reached:     3
 Maximum Number of Repetitions in each Level reached:    4
```
```
5. VOS Clustering in N3 (24, Res=1.000000, VOS=0.7040485616, NC=5)
==============================================================================
Dimension: 24
The lowest value:  1
The highest value: 5

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1         4   16.6667         4   16.6667 Alejandro
         2         6   25.0000        10   41.6667 Frank
         3         4   16.6667        14   58.3333 John
         4         7   29.1667        21   87.5000 Norm
         5         3   12.5000        24  100.0000 Sam
 ----------------------------------------------------------------
       Sum        24  100.0000
```
<img width="932" alt="image" src="https://github.com/Daria-Maltseva/pajek/assets/40298662/037c4dc8-d954-43e0-a895-adf6773a7abe">

We see 5 groups here.    

  


## HW 4

Let's do all the procedures above with another network [GlossTG](https://vlado.fmf.uni-lj.si/pub/networks/data/DIC/TG/glossTG.paj). 

Information on network: 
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
It is directed network of 72 nodes with 114 arcs, and 4 edges. Alli line values are equal to 1. 

### Components
```
1. Weak Components of N1 [>=2] (72, comp.=4)
==============================================================================
Dimension: 72
The lowest value:  0
The highest value: 4

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0         5    6.9444         5    6.9444 Ancestor
         1        60   83.3333        65   90.2778 Acyclic Graph
         2         2    2.7778        67   93.0556 Binary Code
         3         3    4.1667        70   97.2222 Matching
         4         2    2.7778        72  100.0000 Parent
 ----------------------------------------------------------------
       Sum        72  100.0000
```
Extract them through "Operations -- Network + Partition -- Extract subnetwork -- Induced by the union of selected clusters"
<img width="929" alt="image" src="https://github.com/Daria-Maltseva/pajek/assets/40298662/d229b454-833a-4461-adb5-3a2f76841c22">

All small isolated subgroups are forming separate components. For further analysis, we might want to take only the largest (weak) component of the size 60 nodes. 
If we ask for the strong component, we would have the following: 
```
3. Strong Components of N1 [>=2] (72, comp.=4)
==============================================================================
Dimension: 72
The lowest value:  0
The highest value: 4

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0        64   88.8889        64   88.8889 Acyclic Graph
         1         2    2.7778        66   91.6667 Arc
         2         2    2.7778        68   94.4444 Connected Component
         3         2    2.7778        70   97.2222 Leaf
         4         2    2.7778        72  100.0000 Node
 ----------------------------------------------------------------
       Sum        72  100.0000
```
### k-core
```
6. Output core partition of N1 (72, core=1)
==============================================================================
Dimension: 72
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0        22   30.5556        22   30.5556 Acyclic Graph
         1        50   69.4444        72  100.0000 Adjacency Matrix
 ----------------------------------------------------------------
       Sum        72  100.0000
```
Core of 1: 
<img width="925" alt="image" src="https://github.com/Daria-Maltseva/pajek/assets/40298662/03d2f1e1-0bae-4eb3-ab45-c5fca1879a07">

```
5. Input core partition of N1 (72, core=1)
==============================================================================
Dimension: 72
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0        60   83.3333        60   83.3333 Acyclic Graph
         1        12   16.6667        72  100.0000 Arc
 ----------------------------------------------------------------
       Sum        72  100.0000
```
Also core of 1. 

It looks like it is better with All option: 
```
9. All core partition of N1 (72, core=3)
==============================================================================
Dimension: 72
The lowest value:  0
The highest value: 3

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0         5    6.9444         5    6.9444 Ancestor
         1        18   25.0000        23   31.9444 Adjacency Structure
         2        21   29.1667        44   61.1111 Acyclic Graph
         3        28   38.8889        72  100.0000 Adjacent
 ----------------------------------------------------------------
       Sum        72  100.0000
```
If we select the core of 3, we will have the following: 
<img width="937" alt="image" src="https://github.com/Daria-Maltseva/pajek/assets/40298662/552cd81a-a003-4153-9733-16934537780e">

### Islands 
```
13. Islands [Line Weights] in N1 [2,20] (72, Islands=3)
==============================================================================
Dimension: 72
The lowest value:  0
The highest value: 3

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0        65   90.2778        65   90.2778 Acyclic Graph
         1         2    2.7778        67   93.0556 Parent
         2         3    4.1667        70   97.2222 Matching
         3         2    2.7778        72  100.0000 Binary Code
 ----------------------------------------------------------------
       Sum        72  100.0000
```
### Cliques and clustering coefficient 
```
Triadic Census 1. GlossTG (72)
==============================================================================
 Working...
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
Clustering Coefficients CC1
```
Computing Clustering Coefficients
==============================================================================
 Working...
 Watts-Strogatz Clustering Coefficient: 0.17327281
 Network Clustering Coefficient (Transitivity): 0.09512579
 Time spent:  0:00:00
```
