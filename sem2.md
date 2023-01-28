# Seminar 2. Basic network statistics

Для удобства, продолжим работать с уже знакомыми нам сетевыми объектами:  
[Мировая торговля различными изделиями из металла, 1994](http://vlado.fmf.uni-lj.si/pub/networks/data/esna/metalwt.htm)        
[Неформальное общение на лесопилке во время забастовки](http://vlado.fmf.uni-lj.si/pub/networks/data/esna/strike.htm)      

### Сетевая статистика   
**Размер сети**     
```
Network - Info - General 
```
(или используем кнопку I рядом с окошком Networks)  
(!) Если вы потеряли окошко с отчетом (Report), откройте его через (да, иногда его приходится открывать таким образом): 
```
Info - Child Windows - Report Windows - Show 
```
Пример информации о сети: 
```
==============================================================================
1. Strike.net (24)
==============================================================================
Number of vertices (n): 24
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                     0             38
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------
Density1 [loops allowed]    = 0.13194444
Density2 [no loops allowed] = 0.13768116
Average Degree = 3.16666667
```
Получаем:      
* размер сети (количество узлов)    
* количество направленных и ненаправленных связей, петлей и множественных связей        
* плотность сети (с петлями и без)    
* среднее значение количества связей (average degree) 

**Distances**     
We can count:
* geodesic, or distance (shortest path between 2 vertices) between the vertcies in the network (Distribution of Distances),     
* average distance,     
* graph diameter (marked as "The most distant vertices are ... Distance is"    

```
Network - Create Vector - Distribution of Distances* [звездочка означает, что выполнение требует вычислительных мощностей и лучше использовать для небольших сетей]
```
Для сети `strike.paj`: 
```
Distribution of Distances
==============================================================================
 Number of unreachable pairs: 0
 Average distance among reachable pairs: 2.99275
 The most distant vertices: Frank (1) and Russ (20). Distance is 6.
```
Для сети `trade.paj`: 
```
  Distribution of Distances
==============================================================================
 Number of unreachable pairs: 2574
 Average distance among reachable pairs: 2.93833
 The most distant vertices: Turkey (76) and Czech Rep. (17). Distance is 12.
```

**Сила связей**       
Для сети `trade.paj` 
```
Network - Info - Line values [выбираем количество кластеров, на которые распределяем веса связей]
```
Пример выдачи: 
```
2. Imports_manufactures (80)
==============================================================================
Lowest value of line:             144.00000000
Highest value of line:        3059235.00000000

         Line Values                                   Frequency       Freq%      CumFreq  CumFreq%
---------------------------------------------------------------------------------------------------
 (                       ...              144.0000]            1      0.1000            1    0.1000
 (              144.0000 ...          1019841.0000]          991     99.1000          992   99.2000
 (          1019841.0000 ...          2039538.0000]            6      0.6000          998   99.8000
 (          2039538.0000 ...          3059235.0000]            2      0.2000         1000  100.0000
---------------------------------------------------------------------------------------------------
  Total                                                     1000    100.0000
```
* **Дихотомизация сети по силе связи**     
Для дихотомизации сеть должна иметь разную силу связей, поэтому используем сеть `trade.paj` (в R мы также дихотомизировали сети мировой торговли). 
Выше мы уже рассмотрели, как можно удалить в сети связи ниже определенного порогового значения (и соответствующие им узлы); в таком случае у нас удаляются связи ниже определенного значения, но у оставшихся связей присутствует вариация в силе связи. При дихотомизации такой вариации нет - связи делятся на две группы - 1 (которые не входят в новую сеть) и 2 (которые входят). Чтобы определить группу 1, нужно задать условие - при каком пороговом значении показатели силы связи делятся на две группы. 
```
Network - Create New Network - Transform - Line values - Recode [в открывающемся окошке указать пороговое значение]
[проверим]
Network - Info - Line Values [видим разделение на 1 и 2] 
[Этого уже может быть достаточно для наших целей, но также можно и сократить сеть.]  
[удалим связи, относящиеся к группе 1]
Network - Create new network - Transform - Remove - Lines with value - Lower than [2] [указываем значение, которое НЕ входит в нужный промежуток]
[удалим узлы, относящиеся к связям, вошедшим в группу 1]
Network - Create Partition - Centrality - Degree - All [смотрим на partition, видим кластер 0] 
Operations - Network + Partition - Extract - SubNetwork Induced by Union of Selected Clusters [1-*, т.е. не включаем кластер 0] 
[получаем подсеть без изолянтов - остались только узлы, связанные силой связи 2; можем перекодировать] 
Network - Create New Network - Transform - Line values - Set all line values to 1
```

**Node's degree**
* Average degree 
Is shown in the table of info about network by 
```
Info - Child Windows - Report Windows - Show 
```
* Degree distribution 
```
Network - Create partition - Centrality - Degree - All | Indegree | Outdegree
```
You can also make a vector in the similar way and draw its distribution in R. 

** Network Centralization**   
To get degree centrality: 
```
Network> Create Partition> Degree> All
or 
Network> Create New Network>Transform> Edges→Arcs [if the network contain edges, you count the edges as incoming and outgoing arcs] 
Network> Create New Network>Transform> Remove> Multiple Lines
Network>Create New Network>Transform> Remove> Loops 
Network> Create Partition> Degree> All
```
To get degree centralization - calculate the variation of degree scores. For such calculations, vectors should be used. Degree centralization of a network is not reported together with the degree partition. We must use the following submenu to obtain degree centralization in the Report screen (Network All Degree Centralization). This command stores degree centrality scores of vertices as a vector.    
```
Create Vector> Centrality> Degree 
```

**Степень узла и ассортативность**       

Ассортативность по степени (количеству связей, degree) - это феномен в социальных сетях, согласно которому узлы с высокой степенью связей связаны с узлами с высокой степенью связей, тогда как узлы с низкой степенью связаны с узлами с низкой степенью связей (похоже на гомофилию - "Рыбак рыбака видит издалека", но для числовых (не категориальных, как при гомофилии) переменных). Можно сравнивать соответствие значений для "отправителя" и "получателя".
```
Network - Info - Degree Assortativity - Input/Output-Input/Output [для направленных сетей; для ненаправленных подходит любой вариант]
```
Возвращает коэффициент ассортативности - корреляцию Пирсона между числовыми значениями узлов (их степенями). Максимальное значение = 1, минимальное = -1 (дисассортативность). 


**Network transitivity and Triadic census **        
Напомним, какие типы (диад и) триад существуют (Triadic Census):        
![image](https://user-images.githubusercontent.com/40298662/203658453-54c62628-ecba-4fef-b2d0-a321b54ca8a7.png)         
Посчитать количество диад и триад в сети, определить их реципрокность, найти транзитивные триады:         
```
Network - Info - Triadic Census - [Report with models?] - Yes / No 
```
Пример выдачи [Yes]: 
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
Пример выдачи [No]: 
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

Transitivity is a clustering coefficient: 
```
Network - Create Vector - Clustering - Coefficients - CC1
```

### Network transformation 

- переведите взаимные связи из направленных в ненаправленные 
```
Network - Create New Network - Transform - Arcs->Edges - Bidirected Only [только взаимно направленные]    
```
Для сети `strike` этот пункт невыполним, т.к. сеть является ненаправленной (имеет только edges, видно из файла). С ней можно сделать обратную процедуру: 
```
Network - Create New Network - Transform - Edges->Arcs    
```