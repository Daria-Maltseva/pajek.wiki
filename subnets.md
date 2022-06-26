# Subnetworks  
local properties 
## Cut-out for induced subnetworks 
A subgraph can be induced by a given subset of nodes or links. In such network, we use existing `Partition` to extract the subnetwork out of `Network`. We can remove the lines between the selected obtained clusters: 
```
Operations - Network + Partition - Extract Subnetwork Induced by Union of Selected Clusers [choose clusters]
Operations - Network + Partition - Transform - Remove lines - Inside clusters [choose the same clusters] 
```
## Cuts for subnetworks 
The standard approach to find interesting groups inside a network is based on properties/weights – they can be measured or computed from network structure.     
 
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
``