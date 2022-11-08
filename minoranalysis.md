[all data](https://github.com/Daria-Maltseva/pajek/blob/master/all_data.rar)

# Types of networks and some procedures in Pajek 
[Vlado Batagelj Lecture - Description of networks](http://vladowiki.fmf.uni-lj.si/lib/exe/fetch.php?media=ru:hse:rnet18:pdf:rnet1.pdf)  

## Simple networks   
**Test**   
without coordinates:       
[example1](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/ex1.net)       
[example2](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/ex2.net)     
[example3](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/ex3.mat)   
with coordinates:     
[example1](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/ex1c.net)    
[example2](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/ex2c.net)     
[example3](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/ex3c.mat)   

save coordinates: 
```
Pajek main window - Options - Read-Write - Save coordinates of vertices
```
** Simple networks **    
[Students dataset](http://vladowiki.fmf.uni-lj.si/doku.php?id=pajek:data:pajek:students)      
Networks     
[Borrowing materials](http://vlado.fmf.uni-lj.si/pub/networks/doc/ECPR/assign.1/as11.net)        
` Sometimes you cannot be present at the lectures. From whom would you like to borrow the teaching material? Choose no more than 3 students`      
[Inform about news](http://vlado.fmf.uni-lj.si/pub/networks/doc/ECPR/assign.1/as10.net)      
`Whom would you select to inform you about important news in school, if you were out of school because of illness? Choose no more than 3 students`     
[Birthday party](http://vlado.fmf.uni-lj.si/pub/networks/doc/ECPR/assign.1/as8.net)     
`Suppose you have a birthday next week and you organize a party. Whom would you like to invite to the party? Choose no more than 3 students`     
[Partition](https://github.com/Daria-Maltseva/pajek/blob/master/as.clu)       
[World trade in miscellaneous manufactures of metal, 1994](http://vlado.fmf.uni-lj.si/pub/networks/data/esna/metalwt.htm)     
[Informal communication within a sawmill on strike](http://vlado.fmf.uni-lj.si/pub/networks/data/esna/strike.htm)      
[Student government discussion network](http://vlado.fmf.uni-lj.si/pub/networks/data/esna/student.htm)      
## Procedures: Vectors and partitions 
### assigned vector or partition     
[as.clu](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/as.clu)     
[as.vec](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/as.vec)     

### Draw network 
```
Draw - Network / Network + Partitin / Network + Vector, etc
```

### Create vector 
```
Network - Create vector - Centrality - Degree - Input \ Output \ All 
OR other metrics 
can save: 
File - Vector - Save
```
### Create partition     
```
Network - Create partititon - Degree - Input \ Output \ All 
OR other metrics 
can save: 
File - Partition - Save
```
### Link cut
for valued networks     
[as11val.net](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/as11val.net)
```
[look at line values]
Network - Info - Line values [write the number of clusters to which you`d like to split the line values]
[choose treshold]
Network - Create new network - Transform - Remove - Lines with value - Lower than [treshold]
```

## Multirelational networks       

**Moreno sociogram**    
[Original pic](http://vlado.fmf.uni-lj.si/vlado/podstat/AO/pics/c13.jpg)    
[Keys](http://vlado.fmf.uni-lj.si/vlado/podstat/AO/pics/keys.jpg)    
Descriptions [1](http://vlado.fmf.uni-lj.si/vlado/podstat/AO/pics/soc1.jpg), [2](http://vlado.fmf.uni-lj.si/vlado/podstat/AO/pics/soc2.jpg)    
Structures [1](http://vlado.fmf.uni-lj.si/vlado/podstat/AO/pics/str1.jpg), [2](http://vlado.fmf.uni-lj.si/vlado/podstat/AO/pics/str2.jpg)

[Moreno net](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/Moreno.net)     
[Moreno ini](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/Moreno%20ini.ini) 

### Saving network and associated info
```
File - Pajek project file - Save
File - ini file - Save
```
For reading the files, the same but "Load"

**Bibliographic network**  
* Books [Generalized Blockmodeling](https://www.cambridge.org/tw/academic/subjects/sociology/sociology-general-interest/generalized-blockmodeling)      
* Article [Clustering with relational constraint](https://link.springer.com/article/10.1007/BF02293706)     
* Article [Partitioning signed social networks](https://www.sciencedirect.com/science/article/abs/pii/S0378873308000397)     
* Article [The Strength of Weak Ties](https://www.journals.uchicago.edu/doi/abs/10.1086/225469)    
[Pajek project file](http://vlado.fmf.uni-lj.si/pub/vis/EUSN/bib.paj)     
[Pajek ini file](http://vlado.fmf.uni-lj.si/pub/vis/EUSN/bib.ini)      

## 2-mode networks    
* [Exploratory Social Network Analysis with Pajek](https://www.amazon.com/Exploratory-Social-Network-Analysis-Pajek/dp/1108474144)      
* [Analysis and visualization of large networks with program package Pajek](https://casmodeling.springeropen.com/articles/10.1186/s40294-016-0017-8)       
[Pajek network AW](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/AW.net)      
Coauthorship network throught network multiplication:
```
transposed AW(T) = WA 
AW х (AW)T = AA
Network - 2-mode network - Transpose 2-mode
[choose transposed network as 1st]
[choose regular network as 2nd]
Network - Multiply Networks
```   
More on multiplication is [here](https://github.com/Daria-Maltseva/pajek/wiki/Multiply)

### Other Examples of 1-mode and 2-mode networks:  

Real [WA network](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/WA.net)       
[Datasets](http://mrvar.fdv.uni-lj.si/sola/info4/uvod/net/data.zip)   
2-mode network [DAVIS](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/DAVIS.NET)       

## Programs for Pajek files creation
From text tables to Pajek [Text2Pajek](http://www.pfeffer.at/txt2pajek/)     
Data for bibliometric analysis [WoS2Pajek](http://vladowiki.fmf.uni-lj.si/doku.php?id=pajek:wos2pajek)

## Visualization
[Hints for visualization](https://github.com/Daria-Maltseva/pajek/wiki/Visual)      
![Pic](https://github.com/Daria-Maltseva/pajek/blob/master/PicVis.jpg)