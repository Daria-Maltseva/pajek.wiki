# Поиск сообществ в сети 

[Массивы данных для работы](https://github.com/Daria-Maltseva/pajek/blob/master/Seminar%205.zip).       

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
Если вы получили более низкое значение модулярности и/или функции качества VOS, чем указанное, запустите процедуру еще раз с большим количеством перезапусков, например, 100. Обе процедуры обнаружения сообществ работают по принципу оптимизации, поэтому обычно для получения стабильного решения требуется несколько повторений.        
Подробнее информацию (на английском) можно посмотреть [здесь](http://mrvar.fdv.uni-lj.si/pajek/community/CommunityDrawExample.htm). 

## Label propagation 
Основан на идее распространения меток (labels) среди вершин графа. 
```
Network - Create partition - Label Propagation - Standard - Random start / Optimize partition 
```

## Сравнение результатов 
При использовании алгоритмов с несколькими параметрами / разных алгоритмов рекомендуется сравнить полученные разбиения: 
```
Partitions/Info/Cramer's V, Rajski, Adjusted Rand Index
```
Другой вариант - External–Internal Index (E-I Index): вычитает количество связей в кластерах из числа связей между кластерами, разница делится на общее количество связей. Веса связей могут приниматься во внимание. Величина варьируется от -1 до 1 (-1 = все связи лежат внутри кластеров, 1 = все связи между кластерами, 0 = количество связей (или сумма значений сил связей) между кластерами равно количеству связей (сумме значений сил связей) внутри кластеров). Если разбиение хорошо классифицирует вершины в сплоченные группы, линии должны находиться внутри кластеров, а не между кластерами, поэтому индекс E–I должен быть отрицательным и желательно близким к –1.       
```
Operations> Network + Partition> Info> E-I Index [Forget values on lines? - No]
```
В Pajek возможно также находить сообщества по шагам, меняя параметр разрешения (resolution), от 1 по умолчанию и постепенно увеличивая его: 
```
Operations> Network + Partition > Extract> SubNetworks Induced by Each Selected Cluster Separately
Community detection again.. and again
```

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