# Cohesion 
Shows the local properties of networks -- how cohesive the network is. 

## Islands
The networks should be valued. 
```
Network -- Create Partition -- Islands -- Line Weights 
Minimum and maximum sizes of islands [2,70]
```
The command
```  
Generate network with islands
```
produces the new network containing all vertices and only the lines that define islands. We remove the vertices that don't belong to islands: 
```
[New network]     
Degree partition
Operations -- Network + Partition -- Extract -- SubNetwork Induced by the Union of Selected Clusters
```
Obtained network contains only part of the original networks. Create subpartiton for industrical categories and subvector of capital (`Example 4`)
```
[Choose Industrical categories partition as 1st]
[Choose Islands partition as 2nd partition] 
Partitions -- Extract SubPartition (2nd from 1st) 
[Choose Capital vector] 
[Choose Islands partition]
Operations -- Vector + Partition -- Extract SubVector 
```
Draw it. 
```
Export -- 2D -- SVG -- Line values -- Nested Classes
[accept the default number of classes suggested in the dialog box] 
```

## Cores 
If from a given graph G = (V, E) we recursively delete all nodes, and edges incident with them, of degree less than k, the remaining graph is the k core.
```
Network/Create Partition/k-Core/All
Info/Partition
Operations/Network+Partition/Extract Subnetwork 
Draw/Network+First Partition
```