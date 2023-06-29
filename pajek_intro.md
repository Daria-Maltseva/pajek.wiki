# Data input and basic visualization

## Drawing network from the picture 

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

**Vizualization**     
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
## Other network file formats

### Without coordinates:       
[example1](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/ex1.net)       
[example2](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/ex2.net)     
[example3](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/ex3.mat)   

### With coordinates:     
[example1](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/ex1c.net)    
[example2](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/ex2c.net)     
[example3](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/ex3c.mat)   

To save coordinates of the vertices: 
```
Pajek main window - Options - Read-Write - Save coordinates of vertices
```

## Open already prepared files from the folder 

[Students dataset](http://vladowiki.fmf.uni-lj.si/doku.php?id=pajek:data:pajek:students)      
Networks     
[Borrowing materials](http://vlado.fmf.uni-lj.si/pub/networks/doc/ECPR/assign.1/as11.net)        
` Sometimes you cannot be present at the lectures. From whom would you like to borrow the teaching material? Choose no more than 3 students`      
[Inform about news](http://vlado.fmf.uni-lj.si/pub/networks/doc/ECPR/assign.1/as10.net)      
`Whom would you select to inform you about important news in school, if you were out of school because of illness? Choose no more than 3 students`     
[Birthday party](http://vlado.fmf.uni-lj.si/pub/networks/doc/ECPR/assign.1/as8.net)     
`Suppose you have a birthday next week and you organize a party. Whom would you like to invite to the party? Choose no more than 3 students`     
[Partition](https://github.com/Daria-Maltseva/pajek/blob/master/as.clu)          

# Basic network statistics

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
> Distribution of Distances - open as vector and see the distances in the network - in strike.net we have them from 1 to 6     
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
Network - Create New Network - Transform - Edges->Arcs    
```
# Important nodes
## Centrality       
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