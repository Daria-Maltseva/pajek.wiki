# Analysis of 2-mode (bipartite) networks with Pajek 
In the previous seminars, we have already observed some examples of 2-mode networks. One examples is bibliographic networks:       
* [Exploratory Social Network Analysis with Pajek](https://www.amazon.com/Exploratory-Social-Network-Analysis-Pajek/dp/1108474144)      
* [Analysis and visualization of large networks with program package Pajek](https://casmodeling.springeropen.com/articles/10.1186/s40294-016-0017-8)       
[
Pajek network AW](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/AW.net)      
We can make a Coauthorship network throught network multiplication:
```
transposed AW(T) = WA 
AW х (AW)T = AA
Network - 2-mode network - Transpose 2-mode
[choose transposed network as 1st]
[choose regular network as 2nd]
Network - Multiply Networks
```   
More on multiplication is [here](https://github.com/Daria-Maltseva/pajek/wiki/Multiply)     

However, more typical example would be Affiliation network, where one set of vertices is called actors, and another -- events, e.g. directors and boards of corporations. 
Example dataset [Scotland.paj](http://vlado.fmf.uni-lj.si/pub/networks/data/esna/scotland.htm)     
Degrees for 2 sets means:    
* for an event -- size of an event   
* for an actor -- rate of participation           

`Scotland.paj`: Pajek project file with the data:
* `Scotland.net`: Pajek two-mode network with 244 vertices (136 multiple directors and 108 companies), 356 edges (directorate), no arcs, no loops.
* `ndustrial_categories.clu`: classification of the 108 companies according to industry type (1 - oil & mining, 2 - railway, 3 - engineering & steel, 4 - electricity & chemicals, 5 - domestic products, 6 - banks, 7 - insurance, 8 - investment.
* `Capital.vec`: the total capital or deposits of the (108) companies (in 1,000 pound sterling).       
We notices that in the `Scotland.net` the number of the 1st set of vertces is missed, added it manually.   
```
*Vertices     244  108
       1 "north british railway"                  0.0000    0.0000    0.5000
```
Create partition according to modes: 
```
Network -- 2-mode networks -- Partition into 2 modes
```
[earl of dalkeith](https://en.wikipedia.org/wiki/Walter_Scott,_Earl_of_Dalkeith)     

Techniques for analyzing one-mode networks cannot always be applied to two-mode networks without modifications or change of meaning, e.g. network density should be considered for each set of vertices separately. The solution is to change two-mode network into one-mode network. The resulting network can have multiple lines, or be valued. Also loops should be considered (they mean size of an event and rate of participation). 
```
Network -- 2-mode networks -- 2-mode to 1-mode
```
* 1st set: rows, 2nd set: columns     
* Include loops: if we want to know the number of affiliations per vertex     
* Multiple lines:  if we want 1 line for each shared actor or event with labels of events\actors which create the line    

Standard techniques for extracting classes from a partition can be applied:   
```
Network -- Create Partiton -- Degree -- Input [select as 1st]
2-mode partition [select as 2nd]
Partitions -- Extract SubPartition (second from first) 
Partition -- Info
```

## Islands approach 
The networks should be valued. 
```
Network -- Create Partition -- Islands -- Line Weights 
Minimum and maximum sizes of islands [2,70]
```
The command
```  
Generate network with islands
```
produces the new network containing all vertices and only the lines that define islands. We remove the vertices that don't belong to islands: 
```
[New network] Degree partition
Operations -- Network + Partition -- Extract -- SubNetwork Induced by the Union of Selected Clusters
```
Obtained network contains only part of the original networks. Create subpartiton for industrical categories and subvector of capital
```
[Choose Industrical categories partition as 1st]
[Choose Islands partition as 2nd partition] 
Partitions -- Extract SubPartition (2nd from 1st) 

[Choose Capital vector] 
[Choose Islands partition]
Operations -- Vector + Partition -- Extract SubVector 
```

Draw it. 
```
Export -- 2D -- SVG -- Line values -- Nested Classes
[accept the default number of classes suggested in the dialog box] 
```