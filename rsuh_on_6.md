# Поиск подгрупп в сети
В этой теме мы рассматриваем три подгруппы тем: 
* Выделение компонентов - максимальная (слабо) связанных подсетей в сети -- где все узлы являются достижимыми.    
* Поиск сплоченных подгрупп (методом отсечения и по разным основаниям)     
* Поиск сообществ в сети 

# Компоненты 
Граф является связным, если существует путь между каждой парой узлов в графе (то есть если все узлы в сети являются достижимыми). Подгруппы в сети, где все узлы достижимы, называются **компонентами**. В зависимости от того, соединены ли вершины через путь (path) или полу-путь (semi-path) (то есть, передвигаемся ли мы между узлами с учетом направлений в сети или без учета), мы различаем два типа компонентов:  
* Слабая компонента - это максимальная (слабо) связная подсеть. = > Weakly connected components 
* Сильная компонента - это максимальная сильно связанная подсеть = > Strongly connected components       

Поиск компонентов в Pajek:     
```
Network - Create partition - Components - Weak / Strong [min 2]
```
Смотрим на получившиеся группы в partitions. **Основной компонент** - самый большой компонент в сети. Экстрагируем: 
```
Operations - Network + Partitions - Extract - Subnetwork induced by the union of selected clusters [select cluster]
```

# Сплоченные подгруппы в сетях
Сплоченные подгруппы — это подмножества акторов, между которыми существуют относительно сильные, прямые, интенсивные, частые или положительные связи. Мы можем получить их разными способами: 

## Метод отсечения 
### Обрезка по узлам и связям 
Стандартный подход к поиску интересных групп в сети основан на свойствах/весах — их можно измерить или вычислить на основе структуры сети.     
Обычно получается множество небольших компонентов. Часто мы рассматриваем только компоненты размера не менее k и не более K. Компоненты размера меньше k отбрасываются как «неинтересные»; а компоненты размера больше K снова обрезаются на каком-то более высоком уровне.      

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
Мы можем также выделять группы по определенным (интересующим нас) атрибутам.       
  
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

## Выделение сплоченных подгрупп по разным основаниям   
В лекции мы рассмотрели следующие основания:  
* (1) Реципрокность (у всех в группе есть связи (ребра) друг с другом) - клики 
* (2) Близость (близость или доступность членов группы за небольшое количество шагов -- но не обязательно смежность) - n-клика, n-club, n-clan 
* (3) Частота связей (высокая частота связей внутри группы) - k-plex, k-core 
* (4) В сравнении со связями за пределами группы (более высокая частота связей между членами группы по сравнению с не-членами) - LS sets, Islands approach 

### (1) Взаимность связей: выделение групп по реципрокности - **Клики и полные подграфы в сети**       
Клики - максимально связанная подгруппа в сети, состоящая их 3+ узлов.        
Клики размера 3 могут быть найдены с помощью процедуры поиска Triadic Census.          

### (3) Частота связей: выделение групп по степени узла - **k-Core**    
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
### (4) Разделение по внутренним и внешним связям - Подход островов / Islands Approach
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

Тема выделения сплоченных подгрупп продолжается в теме поиска сообществ (Community detection) и блокмоделинга (blockmodeling).   

## Поиск сообществ в сети 

[Массивы данных для работы](https://github.com/Daria-Maltseva/pajek/blob/master/Seminar%205.zip)       

Нахождение сообществ в сети (community detection) – нахождение в социальной сети естественно образовавшихся сообществ. Размеры и количество сообществ могут варьироваться в зависимости от структуры социальной сети.      
В Pajek поддерживается несколько вариантов поиска сообществ: 
## Louvain community detection algorithm
```
Network - Create Partition - Communities - Louvain Method
-> Multi-Level Coarsening + Single Refinement [быстрее, используем для очень больших сетей] 
-> Multi-Level Coarsening + Multi-Level Refinement [более стабильные результаты] 
Resolution parameter: чем больше, тем больше сообществ получаем (но меньшего размера) [по дефолту = 1]    
```

### VOS Clustering 
```
Network - Create Partition - Communities - VOS Clustering 
-> Multi-Level Coarsening + Single Refinement [быстрее, используем для очень больших сетей] 
-> Multi-Level Coarsening + Multi-Level Refinement [более стабильные результаты] 
```
Обратите внимание: модулярность можно использовать для сравнений разделений, полученных только с применением одного и того же параметра разрешения.  Также значения модулярности и функции качества VOS нельзя сравнивать напрямую.     
Если вы получили низкое значение модулярности и/или функции качества VOS, запустите процедуру еще раз с большим количеством перезапусков, например, 100. Обе процедуры обнаружения сообществ работают по принципу оптимизации, поэтому обычно для получения стабильного решения требуется несколько повторений.        
Подробнее информацию (на английском) можно посмотреть [здесь](http://mrvar.fdv.uni-lj.si/pajek/community/CommunityDrawExample.htm). 

## Label propagation 
Основан на идее распространения меток (labels) среди вершин графа. 
```
Network - Create partition - Label Propagation - Standard - Random start / Optimize partition 
```

### Практика 
Поработаем с набором данных Sampson's Monastery Data (в папке по семинару).     
Данные получены из этнографического исследования структуры сообщества в монастыре Новой Англии, проведенного Сэмюэлем Ф. Сэмпсоном. Исследование описывает несколько социальных отношений среди группы мужчин (послушников), которые готовились присоединиться к монашескому ордену. См. [подробнее](https://networkdata.ics.uci.edu/netdata/html/sampson.html).     
 
* Louvain community detection algorithm 
```
 Final partition after additional refinement
==============================================================================
 Number of Clusters: 3
 Modularity: 0.442594

 Maximum Number of Iterations in each Restart reached:   2
 Maximum Number of Levels in each Iteration reached:     3
 Maximum Number of Repetitions in each Level reached:    3
```
![image](https://github.com/user-attachments/assets/d24cc750-217c-44b8-a2d1-7ec1ae9fec8c)

Попробуем изменить параметр разрешения на 2 - получаем 5 кластеров.       
![image](https://github.com/user-attachments/assets/a2d2a597-31ab-42fa-b6bb-f5c0b0a89d5f)

* VOS Clustering         
```
 Final partition after additional refinement
==============================================================================
 Number of Clusters: 3
 VOS Quality: 0.5153549556

 Maximum Number of Iterations in each Restart reached:   1
 Maximum Number of Levels in each Iteration reached:     3
 Maximum Number of Repetitions in each Level reached:    5
```

* Label propagation 
```
Label Propagation in N1
==============================================================================
 Working...
 Maximum number of iterations: 100
 ...
 Number of Clusters: 3
 E-I Index:               -0.6098
 Modularity:               0.4114
 VOS Quality;              0.4820

 Time spent:  0:00:00
```

![image](https://github.com/user-attachments/assets/c7802606-61f2-4e92-8ead-b6c444c6af53)

### Сравнение результатов 
**Меры качества разделения сети на сообщества**          

* External–Internal Index (E-I Index): вычитает количество связей в кластерах из числа связей между кластерами, разница делится на общее количество связей. Веса связей могут приниматься во внимание. Величина варьируется от -1 до 1 (-1 = все связи лежат внутри кластеров, 1 = все связи между кластерами, 0 = количество связей (или сумма значений сил связей) между кластерами равно количеству связей (сумме значений сил связей) внутри кластеров). Если разбиение хорошо классифицирует вершины в сплоченные группы, линии должны находиться внутри кластеров, а не между кластерами, поэтому индекс E–I должен быть отрицательным и желательно близким к –1.       
```
Operations> Network + Partition> Info> E-I Index [Forget values on lines? - No]
```

Для метода Louvain получаем хорошее разбиение на кластеры: 
```
Weighted E-I Index of Network N1 according to Partition C1
==============================================================================
 Working...
 Weighted E-I Index: -0.609756
```
* Коэффициент Крамера, индекс Райски и скорректированный индекс Рэнда (Cramer, Rajski, Adjusted Rand Index) для сравнения двух разбиений при использовании алгоритмов с несколькими параметрами / разных алгоритмов. Разбиения с номинальными значениями представлены как таблицы сопряженности. Если два разбиения абсолютно одинаковы, все три показателя возвращают один и тот же результат — два разделения равны (коэффициенты равны 1). Но если одно разделение является частью другого (один или несколько кластеров разделены на более мелкие группы), коэффициент Крамера будет иметь значение 1, в то время как другие индексы распознают разницу (одно разделение является уточнением другого).      
```
Partitions/Info/Cramer's V, Rajski, Adjusted Rand Index
```

В Pajek возможно также находить сообщества по шагам, меняя параметр разрешения (resolution), от 1 по умолчанию и постепенно увеличивая его: 
```
Operations> Network + Partition > Extract> SubNetworks Induced by Each Selected Cluster Separately
Community detection -- again.. and again
```

### Практика    
Сравним два разделения по Louvain community detection algorithm (с 3 кластерами и 5 кластерами): 
```
ramer's V, Rajski, Adjusted Rand Index
==============================================================================
Rows:    1. Multi-Level Louvain Communities in N1 (18, Res=1.000000, Q=0.442594, NC=3)
Columns: 5. Multi-Level Louvain Communities in N1 (18, Res=2.000000, Q=0.118382, NC=5)

Crosstabs

          |         1         2         3         4         5|      Total
-------------------------------------------------------------------------
         1|         3         4         0         0         0|          7
         2|         0         0         3         0         1|          4
         3|         0         0         0         4         3|          7
-------------------------------------------------------------------------
     Total|         3         4         3         4         4|         18


Warning: 15 cells (100.00%) have expected frequencies less than 5!
         The minimum expected cell frequency is 0.67!
---------------------------------------------------------------------
Chi-Square: 30.69642857
Cramer's V: 0.92340596
--------------------------------
Rajski(C1 <-> C2): 0.54718434
Rajski(C1 -> C2): 0.58992135
Rajski(C1 <- C2): 0.88308294
--------------------------------
Adjusted Rand Index: 0.47314050
--------------------------------
```

### Задание 
Возьмите сеть из приложенного архива, с которой мы не работали. 
1. Осуществите поиск сообществ Лувена и VOS с параметром разрешения 1. 
2. Вычислите, насколько хорошо полученные сообщества делят сеть на сплоченные подгруппы (индекс E-I). 
3. Сравнить разбиения, полученные методами Лувена и VOS с помощью различных индексов (Крамера, Райского, скорректированного Ранда). 
4. * Повторите с параметром разрешения один раз больше (и один раз меньше) 1.   

## Сетевая кластеризация и блокмоделинг 
Блокмоделинг нацелен на выделение кластеров узлов в сети на основании их сходства по структурным характеристикам и определении отношений между 
полученными кластерами – «группировку узлов в кластеры и определение отношений между кластерами» (Wasserman & Faust, 1994). Это позволяет определять сплоченность, структуру и ранги групп в сетях.     
В Pajek реализовано два варианта блокмоделинга: непрямой и прямой подходы.    

Наборы данных, которые мы будем использовать:       
[World trade in miscellaneous manufactures of metal, 1994](http://vlado.fmf.uni-lj.si/pub/networks/data/esna/metalwt.htm)         
[Informal communication within a sawmill on strike](http://vlado.fmf.uni-lj.si/pub/networks/data/esna/strike.htm)         
[Student government discussion network](http://vlado.fmf.uni-lj.si/pub/networks/data/esna/student.htm)           

Материалы: 
* [Матрицы и перестановка узлов](https://github.com/Daria-Maltseva/pajek/wiki/Matrices_Perm_rus)     
* [Непрямой подход: Роли и позиции — эквивалентность](https://github.com/Daria-Maltseva/pajek/wiki/Equivalence_rus)     
* [Прямой подход: Блокмоделинг на основе структурной и регулярной эквивалентности](https://github.com/Daria-Maltseva/pajek/wiki/Blockmodeling_rus)     
