For the [Example 4](http://vlado.fmf.uni-lj.si/pub/networks/data/esna/scotland.htm) `Scotland.paj` network, standard techniques for extracting classes from a partition can be applied:   
```
Network -- Create Partiton -- Degree -- Input [select as 1st]
2-mode partition [select as 2nd]
Partitions -- Extract SubPartition (second from first) 
Partition -- Info
```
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