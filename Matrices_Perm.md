# Matrices and Permutation
Sometimes, reordering of matrix can by itself bring us an understanding about the network structure. In this part, we will learn how to reorder the nodes in the matric according to some partition and save it as a matrix with borders of the groups.  

Matricies can be of two types:
- adjacency matrix    
- affiliation matrix  

A permutation of a network is a renumbering of its vertices.    

## Application 

[File](http://vlado.fmf.uni-lj.si/pub/networks/data/esna/strike.htm) `strike.paj `    
```     
info on network    
info on partition  
```    
double click on network`s name - binary matrix      
save as a picture:   
```
File> Network> Export as Matrix to EPS> Original [in PostScript format]
```
with permutation and partition: 
```
[choose partition - .clu]
Partition - Make Permutation
File> Network - Export as Matrix to EPS> Using Permutation + Partition
```
Reorder network and double click on its name: 
```
Operations> Network + Permutation - Reorder Network
```
! Dont forget to reorder partitions (and vectors) when reordering network:
```    
Operations> Partition + Permutation> Reorder Partition
```
Draw:
```
File> Network - Export as Matrix to EPS> Using Permutation + Partition
```

see also: options 
```
File> Network> Export as Matrix to EPS> Options 
```