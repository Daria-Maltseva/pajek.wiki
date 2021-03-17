# Types of networks and some procedures in Pajek 

## Simple networks   
**Test**   
without coordinates:       
[example1]()       
[example2]()     
[example3]()   
with coordinates:     
[example1]()    
[example2]()     
[example3]()   

save coordinates: 
```
Pajek main window - Options - Read-Write - Save coordinates of vertices
```
**Borrowing materials**     
[Borrowing materials network](http://vlado.fmf.uni-lj.si/pub/networks/doc/ECPR/assign.1/as11.net)        
`Question Sometimes you cannot be present at the lectures. From whom would you like to borrow the teaching material? Choose no more than 3 students`      
[clustering]()

## Procedures - Vectors and partitions 
....

## Multirelational networks       

**Moreno sociogram**    
[Original pic](http://vlado.fmf.uni-lj.si/vlado/podstat/AO/pics/c13.jpg)    
[Keys](http://vlado.fmf.uni-lj.si/vlado/podstat/AO/pics/keys.jpg)    
Descriptions [1](http://vlado.fmf.uni-lj.si/vlado/podstat/AO/pics/soc1.jpg), [2](http://vlado.fmf.uni-lj.si/vlado/podstat/AO/pics/soc2.jpg)    
Structures [1](http://vlado.fmf.uni-lj.si/vlado/podstat/AO/pics/str1.jpg), [2](http://vlado.fmf.uni-lj.si/vlado/podstat/AO/pics/str2.jpg)

[Moreno net](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/Moreno.net)     
[Moreno ini](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/Moreno%20ini.ini) 

Saving network and associated info in project file and ini files:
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
(WA)T х WA = AA
```   
  
Other Examples of 1-mode and 2-mode networks:       
[Test Datasets](http://mrvar.fdv.uni-lj.si/sola/info4/uvod/net/data.zip)    

## Programs for Pajek files creation
[Text2Pajek](http://www.pfeffer.at/txt2pajek/)     
Data for bibliometric analysis [WoS2Pajek](http://vladowiki.fmf.uni-lj.si/doku.php?id=pajek:wos2pajek)