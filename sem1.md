# Seminar 1. Data input and basic visualization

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
Options -- Colors -- Edges / Arcs / Vertcies -- Select [выбираем цвет в палитре] 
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

### With different relations     
[example](http://vlado.fmf.uni-lj.si/pub/vis/EUSN/bib.paj)      

To save coordinates of the vertices: 
```
Pajek main window - Options - Read-Write - Save coordinates of vertices
```

## Home task to train:  
Create the network similar to the following one:     

![image](https://github.com/Daria-Maltseva/pajek/assets/40298662/68c0529b-c308-4ce2-ad64-17068e2ecf1b)

### How to make it 
```
*Vertices 7 
1 "Joel" 
2 "Sue"
3 "Diane"
4 "Mark"
5 "Bob"
6 "Cynthia"
7 "Lynn"
*Arcs :1 "Rejection"
3 6 
6 2
5 2 
*Arcs :2 "Attraction"
3 1
6 1 
7 1 
7 4 
5 3 
*Edges :3 "Mutual Rejection"
3 2 
*Edges :4 "Mutual Attraction"
1 2 
4 2 
4 3 
```
To differentiate the types of arcs and edges: 
```
Draw Network 
Options - Colors - Arcs / Edges - Relation number 
```
It will result with something similar: 
![HW1](https://github.com/Daria-Maltseva/pajek/assets/40298662/c3332402-8e21-4f53-8100-569bfe22e8ab)

To differentiate the types of nodes, add partition:  
```
*Vertices 7 
1
2
2
1 
1 
2 
2 
```
And draw: 
```
Draw Network + First Partition 
```
![HW1_col](https://github.com/Daria-Maltseva/pajek/assets/40298662/560b69d1-b350-475a-8b39-2233850faf02)

Save network with coordinates: 
```
*Vertices 7
 1 "Joel"                                   0.5087    0.4023    0.5000
 2 "Sue"                                    0.6371    0.1447    0.5000
 3 "Diane"                                  0.3352    0.2041    0.5000
 4 "Mark"                                   0.4723    0.7033    0.5000
 5 "Bob"                                    0.6371    0.7308    0.5000
 6 "Cynthia"                                0.3352    0.5485    0.5000
 7 "Lynn"                                   0.6918    0.4023    0.5000
*Arcs :1 "Rejection"
 3  6 1
 6  2 1
 5  2 1
*Arcs :2 "Attraction"
 3  1 1
 6  1 1
 7  1 1
 7  4 1
 5  3 1
*Edges :3 "Mutual Rejection"
 2  3 1
*Edges :4 "Mutual Attraction"
 1  2 1
 2  4 1
 3  4 1
```
But with some more manipulations, you can get something very similar to the first one: 
![HWfin](https://github.com/Daria-Maltseva/pajek/assets/40298662/5f11fff2-354b-4917-b315-bc3e96e0c58d)

![image](https://github.com/Daria-Maltseva/pajek/assets/40298662/68c0529b-c308-4ce2-ad64-17068e2ecf1b) 

Learn how to do it in [Seminar 2. Advanced visualization](https://github.com/Daria-Maltseva/pajek/wiki/Visual)     