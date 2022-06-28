# Subnetworks  
[Florentine families](http://vlado.fmf.uni-lj.si/pub/networks/data/Ucinet/padgett.paj)      
Subnetworks show the local properties of networks. To produce subnetwork:    
## Cut-out 
A subgraph can be induced by a given subset of nodes or links. In such network, we use existing `Partition` to extract (cut-out) the subnetwork out of `Network`. We can remove the lines between the selected obtained clusters: 
```
Operations - Network + Partition - Extract Subnetwork Induced by Union of Selected Clusers [choose clusters]
Operations - Network + Partition - Transform - Remove lines - Inside clusters [choose the same clusters] 
```
The cut-out can also be based on the Partitions produced by the analysis:     
For 1-mode networks:    
```
Network - Create Partition - Degree - All (or any other metric)  
Operations - Network + Partition - Extract Subnetwork Induced by Union of Selected Clusers [choose clusters]
Operations - Network + Partition - Transform - Remove lines - Inside clusters [choose the same clusters] 
```
For 2-mode [Example 4](http://vlado.fmf.uni-lj.si/pub/networks/data/esna/scotland.htm) `Scotland.paj` network, standard techniques for extracting classes from a partition can be also applied:   
```
Network - Create Partiton - Degree - Input [select as 1st]
2-mode partition [select as 2nd]
Partitions -- Extract SubPartition (second from first) 
Partition -- Info
```
Extract subnetwork from 2-mode network: [description](https://github.com/Daria-Maltseva/pajek/wiki/Vec-%D0%A1lu#extract-subnetwork-from-2-mode-network-using-partition)

## Cuts
The standard approach to find interesting groups inside a network is based on properties/weights – they can be measured or computed from network structure. The threshold value _t_ is determined on the basis of distribution of values of weight _w_ or property _p_.    
  
### Node-cut: _p_ stored in a vector
```
Vector/Info [+10] [#10]
Vector/Make Partition/by Intervals/Selected Thresholds [t]
Operations/Network + Partition/Extract Subnetwork [2]
```
### Link-cut: weighted network
```
Network/Info/Line values (write the number of clusters to which you`d like to split the line values) [#10]
(inspect the values, choose threshold)
Network/Create New Network/Transform/Remove/Lines with Value/lower than [t]
Network/Create Partition/Degree/All
Operations/Network + Partition/Extract Subnetwork [1-*]
```