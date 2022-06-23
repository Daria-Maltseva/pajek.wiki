Welcome to the wiki with the essential information on networks and files format that can be used in Pajek!     

### Networks:   
A **network** is based on two sets – set of nodes (vertices), that represent the selected units, and set of links (lines), that represent ties between units. They determine a graph. A link can be directed – an arc, or undirected – an edge. Additional data about nodes or links can be known – their properties (attributes, e.g.: name/label, type, value, etc.).  

Consider this graph representation of network as an example:  
![Example](http://vladowiki.fmf.uni-lj.si/lib/exe/fetch.php?cache=&media=ru:hse:rnet18:pic:ex1circ.png)

### Networks in Pajek 
There are several main formats of how the network data can be represented in Pajek. Let's look how the network above can be reprsented:   
1. Pajek Arcs/Edges (*.net format)    
[File example 1](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/Ex1.net)       
2. Pajek ArcsList/EdgesList (*.net format)   
[File example 2](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/Ex1-list.net)      
3. Pajek Matrix (*.mat format)    
[File example 3](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/Ex1-mat.mat)      
All these files can be produced in any text editor, however you need to put the right file extention.   

You can also create Pajek files from text files:    
* From .csv tables:    
[txt2Pajek](http://www.pfeffer.at/txt2pajek) (by Juergen Pfeffer)(version 3)    
_This is a very useful program that can create Pajek 1-mode and 2-mode networks out of any Excel table._          
* Data for bibliometric analysis 
[WoS2Pajek](http://vladowiki.fmf.uni-lj.si/doku.php?id=pajek:wos2pajek) (by Vladimir Batagelj)      
[Description of](https://drive.google.com/open?id=1ELk9X03MGDjoqClULSO2FyCwxhY8guE7rF4zHWskE0Y) how to download data from WoS and to install WoS2Pajek program    
