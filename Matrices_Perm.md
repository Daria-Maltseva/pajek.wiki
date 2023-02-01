# Matrices and Permutation
Sometimes, reordering of matrix can by itself bring us an understanding about the network structure. In this part, we will learn how to reorder the nodes in the matric according to some partition and save it as a matrix with borders of the groups.  

Matricies can be of two types:
- adjacency matrix    
- affiliation matrix  

A permutation of a network is a renumbering of its vertices.    

## Application 

[Strike.net - не упорядоченная сеть](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/strike_NO.net)     
[Strike.paj - сеть и кластеринг](http://vlado.fmf.uni-lj.si/pub/networks/data/esna/strike.htm) `strike.paj ` (ordered by age and ethnicity group)      

**1.** Open the file `Strike.net`
```
Network - Info
```
Double click on Network`s name - choose the option "binary matrix". In the Network Window, you will get the image of the current network: 
```

                         1 1 1 1 1 1 1 1 1 1 2 2 2 2 2
       1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4   Label
----------------------------------------------------------------
   1.  . . . . . . . . . . # . . . # . . . . . . . . .   Xavier
   2.  . . . . # . # . . # . . . . # . . . . . . . . .   Utrecht
   3.  . . . . . . . . . . . . . . . . # . . . . . . .   Frank
   4.  . . . . . . . . . . . . . . . . . . . # # . # .   Domingo
   5.  . # . . . . . . # . . # . . # # . . . . . # . .   Norm
   6.  . . . . . . . . # . . . . . . . # . . . . . . #   Hal
   7.  . # . . . . . . . # . . . # . . . . . . . . . .   Russ
   8.  . . . . . . . . . . . # . . . . . # . . . . . #   Karl
   9.  . . . . # # . . . . . . # . . . . # # . # . . #   Bob
  10.  . # . . . . # . . . . . . . . . . . . . . # . .   Quint
  11.  # . . . . . . . . . . . . . # . . . . . . . . .   Wendle
  12.  . . . . # . . # . . . . . . . . . . . . . . . .   Ozzie
  13.  . . . . . . . . # . . . . . . . # . # . . . . .   Ike
  14.  . . . . . . # . . . . . . . . # . . . . . . . .   Ted
  15.  # # . . # . . . . . # . . . . . . . . . . . . .   Sam
  16.  . . . . # . . . . . . . . # . . . . . . . . . .   Vern
  17.  . . # . . # . . . . . . # . . . . . . . . . . #   Gill
  18.  . . . . . . . # # . . . . . . . . . . . . . . #   Lanny
  19.  . . . . . . . . # . . . # . . . . . . . . . . .   Mike
  20.  . . . # . . . . . . . . . . . . . . . . # . # .   Carlos
  21.  . . . # . . . . # . . . . . . . . . . # . . # .   Alejandro
  22.  . . . . # . . . . # . . . . . . . . . . . . . .   Paul
  23.  . . . # . . . . . . . . . . . . . . . # # . . .   Eduardo
  24.  . . . . . # . # # . . . . . . . # # . . . . . .   John
```
In this network, the nodes are represented randomly, without any partitioning by age and athnicity of the workers.     

**2.** Now lets open the `Strike.paj` file, where the network is already reordered according to the age and ethnicity of workers (this information is stored in the partition `Strike_groups.clu` file). 
```     
Partition - Info  
```    
```
==============================================================================
1. Strike_groups.clu (24)
==============================================================================
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1         4   16.6667         4   16.6667 Alejandro
         2         9   37.5000        13   54.1667 Frank
         3        11   45.8333        24  100.0000 Norm
 ----------------------------------------------------------------
       Sum        24  100.0000
```
**2.1.** Double click on network`s name - and choose the option "binary matrix". It is already looks much better.      
```
                         1 1 1 1 1 1 1 1 1 1 2 2 2 2 2
       1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4   Label
----------------------------------------------------------------
   1.  . # . . . . . . . . . . . . . . . . . . . . . .   Frank
   2.  # . # . # # . . . . . . . . . . . . . . . . . .   Gill
   3.  . # . # . . . . # . . . . . . . . . . . . . . .   Ike
   4.  . . # . . . . . # . . . . . . . . . . . . . . .   Mike
   5.  . # . . . # . . # . . . . . . . . . . . . . . .   Hal
   6.  . # . . # . # # # . . . . . . . . . . . . . . .   John
   7.  . . . . . # . # . . . . . . # . . . . . . . . .   Karl
   8.  . . . . . # # . # . . . . . . . . . . . . . . .   Lanny
   9.  . . # # # # . # . # . . . # . . . . . . . . . .   Bob
  10.  . . . . . . . . # . # # # . . . . . . . . . . .   Alejandro
  11.  . . . . . . . . . # . # # . . . . . . . . . . .   Carlos
  12.  . . . . . . . . . # # . # . . . . . . . . . . .   Eduardo
  13.  . . . . . . . . . # # # . . . . . . . . . . . .   Domingo
  14.  . . . . . . . . # . . . . . # # # . # . . # . .   Norm
  15.  . . . . . . # . . . . . . # . . . . . . . . . .   Ozzie
  16.  . . . . . . . . . . . . . # . . . . . . # . . .   Vern
  17.  . . . . . . . . . . . . . # . . . # . . . . . .   Paul
  18.  . . . . . . . . . . . . . . . . # . # # . . . .   Quint
  19.  . . . . . . . . . . . . . # . . . # . # . # . .   Utrecht
  20.  . . . . . . . . . . . . . . . . . # # . # . . .   Russ
  21.  . . . . . . . . . . . . . . . # . . . # . . . .   Ted
  22.  . . . . . . . . . . . . . # . . . . # . . . # #   Sam
  23.  . . . . . . . . . . . . . . . . . . . . . # . #   Xavier
  24.  . . . . . . . . . . . . . . . . . . . . . # # .   Wendle
```
We exchanged the numbers of vertices, but this does not affect the structure of the network: Networks 1 and 2 are **isomorphic**; that is, they
have the same structure. In the matrix, we exchanged vertex numbers in the rows and the columns, and we reordered the matrix obtaining a different matrix for the same structure.       

**2.2.** We can also save this matrix as a picture:     
```
File> Network> Export as Matrix to EPS> Original [in PostScript format]
```

**2.3.** We can use permutation and partition to make it looks even more structured:      

We must reorder the vertices according to their membership of the ethnic and age groups, which is available to us as a partition `strike_groups.clu` (in the project file `strike.paj`). When we derive a permutation from a partition, the vertices in the same class receive consecutive numbers.     
```
[Choose partition  `strike_groups.clu`]
Partition - Make Permutation
```
Choose the network, the partition, and the permutation to draw a matrix: 
```
File> Network - Export as Matrix to EPS> Using Permutation + Partition
```
You will get a **reordered matrix** with groups. 

**2.4.** Change the original network and partition according to permutation: 

Have a look at: 
- Original network as a binary matrix    
- Original partition (with magnifier)    
- Permutation (with magnifier)    
You will see that the vertices have different sequences. We need to reorder the network and partition (and vectors, if we had them) using the permutation we have. 

* Reorder the network itself      
Select the network and permutation: 
```
Operations> Network + Permutation - Reorder Network
```
Display the reordered network as a "binary matrix" by double-clicking its name in the drop list. 
```
                       1 1 1 1 1 1 1 1 1 1 2 2 2 2 2
       1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4   Label
----------------------------------------------------------------
   1.  . # # # . . . . . . . . # . . . . . . . . . . .   Alejandro
   2.  # . # # . . . . . . . . . . . . . . . . . . . .   Carlos
   3.  # # . # . . . . . . . . . . . . . . . . . . . .   Eduardo
   4.  # # # . . . . . . . . . . . . . . . . . . . . .   Domingo
   5.  . . . . . # . . . . . . . . . . . . . . . . . .   Frank
   6.  . . . . # . # . # # . . . . . . . . . . . . . .   Gill
   7.  . . . . . # . # . . . . # . . . . . . . . . . .   Ike
   8.  . . . . . . # . . . . . # . . . . . . . . . . .   Mike
   9.  . . . . . # . . . # . . # . . . . . . . . . . .   Hal
  10.  . . . . . # . . # . # # # . . . . . . . . . . .   John
  11.  . . . . . . . . . # . # . . # . . . . . . . . .   Karl
  12.  . . . . . . . . . # # . # . . . . . . . . . . .   Lanny
  13.  # . . . . . # # # # . # . # . . . . . . . . . .   Bob
  14.  . . . . . . . . . . . . # . # # # . # . . # . .   Norm
  15.  . . . . . . . . . . # . . # . . . . . . . . . .   Ozzie
  16.  . . . . . . . . . . . . . # . . . . . . # . . .   Vern
  17.  . . . . . . . . . . . . . # . . . # . . . . . .   Paul
  18.  . . . . . . . . . . . . . . . . # . # # . . . .   Quint
  19.  . . . . . . . . . . . . . # . . . # . # . # . .   Utrecht
  20.  . . . . . . . . . . . . . . . . . # # . # . . .   Russ
  21.  . . . . . . . . . . . . . . . # . . . # . . . .   Ted
  22.  . . . . . . . . . . . . . # . . . . # . . . # #   Sam
  23.  . . . . . . . . . . . . . . . . . . . . . # . #   Xavier
  24.  . . . . . . . . . . . . . . . . . . . . . # # .   Wendle
```

* Reorder partitions (and vectors) when reordering network:
```    
Operations> Partition + Permutation> Reorder Partition
```
So that the sequences of all vertices will be the same.   
Compare the oroginal and reordered partition: 
![image](https://user-images.githubusercontent.com/40298662/216042391-d51df1ac-29c5-4caa-853d-f480397f9a4b.png)     
![image](https://user-images.githubusercontent.com/40298662/216042484-21e25f77-cfcb-4321-8f86-535f0adef363.png)     
  

See also: Options to export network in a matrix format:      
```
File> Network> Export as Matrix to EPS> Options 
```