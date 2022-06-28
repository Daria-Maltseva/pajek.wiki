Welcome to the wiki with the essential information on networks and files format that can be used in Pajek!     

## Networks

### Definition      
A **network** is based on two sets – set of nodes (vertices), that represent the selected units, and set of links (lines), that represent ties between units. They determine a graph. A link can be directed – an arc, or undirected – an edge. Additional data about nodes or links can be known – their properties (attributes, e.g.: name/label, type, value, etc.).  

Consider this graph representation of network as an example:  
![Example](http://vladowiki.fmf.uni-lj.si/lib/exe/fetch.php?cache=&media=ru:hse:rnet18:pic:ex1circ.png)

### One-mode and two-mode networks 
Besides ordinary (one-mode) networks, the extended type of networks is two-mode (bipartite) networks - networks between two disjoint sets of nodes.
Affiliation network is a typical example of a two-mode network, where one set of vertices is called actors, and another - events, e.g. directors and boards of corporations. Degrees for 2 sets have different meaning: for an event - size of an event, for an actor - rate of participation. 

## Networks in Pajek 
### File formats      
* Network (graph) `.net`, `.mat` 
* Partition (nominal or ordinal properties of nodes) `.clu `
* Vector (numerical properties of nodes) `.vec`
* Permutation (reordering of nodes, ordinal properties) 
* Cluster (subset of nodes) 
* Hierarchy (general tree structure on nodes) 

### Network formats    
There are several main formats of how the network data can be represented in Pajek. Let's look how the *one-mode network* above can be reprsented:   
1. Pajek Arcs/Edges (*.net format)    
[File example 1](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/Ex1.net)       
2. Pajek ArcsList/EdgesList (*.net format)   
[File example 2](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/Ex1-list.net)      
3. Pajek Matrix (*.mat format)    
[File example 3](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/Ex1-mat.mat)   

For a *two-mode network*, the data can be presented in the same format, but at the beginning it's important to specify the number of *all* vertices and then the number of vertices in the *first* mode, so that Pajek can differentiate between them.      
> 4. [File example 4](http://vlado.fmf.uni-lj.si/pub/networks/data/esna/scotland.htm) `Scotland.net`: Pajek two-mode network with 244 vertices (136 multiple directors and 108 companies), 356 edges (directorate), no arcs, no loops (_we notices that the number of the 1st set of vertces is missed, added it manually_). This information should be stored in the following way:      
> ```
> *Vertices     244  108
>  ```
These data files can be produced in any text editor, however you need to put the right file extention. 

### Vertices attributes
* Cluster - `.clu` extention    
[Ex1.clu](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/Ex1.clu) 
* Vector - `.vec` extention    
[Ex1.vec](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/Ex1.vec)
For both, you need to provide the number of vertices in the first line, and then insert the column with the values of the size = number of vertcies. 
```
*Vertices 6
4
5
2
...
```
Example: 
* `Scotland.net`
* `Industrial_categories.clu`: classification of the 108 companies according to industry type (1 - oil & mining, 2 - railway, 3 - engineering & steel, 4 - electricity & chemicals, 5 - domestic products, 6 - banks, 7 - insurance, 8 - investment.
* `Capital.vec`: the total capital or deposits of the (108) companies (in 1,000 pound sterling).       

### Special tools to create data in Pajek     
You can create Pajek files from text files:    
* From .csv tables:    
[txt2Pajek](http://www.pfeffer.at/txt2pajek) (by Juergen Pfeffer)(version 3)    
_This is a very useful program that can create Pajek 1-mode and 2-mode networks out of any Excel table._          
* Data for bibliometric analysis 
[WoS2Pajek](http://vladowiki.fmf.uni-lj.si/doku.php?id=pajek:wos2pajek) (by Vladimir Batagelj)      
[Description of](https://drive.google.com/open?id=1ELk9X03MGDjoqClULSO2FyCwxhY8guE7rF4zHWskE0Y) how to download data from WoS and to install WoS2Pajek program    

### Operating with the data
Start the program. There are two ways of *reading* and *saving* the files:     
* from the windows Networks, Partitions, Vectors, etc.
* from File (first in console) - go to Networks, Partitions, Vectors, etc.         

You can also **read and save** all the files you are working with (a project) by `File - Pajek project file - Read/Save`    
To save the properties of the graph visualization, go to `File - Ini File - Load/Save`

### Collected datasets 
[All data](https://github.com/Daria-Maltseva/pajek/blob/master/all_data.rar)