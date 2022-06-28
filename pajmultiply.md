(File People-Values)[https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/krasnodar_min_postsov.net]

Techniques for analyzing one-mode networks cannot always be applied to two-mode networks without modifications or change of meaning (e.g. network density should be considered for each set of vertices separately). The solution is to change two-mode network into one-mode network. Here we show how 1-mode network is constructed out of 2-mode network through the procedure of network multiplication.      

Note that the resulting network can have multiple lines, or be valued. Also loops should be considered (they mean size of an event and rate of participation). 

## Transformation of a 2-mode network  `

Let's come back to [Example 4](http://vlado.fmf.uni-lj.si/pub/networks/data/esna/scotland.htm). Now consider `Scotland.paj`, Pajek project file with the data:
* `Scotland.net`: Pajek two-mode network with 244 vertices (136 multiple directors and 108 companies), 356 edges (directorate), no arcs, no loops.
* `Industrial_categories.clu`: classification of the 108 companies according to industry type (1 - oil & mining, 2 - railway, 3 - engineering & steel, 4 - electricity & chemicals, 5 - domestic products, 6 - banks, 7 - insurance, 8 - investment.
* `Capital.vec`: the total capital or deposits of the (108) companies (in 1,000 pound sterling).       

Create partition according to two modes: 
```
Network -- 2-mode networks -- Partition into 2 modes
Network -- 2-mode networks -- 2-mode to 1-mode
```
* 1st set: rows, 2nd set: columns        
* Include loops: if we want to know the number of affiliations per vertex     
* Multiple lines:  if we want 1 line for each shared actor or event with labels of events/actors which create the line    

## Multiplication of a 2-mode network  

Very ofther used in bibliometric network analysis. Consider Pajek two-mode network of authors and works [AW](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/AW.net)      
Using the procedure of network multiplication, we can make a *Co-authorship network* as `AW х (AW)T = AA `
* Create transposed `AW(T) = WA`
```
Network - 2-mode network - Transpose 2-mode
```
* Multiply the original `AW` net with the transposed one: 
```
Network - 2-mode network - Transpose 2-mode
[choose transposed network as 1st]
[choose regular network as 2nd]
Network - Multiply Networks
```   
The resulting network is 1-mode network, which can be further analyzed.    

More on multiplication is [here](https://github.com/Daria-Maltseva/pajek/wiki/Multiply).     
When multiplying networks, network normalization can be used - [macros](https://github.com/bavla/biblio/tree/master/Pajek/macro).      