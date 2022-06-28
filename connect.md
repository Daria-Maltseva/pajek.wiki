# Connectivity 
[Medici](https://github.com/Daria-Maltseva/pajek/blob/master/padgett.paj)      
Connectivity shows the local properties of networks, and helps imspecting the top nodes.  
 
## Components
```
Network - Create Partition - Components - Weak / Strong 
```
We can shrink strong components
```
Operations - Network+Partition - Shrink Network
```
## Importance
To identify important / interesting elements (nodes, links) in a network we often try to express our intuition about important / interesting element using an appropriate measure (index, weight). Two main types of indices:       
* networks containing directed links (we replace edges by pairs of opposite arcs): measures of importance; networks with two subgroups: measures of influence, based on out-going arcs; and measures of support, based on incoming arcs;      
* measures of centrality, based on all links.  
 
### Degree   
Degree = centrality    
Support = indegree     
Influence = outdegree    
```
Network- Create Partition- Degree - All / Input / Output 
Network - Create Vector - Centrality - Degree - All / Input / Output 
```
### Closenness 
```
Network/Create Vector/Centrality/Closeness
Network/Create New Network/Subnetwork with Paths/Info on Diameter
```
### Betweeness 
```
Network/Create Vector/Centrality/Betweenness
```
### Hubs and authorities
To each node v of a network N = (V,L) we assign two values: quality of its content (authority) x-v and quality of its references
(hub) y-v .
A good authority is selected by good hubs; and good hub points to good authorities.
```
Network/Create New Network/Subnetwork with Paths/Info onNetwork/Create Vector/Centrality/Closeness
Network/Create Vector/Centrality/Betweeness
Network/Create Vector/Centrality/Hubs-Authorities
Network/Create Vector/Centrality/Clustering Coefficients
```