# General network properties
## Global 
The global computed properties are reported by Pajek’s commands or can be seen using the `Info` option.     

Number of vertices, lines, loops, multiple lines    
Density, Average Degree    
```
Network/Info/General
```
Also can be done via the main window `Network - Info Network`.

Line Values    
Triadic Census
Indices    
Degree Assortativity   
```
Network/Info/...
```
## Inspection 
Search for vertices: 
```
Vertex label - Vertex number 
```
...and lines:
```
Line - Rank of its value
```
Also some features can be done via the main window `View/Edit network - Info Network`.

## Local 
The local properties are computed by Pajek’s commands and stored in vectors or partitions. To get information about their
distribution use the `Info` option.     
The following commands produce the distribution of the **degree** and identify the nodes with the highest degree values. 
```
Network - Create Partition - Degree - All
Partition - Copy to vector
Vector - Info -  +10
```
To make a distribution, the obtained vector can be saved and sent to **R** (before that you might need to locate the program):
```
Tools/R/Send to R/Current Vector
```  
In **R** we can visualize the distribution:
```
summary(v2)
t <- table(v2)
x<-as.numeric(names(t))
plot(x,t,log=’xy’,main=’degree distribution’, xlab=’deg’,ylab=’freq’)
```

Another way to create a degree distribution: 
```
Network - Create vector - Centrality - Degree - Input/Output/All  
```
Note that the two commands above (through Partition and Vector) create the same vector.  

# New networks 
## Network creation  
Create new **regular** network:    
```
Network - Create New Network - Empty/Complete
````
Create new **random** network:  
Erdos and Renyi’s random network states that every possible link is included in a graph with a given probabilty _p_.
```
Network - Create Random Network - Bernoulli/Poisson/UndirectedGeneral [100] [2.5]
````
Check for other options. 

## Network transformation 
The network can be changed according its different characteristics.      
To **remove** selected vertices, arcs, edges, multiple lines, loops, etc.:    
```
Network - Create new network - Transform - Remove
```
Vertices can be also **added** (`Transform - Add - ...)`

Arcs can be **recoded** to edges, and vise versa: 
```
Network - Create new network - Transform - Arcs->Edges / Edges->Arcs / Bidirected arc->Arc
```
**Line values** can be set to 1, multiplied, divided, recoded, normalized, etc.
```
Network - Create new network - Transform - Line values
```