# Модели случайных графов в Pajek 

## Классические равномерные модели     
**Модель случайного графа Эрдёша — Реньи | Модель случайного графа Бернулли | Модель Пуассона**

[File](https://raw.githubusercontent.com/pulipulichen/pajek-dataset/master/chapter-13/Blogosphere_undirected.net)     
Простые неориентированные графы Бернулли имеют характерный размер компонента, диаметр, распределение степеней и кластеризацию. Проверка этих характеристик:    
* Components: 
```
Network>Create Partition> Components> Weak (Giant component) 
```
* Average degree: 
```
Network>Info> General (> 1 = Giant component) 
```
* Diameter: 
```
Network>Create New Network> SubNetwork with Paths> Info on Diameter 
```
> = 8, хотя по модели ln (n) /ln(c) = ln(1490)/ln(22.4) = 2.4 
* Degree sequence: 
```
Network>Create Partition> Degree> All
Partition>Count, Min-Max Vector
Partition> Info
```
Распределение смещено вправо, не похоже на распределение Пуассона. 
* Clustering coefficient (Transitivity)
```
Network> Create Vector> Clustering Coefficients> CC1 (= 0.226, хотя по модели Бернулли c/ (n − 1) = 22.4/ (1490 − 1) = 0.015) 
```
Можно сгенерировать случайный граф в соответствии с несколькими классическими моделями случайного графа:    
* Erdös–Rényi graph: 
```
Network> Create Random Network> Total No. of Arcs (только направленный граф) 
```
* Bernoulli random graph: 
```
Network> Create Random Network> Bernoulli/Poisson (направленный, ненаправленный, двумодальной граф)  
```    
Условия распределения степеней можно задавать по-разному:    
```
Network>Create Random Network>Vertices Output Degree
Partition> Make Network> Random Network (использует 1 partition для установки условий графа) 
Partitions>Make Random Network (использует 2 partition для последовательностей input и output degree) 
```

## Модели малого мира    
**Модель Уоттса-Строгаца**

* Clustering coefficient (Transitivity): 
```
Network>Create Vector> Clustering Coefficients> CC1 
```
> = 0.226, хотя ожидаемое значение коэффициента кластеризации для случайного графа: (3r − 3) / (4r − 2) = (33 − 3) / (44 − 2) = .71; степень узла неодинакова, распределение смещено
* Average path length, average distance: 
```
Network> Create Vector> Distribution of Distances∗ (=2,74) 
```
> Отношение средней длины пути к коэффициенту кластеризации составляет 2,74/0,226 = 12,12.
* Построение модели малого мира: 
```
Network>Create Random Network> Small World (по модели Уоттса-Строгаца) 
```

## Модели предпочтительного присоединения    
-- **Модель Барабаши и Альберт**   
-- **Модель Прайса** 

* Degree distribution: 
```
Network> Create Vector> Centrality>Degree> All 
Tools> R> Send to R> Current Vector
R: File> Open script
R: Edit> Run all
```
* Генерация модели предпочтительного присоединения в Pajek:  
1. (ненаправленная) Барабаши и Альберт: 
```
Network> Create Random Network> Scale Free 
```
2. (направленная) Прайса: 
```
Network>Create Random Network> Scale Free> Directed
```
3. (направленная) Расширенная модель: 
```
Network> Create Random Network> Extended Model (сочетает добавление вершин и линий с переподключением)
```      
Проследить, чтобы не было выбрано:      
```
Network>Create Random Network> Scale Free> Adding> Free (и хвост, и голова новых дуг будут выбраны случайным образом, а вершины могут остаться изолированными в результирующем случайном графе) 
```
Удалить множественные связи: 
```
Network> Create New Network> Transform> Remove> Multiple Lines 
```

