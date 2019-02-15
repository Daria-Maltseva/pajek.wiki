## Indegree, outdegree vectors  
[Vlado`s Lecture 4. Subnetworks](http://vladowiki.fmf.uni-lj.si/lib/exe/fetch.php?media=ru:hse:rnet18:pdf:rnet3.pdf)   
Count vectors and permutations on HSE example file. Can save them and make distributions in R 

### Vectors 
```
[Open Network]
Network - Create vector - Centrality - Degree - Inout \ Output \ All 
(or other metrics) 
can save vector 
```
## Clusters
[Vlado`s Lecture 5. Connectivity](http://vladowiki.fmf.uni-lj.si/lib/exe/fetch.php?media=ru:hse:rnet18:pdf:rnet4.pdf)  

### Partitions 
```
[Open Network]
Network - Create partititon - Degree - Inout \ Output \ All 
(or other metrics) 
(can save partitions)
```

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
 
