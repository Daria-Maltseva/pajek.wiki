## Cuts and Islands 
[Vlado`s Lecture 6. Cohesion](http://vladowiki.fmf.uni-lj.si/lib/exe/fetch.php?media=ru:hse:rnet18:pdf:rnet5.pdf)   

### Link cut
at first look at line values
```
[Open network]
Network - Info - Line values [write the number of clusters to which you`d like to split the line values]
```
choose treshold, and then go:
```
Network - Create new network - Transform - Remove - Lines with value - Lower than [treshold]
```

### Islands 
```
[Open Network]
Network - Create partititon - Islands - Generate networks with islands
Network - Create partititon - Islands - Line Weights [minimum and maximum numbers of nodes in isands] 
```
## Extract subnetwork from 1-mode network using partition 
choose any network
choose its partition
Operations - Network + Partition - Extract - SubNetwork Induced by Union of selected clusters [choose cluster you want]

## Extract subnetwork from 2-mode network using partition 

## Islands approach 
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
[New network] Degree partition
Operations -- Network + Partition -- Extract -- SubNetwork Induced by the Union of Selected Clusters
```
Obtained network contains only part of the original networks. Create subpartiton for industrical categories and subvector of capital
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