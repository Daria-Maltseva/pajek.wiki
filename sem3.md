# Seminar 3. Important nodes and subnetworks

Let's work with the following network objects:      
[World trade in miscellaneous manufactures of metal, 1994.](http://vlado.fmf.uni-lj.si/pub/networks/data/esna/metalwt.htm)        
[Informal communication within a sawmill on strike](http://vlado.fmf.uni-lj.si/pub/networks/data/esna/strike.htm)   

### Important nodes in the network       
**Centrality**     
Different measures of centrality:        
```
Network - Create vector - Centrality - Degree - Input \ Output \ All 
Network - Create vector - Centrality - Weighted Degree - Input \ Output \ All [для взвешенных (с разным весом связей) сетей] 
Network - Create vector - Centrality - Closenness
Network - Create vector - Centrality - Betweenness 
...
```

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

Make a line cut for network, and remobve the isolated nodes (node cut)     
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