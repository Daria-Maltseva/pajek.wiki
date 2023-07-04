# Basic operations in Pajek 

## Creation of networks 

### Create your network by hands 

For the network below, create a `net` format file, open it in Pajek and draw.     
Use the `vec` and `clu` format files to display the node size and partition color.     
![sem11](https://user-images.githubusercontent.com/40298662/200954914-39bedd2e-2d38-49e0-bd3e-c58e2c9cb960.png)    

Network:    
```
% HSE seminar 1; 2022
*Vertices 6
1 "a" 
2 "b" 
3 "c" 
4 "d" 
5 "e" 
6 "f" 
*Arcs
1 2
2 1
1 4
1 6
2 6
3 3
5 3
5 6
*Edges
2 5
3 4
```
[File net](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/sem1.net)    

Vector:     
```
*Vertices 6
1
2
3
2
1
3
```
[File vec](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/sem1.vec)    
Note that degree centrality for node C = 3, because it has a loop (so it is larger than the structurally similar to node D).    

Partition:     
```
*Vertices 6
1
2
1
2
1
2
```
[File clu](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/sem1.clu)    

### Basic network vizualization          
Look what changes when you draw different components and their combinations:
```
Draw -- Network
Draw -- Network + First Partition
Draw -- Network + First Partition + First Vector 
```  
In the `Draw` window, go to the `Options` menu and change the colors and sizes of nodes, links and labels.
```
Options -- Size -- of Vertices / Lines / Arrows etc. 
Options -- Colors -- Edges / Arcs / Vertcies -- Select [choose the color] 
```
After applying the partition, the color of the nodes is determined through
```
Partition Colors -- for Vertices
```
You need to open the palette and select a color for clusters 1 and 2 (as there are 2 in the file).
To display different line colors, check if the checkbox is unchecked in the item:   
```
Lines - Grey Scale
```
(otherwise this is a good option for visualizing large networks, showing the strength of the link with a gray gradient).
Save the picture:
```
Export -- 2D -- JPEG -- RUN [the picture will be as close as possible to what you see on the screen] 
Export -- 2D -- SVG -- General [the picture will differ from the image on the screen and will be mediated by the parameters in:] 
Export -- Options
```
To read and save the network, vector, partition, OR all at once (`paj` project file):    
```
File - Network / Vector / Partition - Read / Save 
[`paj` - project file; `ini` - file with parameters for visualization]
File - Pajek project file - Load / Save
File - ini file - Load / Save
```
### Coordinates 
**Without coordinates:**             
[example1](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/ex1.net)       
[example2](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/ex2.net)     
[example3](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/ex3.mat)   

**With coordinates:**       
[example1](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/ex1c.net)    
[example2](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/ex2c.net)     
[example3](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/ex3c.mat)   

To save coordinates of the vertices: 
```
Pajek main window - Options - Read-Write - Save coordinates of vertices
```

## Using prepared network files 

[Students dataset](http://vladowiki.fmf.uni-lj.si/doku.php?id=pajek:data:pajek:students)      
Networks     
[Borrowing materials](http://vlado.fmf.uni-lj.si/pub/networks/doc/ECPR/assign.1/as11.net)        
` Sometimes you cannot be present at the lectures. From whom would you like to borrow the teaching material? Choose no more than 3 students`      
[Inform about news](http://vlado.fmf.uni-lj.si/pub/networks/doc/ECPR/assign.1/as10.net)      
`Whom would you select to inform you about important news in school, if you were out of school because of illness? Choose no more than 3 students`     
[Birthday party](http://vlado.fmf.uni-lj.si/pub/networks/doc/ECPR/assign.1/as8.net)     
`Suppose you have a birthday next week and you organize a party. Whom would you like to invite to the party? Choose no more than 3 students`     
[Partition](https://github.com/Daria-Maltseva/pajek/blob/master/as.clu)          

## Basic network statistics

## Basic Network Concepts: Global Properties 
### Basic network description 
| Size | Dencity | Average Degree | Distancies | Strength of ties |

**Size | Density | Average Degree**
```
Network - Info - General 
```
(or use the I button next to the window `Networks`)  
(!) if you have lost the `Report` window, open it via (yes, sometimes you have to open it this way):
```
Info - Child Windows - Report Windows - Show 
```
What we get:      
* network size (number of vertices)    
* number of arcs, edges, loops, multiple lines    
* network dencity (with and without loops)   
* average degree

**Distances**     
```
Network - Create Vector - Distribution of Distances* [an asterisk means that the execution requires processing power and is best used for small networks]
```
What we get:
* geodesic, or distance (shortest path between 2 vertices) between the vertcies in the network    
* average distance,     
* graph diameter (marked as "The most distant vertices are ... Distance is")   

**Strenght of ties**       
```
Network - Info - Line values [select the number of clusters on which we distribute the weights of connections]
```

### Degree distribution 
```
Network - Create partition - Centrality - Degree - All | Indegree | Outdegree
```
You can also make a vector in the similar way and draw its distribution in R. 

### Network Centralization  
At first, we need to get **degree centrality**: 
```
Network> Create Partition> Degree> All
[or]
Network> Create New Network>Transform> Edges → Arcs [if the network contain edges, you count the edges as incoming and outgoing arcs] 
Network> Create New Network>Transform> Remove> Multiple Lines
Network>Create New Network>Transform> Remove> Loops 
Network> Create Partition> Degree> All
```
To get **degree centralization**, we need to calculate the variation of degree scores. For such calculations, **vectors** should be used. Degree centralization of a network is not reported together with the degree partition. We must use the following submenu to obtain degree centralization in the Report screen. This command also stores degree centrality scores of vertices as a vector.    
```
Create Vector> Centrality> Degree 
[Network - All Degree Centralization]
```

### Network ties transformation 

Transfoms reciprocal links from directed to undirected
```
Network - Create New Network - Transform - Arcs-> Edges - Bidirected Only     
Network - Create New Network - Transform - Edges-> Arcs    
```
## Important nodes
### Centrality       
Different measures of centrality:        
```
Network - Create vector - Centrality - Degree - Input \ Output \ All 
Network - Create vector - Centrality - Weighted Degree - Input \ Output \ All [для взвешенных (с разным весом связей) сетей] 
Network - Create vector - Centrality - Closenness
Network - Create vector - Centrality - Betweenness 
...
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

### Assortativity and Homophily      

**Degree assortativity** is a phenomenon in social networks when nodes with a high degree of links are associated with nodes with a high degree of links, while nodes with a low degree are associated with nodes with a low degree of links (similar to homophyly - "Birds of a feather flock together", but for numerical (not categorical, as in homophilia) variables). You can compare matching values for "sender" and "recipient".
> The suboptions Input–Input, Input–Output, Output–Input, Output–Output are relevant only for directed networks. Input–Output, for example, calculates the correlation between the indegree of the sending vertex and the outdegree of the receiving vertex. 
```
Network - Info - Degree Assortativity - Input/Output-Input/Output [for directed networks; for undirected, any option is suitable]
```
It returns the **assortative coefficient** - the Pearson correlation between the numerical values of the nodes (their degrees). Maximum value = 1, minimum = -1 (**disassortativity**).

### Network transitivity 

**Triadic census **        
Let's recall what types of triads exist (Triadic Census):           
![image](https://user-images.githubusercontent.com/40298662/203658453-54c62628-ecba-4fef-b2d0-a321b54ca8a7.png)         
Count the number of dyads and triads in the network, determine their reciprocity, find transitive triads:       
```
Network - Info - Triadic Census - [Report with models?] - Yes / No 
```
> The column headed “Number of Triads” shows the triad counts in the example network, and the column “Expected” lists the numbers of triads that are expected by chance in a network of this size containing this number of arcs. If the actual frequencies are close to the expected frequencies, the network conforms to none of the balance theoretic models, and we may conclude that its structure is random from the point of view of balance theory.

# Advanced analysis 
Network analysis of other types of networks 

## Two-mode networks
Let us look how to work with two-mode networks in Pajek - create, analyze, and multiply, making standard one-mode networks based out of them. 
[Data](http://mrvar.fdv.uni-lj.si/sola/info4/uvod/net/data.zip)     
Download the file (you can further need the examples of other networks) and find network `DAVIS.net`. 

### Two-mode networks: data input format 
Notice how we capture the information that the network is a two-mode network:
```
*Vertices 32 18 [the first number is the total number of nodes, the second is the number of nodes in the first dataset] 
1 "EVELYN" [from here to 18 women are represented] 
2 "LAURA"
3 "THERESA"
4 "BRENDA"
5 "CHARLOTTE"
6 "FRANCES"
7 "ELEANOR"
8 "PEARL"
9 "RUTH"
10 "VERNE"
11 "MYRNA"
12 "KATHERINE"
13 "SYLVIA"
14 "NORA"
15 "HELEN"
16 "DOROTHY"
17 "OLIVIA"
18 "FLORA"
19 "E1" [from here, the events are listed] 
20 "E2"
21 "E3"
22 "E4"
23 "E5"
24 "E6"
25 "E7"
26 "E8"
27 "E9"
28 "E10"
29 "E11"
30 "E12"
31 "E13"
32 "E14"
```
Basic information about the network: we get it in the standard way through `Info` (it is said that the network is a two-mode, and rows (rows) and columns (cols) are shown - the network is represented as a matrix):

### Two-mode network analysis
Usually, the approach to the analysis of two-mode networks is that we build one-mode networks based on them and analyze them using standard methods. However, there are also algorithms specially designed for the analysis of 2-mode networks. Let's consider some of them. 

**Eigen-vector approach**    
A variant of the analysis of 2-mode networks based on the idea of hubs and authorities proposed by Kleinberg for studying sites on the Internet:
```
According to this approach, there are two main types of web pages useful for finding information. Authoritative sources of information on a topic are called **authorities** (for example, if we want to know about leukemia, this is the National Cancer Institute's leukemia page). On the other hand, there are many pages on the Internet that are hand-crafted lists of links to authoritative web pages on a particular topic. These pages are not themselves authoritative sources of information on a particular topic, but are collections that someone interested in this topic created and can be defined as **hubs**. The proposed approach is to use **hub pages** to discover **authoritative pages**.
A good hub points to many good authorities, a good authority is the one that is pointed by many hubs. Thus, the definition of hubs and authorities is carried out iteratively.
```
For a two-mode network, the value of the vector (x, y) is determined by the links of `y` to all `x`, and of `x` to all `y`. For calculation we use:
```
Network/2-Mode Network/Important Vertices
```
We specify 5 and 5 for our network, and get:
```
1. Important vertices of N1 (32, R=5, C=5)
==============================================================================
Dimension: 32
The lowest value:  0
The highest value: 2

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0        22   68.7500        22   68.7500 CHARLOTTE
         1         5   15.6250        27   84.3750 EVELYN
         2         5   15.6250        32  100.0000 E5
 ----------------------------------------------------------------
       Sum        32  100.0000
```
Then we can calculate `Indegree` for the nodes and visualize through `Draw - Network + First Partition + First Vector` - we see that the nodes that fell into separate groups really differ in the strength of the connection.

<img width="957" alt="2022-12-01" src="https://user-images.githubusercontent.com/40298662/204919400-0ea49f2b-bfca-4e45-8bec-4a4ee827af44.png">      


### 2-mode to 1-mode trough network multiplication

In order to get a single-modal network, you need to multiply the network by itself. To do this, the original network needs to be transposed:
```
Network - 2-mode Network - Transpose 2-mode
```
Information on the transposed network is mirror information on the original network:     
```
Info on 2-Mode Network 2. Transpose of N1 [2-Mode] (32)
==============================================================================
2-Mode Network.
Number of vertices (n): 32
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                     0             93
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------
2-Mode Network: Rows=14, Cols=18 [здесь видим изменившееся количество узлов в обоих наборах] 
Density [2-Mode] = 0.36904762
Average Degree = 5.81250000
```

Original network - Women x Events (W x E), transposed - Events x Women (E x W). Accordingly, to get a 1-mode network of connected events EE, we multiply EW x WE, and to get a 1-mode network of connected women WW = WE x EW.   

**Events network EE**: 
```
ChooseTranspose of N1 [2-Mode] as 1st
Choose DAVIS.net as 2nd 
Networks - Multiply Networks - [Result is a 1-mode network? - Yes] 
```
Resulting network:
```
Multiplying N2 * N1 [1-Mode] (14)
==============================================================================
Number of vertices (n): 14
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1             14              0
Number of lines with value#1            132              0
----------------------------------------------------------
Total number of lines                   146              0
----------------------------------------------------------
Number of loops                          14              0
Number of multiple lines                  0              0
----------------------------------------------------------
Density [loops allowed] = 0.74489796
Average Degree = 20.85714286
```

**Women network WW**: 
```
Choose DAVIS.net as 1st
Choose Transpose of N1 [2-Mode] as 2nd
Networks - Multiply Networks - [Result is a 1-mode network? - Yes] 
```
Resulting network:
```
==============================================================================
4. Multiplying N1 * N2 [1-Mode] (18)
==============================================================================
Number of vertices (n): 18
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1             84              0
Number of lines with value#1            212              0
----------------------------------------------------------
Total number of lines                   296              0
----------------------------------------------------------
Number of loops                          18              0
Number of multiple lines                  0              0
----------------------------------------------------------
Density [loops allowed] = 0.91358025
Average Degree = 32.88888889
```
