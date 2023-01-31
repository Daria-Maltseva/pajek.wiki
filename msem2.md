# Семинар 2. Базовые операции в Pajek 
Используйте сети:    
[Мировая торговля различными изделиями из металла, 1994](http://vlado.fmf.uni-lj.si/pub/networks/data/esna/metalwt.htm)     
[Неформальное общение на лесопилке во время забастовки](http://vlado.fmf.uni-lj.si/pub/networks/data/esna/strike.htm)  

Откройте сети `net` и связанные файлы (`vec`, `clu`), либо файл `paj`, и попробуйте сделать следующие шаги. Внимательно прочтите описание сетей, обратите внимание на их характеристики и подумайте, что из предложенного вы можете сделать, а что нет. 

- выведите основную информацию по сети 
```
Network - Info - General 
```
(или используем кнопку I рядом с окошком Networks)      

- посчитайте для узлов различные виды центральностей, выведите топ значений 
```
Network - Create vector - Centrality - Degree - Input \ Output \ All 
```

- сделайте line cut для сети, удалите узлы-изолянты (node cut)     
```
[смотрим на line values]
Network - Info - Line values [write the number of clusters to which you`d like to split the line values]
[выбираем пороговое значение]
Network - Create new network - Transform - Remove - Lines with value - Lower than [treshold]
[чтобы удалить узлы-изолянты]
Network - Create Partition - Centrality - Degree - All [смотрим на partition, видим кластер 0] 
Operations - Network + Partition - Extract - SubNetwork Induced by Union of Selected Clusters [1-*, т.е. не включаем кластер 0] 
получаем подсеть без изолянтов
```
Для сети `strike` этот пункт невыполним, т.к. сеть является невзвешенной (сила всех связей = 1, что видно из файла). 

- переведите взаимные связи из направленных в ненаправленные 
```
Network - Create New Network - Transform - Arcs->Edges - Bidirected Only [только взаимно направленные]    
```
Для сети `strike` этот пункт невыполним, т.к. сеть является ненаправленной (имеет только edges, видно из файла). С ней можно сделать обратную процедуру: 
```
Network - Create New Network - Transform - Edges->Arcs    
```

- визуализируйте получившуюся сеть, поменяйте цвета, сохраните визуализации (используйте код выше, также см. подсказки [здесь](https://github.com/Daria-Maltseva/pajek/wiki/visualization)
```
Draw -- Network
Draw -- Network + First Partition
Draw -- Network + First Partition + First Vector 
``` 
