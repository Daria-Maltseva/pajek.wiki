# Поиск сообществ в сети 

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

## VOS Clustering 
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

## Сравнение результатов 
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

## Задание 
Разделитесь на группы и возьмите назначенную сеть.    
1. Осуществите поиск сообществ Лувена и VOS с параметром разрешения 1. 
2. Вычислите, насколько хорошо полученные сообщества делят сеть на сплоченные подгруппы (индекс E-I). 
3. Сравнить разбиения, полученные методами Лувена и VOS с помощью различных индексов (Крамера, Райского, скорректированного Ранда). 
4. * Повторите с параметром разрешения один раз больше (и один раз меньше) 1.   


# Сетевая кластеризация и блокмоделинг 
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