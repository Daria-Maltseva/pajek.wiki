# Program Pajek for analysis and visualization of large networks   

During this DASS workshop, you will gain skills in working with the Pajek program:

* get acquainted with different formats for entering network data
* learn how to read additional information about node attributes
* learn how to create network objects
* learn how to open an existing set of network dataset for further work with it
* learn how to visualize networks in a general way

First, you need to [install Pajek ](https://github.com/Daria-Maltseva/pajek/wiki/Start).       
Pajek [data](https://github.com/bavla/Nets/blob/master/data/Pajek/README.md).       

## Practical task 1 
`Manually enter the data on communications between 6 students, create a network file, open it and visualize it in the Pajek program. Transfer mutual connections from arcs to edges, and make the size of nodes proportional to the popularity of students (the number of incoming ties).`

1. Create a list of all nodes 
```
% HSE Workshop, Network 1; 2025
*Vertices 6
1 "Anna" 
2 "Boris" 
3 "Carl" 
4 "Dan" 
5 "Elen" 
6 "Fedor" 
```
[Download file](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/Network1.net) 

2. Enter information on links to matrix in Excel format [по ссылке](https://disk.yandex.ru/i/KXZvj9D9uuIMlw). 

3. Combine nodes and links: add `*Matrix` after the list of nodes and insert the matrix from Excel.
Save it in the `net` resolution.
[Download file with matrix](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/Network1%2Bmat.net)    

4. Open file in Pajek 
```
File - Network - Read
```
or use the button Read Network (first yellow button)       

5. Transform lines  
```
Network - Create New Network - Transform - Arcs to Edges - Bidirected only - SUM
```
6. Count indegree centrality 
```
Network - Create vector - Centrality - Degree - Input 
```
7. Visualize network with vector 
```
Draw - Network + First vector 
```

### Other network file formats

Without coordinates:       
[example1](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/ex1.net)       
[example2](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/ex2.net)     
[example3](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/ex3.mat)   

With coordinates:     
[example1](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/ex1c.net)    
[example2](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/ex2c.net)     
[example3](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/ex3c.mat)  

Weighted:       
[USair](https://raw.githubusercontent.com/Daria-Maltseva/pajek/refs/heads/master/USAir97.net)    

Multirelational:      
[Biblio net](http://vlado.fmf.uni-lj.si/pub/vis/EUSN/bib.paj)    
[Moreno net](https://raw.githubusercontent.com/Daria-Maltseva/pajek/refs/heads/master/Moreno.net) 

2-mode:        
[2-mode](https://github.com/Daria-Maltseva/pajek/blob/master/DAVIS.NET) 

Signed:    
[Sampson](https://raw.githubusercontent.com/Daria-Maltseva/pajek/refs/heads/master/SampsonT4.paj) 

Pajek project file 
[Florentine](https://github.com/Daria-Maltseva/pajek/blob/master/Padgett.paj)    

## Practical task 2
`Consider working with ready-made network files. Using the example of a dataset on strikes, see what information we have and try to present it in a visualization. Then calculate the basic network characteristics.`       

1. Download dataset   
Informal communication within a sawmill on strike - [download](https://raw.githubusercontent.com/Daria-Maltseva/pajek/refs/heads/master/strike.paj). 

2. Watch the data     
We have a file of `paj` format, which includes two files - network object in `net` format and clustering (partition) in `clu` format.
```
*Network Strike.net
*Vertices     24
      1 "Frank"                                  0.0410    0.6175    0.5000  ellipse
      2 "Gill"                                   0.1781    0.5504    0.5000
      3 "Ike"                                    0.2640    0.4079    0.5000
      4 "Mike"                                   0.3465    0.3333    0.5000
      5 "Hal"                                    0.2995    0.4824    0.5000
...
*Arcs
*Edges
      1      2       1
      2      3       1
      2      5       1
...
*Partition Strike_groups.clu
*Vertices 24
      2
      2
      2
      2
...
```
3. Open file in Pajek 
```
File - Pajek project file - Read 
```
4. Visualize network 
```
Draw - Network + First Partition
```
5. Count main metrics 

**Size and density. Average degree**
```
Network - Info - General 
``` 

We get:   
* network size (number of nodes)    
* number of arcs, edges, loops, multiple lines     
* network density 
* average degree        

**Distances**     
```
Network - Create Vector - Distribution of Distances* [an asterisk means that execution requires computing power and is best suited for small networks]
```

We get:     
* geodesic distance - shortest path between any two nodes in the network     
> Open Vector and see what distances exist in network. 
* average distance    
* diameter - the largest geodesic distance in a network between any pair of nodes (marked as "The most distant vertices are ... Distance is")   

**Line weights**       
Look at the distribution of line weights by:
```
Network - Info - Line values [select the number of clusters into which we distribute the line weights]
```

**Node centrality and network centralization**         
This function allows calculating degree centrality: 
```
Create Vector - Centrality - Degree / Weighted degree / Closeness [Input, Output, All] / Betweenness 
```
When calculating the centrality of nodes, the centralization of the entire network is also calculated, which appears automatically in the Report window (`Network - All Degree Centralization`).

**Cohesive subgroups** 
* Components
```
Network - Create Partition - Components [Weak/ Strong] 
```
Here we get one component, since all nodes are connected, there are no isolates.  
* k-ядро    
k-core - a subgraph where each node is connected to at least a minimum number k of other nodes in the subgroup. If we recursively remove from the graph all nodes and links incident to them of degree less than k, the remaining graph is a k-core.
```
Network - Create Partition - k-Core 
```

## Practical task 3 
`Go back to the strike dataset. We'll try to use advanced algorithms to improve the visualization of the network (nodes as symbols or people).`

1. Let's take a closer look at the rules for entering information for visualization [via this link](https://github.com/Daria-Maltseva/pajek/wiki/Visual). 

2. Let's change the information in the file - for example, let's try to set new colors for the nodes marked as ellipse and box in the original file:        
![image](https://github.com/user-attachments/assets/7500c3ee-1491-4e14-8358-d9216144c26e)

```
ellipse ic Fuchsia bc Lavender
box ic Emerald bc ProcessBlue
```
While visualizing (`Draw - Network`) use:     
```
Options - Colors - Vertices - As Defined on Input File
```

3. Using Pajek's capabilities
**Option with symbols**      

To make the nodes invisible, the file itself should not contain a specification of the node colors. Let's go back to the first file we worked with.
Visualize the network without dividing into groups (partition), designate the node borders (vertices border) = 0, node color = white.     
```
Options -- Mark Vertices Using -- Cluster Symbols of Second Partition
Choose symbols: Options -- Symbols for Partition Clusters
Size: Options -- Size of Symbols -- Select (in the window that opens, select: 0.75 = 75% from node size; negative value -20 = absolute size in pixels, 20 - recommended value)
```
We can get something similar:    
![image](https://github.com/user-attachments/assets/cac79144-10dd-4bf9-80b1-758bc286a429)

**Option with humans-nodes** 
```
Export - Options - Shape - man 
Options -- Mark Vertices Using -- Cluster Symbols of Second Partition [make it unselected] 
```
We get something similar: 
![image](https://github.com/user-attachments/assets/da5593cb-a3a0-4ed0-b494-8367d9abaa78)

We can also change the node shape in the file itself - write `man` after the first node. And get something like:
![image](https://github.com/user-attachments/assets/ffb911a7-6294-4f69-b81a-1c4b5f492c9b)

Note that in the previous visualization the colors of the nodes and labels are different because they can be selected:
![image](https://github.com/user-attachments/assets/c72928d3-f4c9-4d11-8b69-b2e7a55cc0e4)


## Useful information 
1. When saving files, specify their extension in the name and save using quotation marks, for example "Network1.net" or "Partition1.clu". Then the files will be saved immediately in the required format.
2. If you have lost the report window (`Report`) or some other, you can restore them using the option:
```
Info - Child Windows - Report Windows - Show 
```
3. Save your analysis using:
```
File - Pajek Project File - Save
```
4. To save the details of the visualization you have made, use:
```
File - Ini File - Save
```
5. Set yourself a limit on the number of nodes to visualize, so that the program does not freeze when you work with very large networks and accidentally click the Draw button.
```
Options - Read / Write - Max vertices to Draw [1000] 
```

## Practical task 4 
`Let's try to work with REALLY LARGE networks.`
For network multiplication, transpose 2-mode network:    
```
Network - 2-mode Network - Transpose 2-mode      
Select Transposed network as First 
Select Original network as Second 
Networks - Multiply Networks - [Result is a 1-mode network? - Yes] 
```
For network transformation: 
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
