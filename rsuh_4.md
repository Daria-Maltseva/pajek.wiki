# Сплоченные подгруппы в сети 
В этой теме мы рассматриваем три подгруппы тем: 
* Диады и триады (как основные "кирпичики" для формирования сплоченных подгрупп) 
* Выделение подгрупп в сети методом отсечения 
* Выделение компонентов - максимальная (слабо) связанных подсетей в сети -- где все узлы являются достижимыми.    
* Поиск сплоченных подгрупп по разным основаниям     

# Диады и триады

Диады и триады являются наименьшими структурами в сети, которые указывают на формирование сплоченных групп. На уровне **диады** (пары акторов) взаимность (или реципрокность) связей в направленных сетях сигнализирует о формировании подгруппы (что происходит в результате гомофилии -- тенденции выстраивать связи с похожими другими). На уровне триады (трех акторов) закрытие происходит в результате тенденции к сплочению (согласно правилу транзитивности: два узла, связанные друг с другом, будут также связаны между собой; "друг моего друга -- мой друг") и сигнализирует о формировании сплоченной подгруппы на местном уровне.        
     
Напомним, какие типы (диад и) триад существуют (Triadic Census):        
![image](https://user-images.githubusercontent.com/40298662/203658453-54c62628-ecba-4fef-b2d0-a321b54ca8a7.png)         
Посчитать количество диад и триад в сети, определить реципрокность, найти транзитивные триады можно с помощью:         
```
Network - Info - Triadic Census - [Report with models?] - Yes / No 
```
Пример выдачи [Yes] -- когда указаны модели для каждого типа триады: 
```
  Type    Number of triads (ni)            Expected (ei)             (ni-ei)/ei     Model
----------------------------------------------------------------------------------------------------------
   3 - 102                   664                   63.64                    9.43     Balance [реципрокные отношения в диаде] 
  16 - 300                    12                    0.01                  869.41     Balance [реципрокные отношения в триаде] 
----------------------------------------------------------------------------------------------------------
   1 - 003                  1280                  832.18                    0.54     Clusterability
----------------------------------------------------------------------------------------------------------
   4 - 021D                    0                   63.64                   -1.00     Ranked Clusters [ранжированные кластеры]
   5 - 021U                    0                   63.64                   -1.00     Ranked Clusters [ранжированные кластеры]
```
Пример выдачи [No] -- когда не указаны модели для каждого типа триады: 
```
   Type    Number of triads (ni)            Expected (ei)             (ni-ei)/ei
--------------------------------------------------------------------------------
   1 - 003                  1280                  832.18                    0.54    [пустая триада]  
   2 - 012                     0                  797.22                   -1.00     
   3 - 102                   664                   63.64                    9.43    [реципрокная диада] 
   4 - 021D                    0                   63.64                   -1.00     
   5 - 021U                    0                   63.64                   -1.00     
   6 - 021C                    0                  127.29                   -1.00     
   7 - 111D                    0                   20.32                   -1.00     
   8 - 111U                    0                   20.32                   -1.00     
   9 - 030T                    0                   20.32                   -1.00     
  10 - 030C                    0                    6.77                   -1.00     
  11 - 201                    68                    1.62                   40.91     [запрещенные триады] 
  12 - 120D                    0                    1.62                   -1.00     
  13 - 120U                    0                    1.62                   -1.00     
  14 - 120C                    0                    3.24                   -1.00     
  15 - 210                     0                    0.52                   -1.00     
  16 - 300                    12                    0.01                  869.41     [реципрокная триада] 
--------------------------------------------------------------------------------
 Transitive                   12                   23.58
 Intransitive                 68                  180.09
--------------------------------------------------------------------------------
 Chi-Square: 20167.3828***
 6 cells (37.50%) have expected frequencies less than 5.
 The minimum expected cell frequency is 0.01.
```
Количество присутствующих триад в сети можно сравнить с расчетом их случайного распределения в данной сети (и увидеть, что какие-то типы триад встречаются в сети чаще, чем ожидается).        
   
Также можно посчитать **транзитивность сети (коэффициент кластеризации)** -- вероятность того, что два узла с общим соседом также связаны напрямую. Высокая транзитивность означает, что сеть содержит сообщества или группы узлов, которые тесно связаны внутри.         

# Подгруппы в сети 
## Компоненты 
```
Network - Create partition - Components - Weak / Strong [min 2]
```
Смотрим на получившиеся группы в partitions. **Основной компонент** - самый большой компонент в сети. Экстрагируем: 
```
Operations - Network + Partitions - Extract - Subnetwork induced by the union of selected clusters [select cluster]
```

## Тесно связанные подгруппы в сетях
### Обрезка по узлам и связям 
Обрежьте сеть (line cut) и удалите изолированные узлы (node cut):  
```
[Look at the line values]
Network - Info - Line values [write the number of clusters to which you`d like to split the line values]
[Choose the threshold]
Network - Create new network - Transform - Remove - Lines with value - Lower than [treshold]
[To remove isolates]
Network - Create Partition - Centrality - Degree - All [look at partition, see cluster 0] 
Operations - Network + Partition - Extract - SubNetwork Induced by Union of Selected Clusters [1-*, i.e. don't include cluster 0] 
We get the network without isolates. 
```
Для сети `strike` невозможно сделать, т.к. сеть не взвешенная (сила связей  = 1). 

### Выделение групп по атрибутам узлов         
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

## Выделение подгрупп по разным основаниям    

### по степени узла -- **k-Core**    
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
### по внутренним и внешним связям -- **Подход островов / Islands Approach**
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

### по взаимности связей -- **Клики и полные подграфы в сети**       
Максимально связанная подгруппа в сети, состоящая их 3+ узлов. Клики размера 3 могут быть найдены с помощью процедуры поиска Triadic Census. 

## Выделение сообществ / Community detection       
```
Network - Create Partition - Communities [Louvain Method / VOS Clustering] 
```