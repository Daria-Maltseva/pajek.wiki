# Поиск сообществ в сети 
Нахождение сообществ в сети (community detection) – нахождение в социальной сети естественно образовавшихся сообществ. Размеры и количество сообществ могут варьироваться в зависимости от структуры социальной сети.      
В Pajek поддерживается несколько вариантов поиска сообществ: 
## Louvain community detection algorithm
```
Network - Create Partition - Communities - Louvain Method 
```

## VOS Clustering 
```
Network - Create Partition - Communities - VOS Clustering 
```
Подробнее информацию (на английском) можно посмотреть [здесь](http://mrvar.fdv.uni-lj.si/pajek/community/CommunityDrawExample.htm). 

## Label propagation 
Основан на идее распространения меток (labels) среди вершин графа. 
```
Network - Create partition - Label Propagation - Standard - Random start / Optimize partition 
```

При использовании алгоритмов с несколькими параметрами / разных алгоритмов рекомендуется сравнить полученные разбиения: 
```
Partitions/Info/Cramer's V, Rajski, Adjusted Rand Index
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