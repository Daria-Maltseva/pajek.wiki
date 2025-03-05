# Indirect approach: Roles and Positions - Equivalence

In social network analysis, we concentrate on the patterns of ties. We want to identify actors that have similar patterns of ties to find whether they are associated with a particular role or role set, or we want to check whether people with similar role sets are involved in characteristic patterns of ties.    

A **position** is equated to a particular **pattern of ties**. Actors with similar patterns of ties are said to be **relationally equivalent**, to constitute an **equivalence class**, or to occupy **equivalent positions** in the network.    

Two vertices are **structural equivalent** if they have identical ties with themselves, each other, and all other vertices. This definition implies that structural equivalent vertices can be exchanged with no consequences to the structure of the network. We can say that vertices that are structuraly equivalent have **identical rows and columns** (except for the cells on the diagonal) in the adjacency matrix. Structural equivalence is based on the **similarity** or **dissimilarity** between vertices with respect to the profile of their rows and columns in the adjacency matrix.     

The (dis)similarity of two vertices can be calculated and expressed by an index that ranges from 0 (completely similar) to 1 (completely different).   
Knowing the (dis)similarities between all pairs of vertices, we can cluster vertices that are (nearly) structural equivalent into positions by **hierarchical clustering**.   

## Application 

[File](https://github.com/bavla/Nets/blob/master/data/Pajek/esna/metalWT.md) `world_trade.paj`   
```
Network `Imports_manufactures` - Info  
Partition `World_system_1980` - Info    
```
```
=============================================================================
1. World_system_1980 (80)
=============================================================================
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1        11   13.7500        11   13.7500 Belgium /Lux.
         2        17   21.2500        28   35.0000 Argentina
         3        15   18.7500        43   53.7500 Chile
         4         9   11.2500        52   65.0000 El Salvador
   9999998        28   35.0000        80  100.0000 Algeria
 ----------------------------------------------------------------
       Sum        80  100.0000
```
Select clusters from 1 to 4:  
```
Opertaions - Network + Partition - Extract - Subnetwork Induced by the Union of Selected Clusters [1-4]  
```
Change the Label to `World system_Reduced ``(File - Network - ...)` and look at the Info for this network: 
```
==============================================================================
2. World system_Reduced (52)
==============================================================================
Number of vertices (n): 52
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0              0
Number of lines with value#1            639              0
----------------------------------------------------------
Total number of lines                   639              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  2              0
----------------------------------------------------------

Density1 [loops allowed]    = 0.23631657
Density2 [no loops allowed] = 0.24095023
Average Degree = 24.57692308
```
We can look at it as a matrix:
```
Partition - Make permutation 
File - Network - Export as Matrix - EPS - Using partition and permutation
```
The network is directed, so the matrix is not symmetric although the values of imports are often in the same range as the values of exports.
The matrix reveals some characteristics of a core-periphery structure that we have noted before: many and strong ties within the core and between
the core and the semiperiphery, but few and weak ties within the semiperiphery and the periphery. 

### Calculate dissimilarity of the rows and columns: 
**1.** The method requires that we indicate which vertices it should use. We must identify them in a special data object, which is called a **cluster**. We want to include all countries, so we create a **cluster containing all vertices** with:
```
Cluster> Create Complete Cluster   
[it will propose the dimension of cluster of 52 - as many vertcies as we have in network
```
! If you want to restrict your analysis to a part of the network, however, identify the vertices for which you want to compute dissimilarities in a partition and translate the desired class or classes from this partition into a cluster with:   
```
Partition> Make Cluster> Vertices from selected Clusters   
```
**2.** Calculate dissimilarity.    
There are several dissimilarity indices, but we present and use only the **index d1**. The dissimilarity d1 of two vertices is simply the number of neighbors that they do not share (normalized to the interval 0–1). This index may be restricted to input neighbors (Input; the columns are compared) or output neighbors (Output; the rows are compared), or it may consider both input and output neighbors (All). Choose the **All** command unless you have good reasons for concentrating on either input or output neighbors.   
```
[select]
Operations> Network + Cluster> Dissimilarity∗> Network based> Options> Report Matrix [note: do not select the other options in this submenu]
Operations> Network + Cluster> Dissimilarity∗> Network based> d1> All
```
* ! Note that this network is directed and very dense because each pair of vertices that are not completely similar (hence: have a dissimilarity larger than 0) are connected by a pair of arcs. As a rule, do not attempt to draw and energize this network.   
* ! The d1 dissimilarity index examines the neighborhoods of vertices, so it does not consider the values of lines. If you want the dissimilarity scores to **reflect line values**, you should select the Euclidean or Manhattan distance indices (d5 and d6).        

It results with the **Dendrogram of the Hierarchical Clustering** [Ward], which is proposed to be saved in your folder.     

* ! “Ward” refers to the default hierarchical clustering method in Pajek. Other methods are accessible by:    
```
Network> Create Hierarchy> Clustering - Hierarchy [Edit screen]
```

### Divide the network into clusters according to dissimilarity 
Have a look at the dendrogram obtained and think about the clusters that can be obtained.    
Open the `Hierarchy` (with Magnifier): 
```
Hierarchy - Edit - Show Subtree [open the Root] 
```
* The figures in square brackets tell you the dissimilarity of the clusters or vertices that are joined; a larger value means that they are more dissimilar.       

First, we must close the clusters in the hierarchy that we want to split no further. Select a cluster by left-clicking it in the **Hierarchy Edit** screen and select:    
```
Change Type [from the Edit menu of the Hierarchy Edit screen or press Ctrl-T]
```
Which clusters represent structural equivalence classes and which do not? Under a strict approach to structural equivalence, vertices with **zero dissimilarity are structural equivalent**. In real social networks, however, such vertices are seldom found, so we consider clusters of vertices that are not very dissimilar to represent structural equivalence classes.        
* ! Always cut it from “right to left”: Separate the most dissimilar clusters first.     

### Create a partition from the hierarchy that identifies the clusters   
```
Hierarchy> Make Partition
Partition - info 
```
We can get something like this: 
```
==============================================================================
5. From Hierarchy H1 (52) 
==============================================================================
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1        13   25.0000        13   25.0000 Argentina
         2         8   15.3846        21   40.3846 Australia
         3         6   11.5385        27   51.9231 Austria
         4        19   36.5385        46   88.4615 Croatia
         5         6   11.5385        52  100.0000 France Mon.
 ----------------------------------------------------------------
       Sum        52  100.0000
```

### Create matrix  
Select:    
Hierarchical Clustering Permutation [Ward]    
Partition from Hierarchy    
Original network [Pay attention to it, as it is changed into the Network based on Dissimilarity]  
```
File> Network> Export as Matrix to EPS> Using Permutation + Partition
```
Matrix with blue lines indicating the splits that we made in the hierarchy of clusters - the number of cluster we observed above is the same.   

### Image matrix   
```
Operations - Network + Partition (done From Hierarchy) - Shrink network
```   

