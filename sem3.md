# Seminar 3. Important nodes and subnetworks

Let's work with the following network objects:      
[World trade in miscellaneous manufactures of metal, 1994.](http://vlado.fmf.uni-lj.si/pub/networks/data/esna/metalwt.htm)        
[Informal communication within a sawmill on strike](http://vlado.fmf.uni-lj.si/pub/networks/data/esna/strike.htm)   

### Важные узлы в сети       
**Степень центральности**     
В семинаре 2 мы уже рассчитывали центральность. В Pajek есть различные меры центральности:        
```
Network - Create vector - Centrality - Degree - Input \ Output \ All 
Network - Create vector - Centrality - Weighted Degree - Input \ Output \ All [для взвешенных (с разным весом связей) сетей] 
Network - Create vector - Centrality - Closenness
Network - Create vector - Centrality - Betweenness 
...
```

### Подгруппы в сети      
**Выделение групп по атрибутам**        
Посмотрим на сеть `strike.paj` и выделим группу испаноговорящих работников (Strike_groups.clu: classification of the (24) employees according to age and ethnic group: 1 - Spanish-speaking employees, 2 - young (30 or younger) English-speaking employees, 3 - old (over 30) English- speaking employees). 
```
Partition - Info
[получаем] 
1. Strike_groups.clu (24)
==============================================================================
Dimension: 24
The lowest value:  1
The highest value: 3
Frequency distribution of cluster values:
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1         4   16.6667         4   16.6667 Alejandro
         2         9   37.5000        13   54.1667 Frank
         3        11   45.8333        24  100.0000 Norm
 ----------------------------------------------------------------
       Sum        24  100.0000
```
Выделяем группу 1: 
```
Operations - Network + Partition - Extract - SubNetwork Induced by Union of Selected Clusters [1]     
```
![Spanish2](https://user-images.githubusercontent.com/40298662/203666545-4461eef2-89d7-4346-bf02-a33159fecccf.jpg)

**Выделение групп по сетевым характеристикам**     
* **Компоненты**         
```
Network - Create Partition - Components [Weak/ Strong] 
```
Вспомните - в чем разница между слабыми и сильными компонентами? 

* **k-Core**    
k-Ядро - подграф, в котором каждый узел примыкает по крайней мере к минимальному числу k других узлов в подгруппе (in-, out-, all). 
Если из графа рекурсивно удалить все узлы и связи, инцидентные им, степени меньше чем k, оставшийся граф является k-ядром.      
```
Network - Create Partition - k-Core 
```
Результат для сети `strike.paj`: 
```
9. All core partition of N1 (24, core=3)
==============================================================================
Dimension: 24
The lowest value:  1
The highest value: 3
Frequency distribution of cluster values:
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1         1    4.1667         1    4.1667 Frank
         2        19   79.1667        20   83.3333 Gill
         3         4   16.6667        24  100.0000 Alejandro
 ----------------------------------------------------------------
       Sum        24  100.000
```
* **Подход островов / Islands Approach**
```
Network - Create Partition - Islands - Generate Networks with Islands [нужно нажать эту опцию]
Network - Create Partition - Islands - Line Weights [указать минимальный и максимальный размеры подгрупп; рекомендуется минимальный делать >=2]
```
Сеть `trade.paj` - размер [2, 10]     
```
15. Islands [Line Weights] in N2 [2,10] (80, Islands=3)
==============================================================================
Dimension: 80
The lowest value:  0
The highest value: 3
Frequency distribution of cluster values:
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0        65   81.2500        65   81.2500 Algeria
         1         2    2.5000        67   83.7500 Argentina
         2         7    8.7500        74   92.5000 Austria
         3         6    7.5000        80  100.0000 Canada
 ----------------------------------------------------------------
       Sum        80  100.000
```
Выделяем подгруппы: 
```
Operations - Network + Partition - Extract - SubNetwork Induced by Union of Selected Clusters [1-*]    
```
![Islands](https://user-images.githubusercontent.com/40298662/203669540-b87f3a16-ede7-483e-acc7-0d4b4cd4d4b9.jpg)

* **Клики и полные подграфы в сети**       
Максимально связанная подгруппа в сети, состоящая их 3+ узлов. Клики размера 3 могут быть найдены с помощью процедуры поиска Triadic Census. 

* **Выделение сообществ / Community detection**       
```
Network - Create Partition - Communities [Louvain Method / VOS Clustering] 
```

### Line cut 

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