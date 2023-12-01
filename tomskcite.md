# Цитирования между работами. Поиск основного пути
### Чистка сети 
Чистим сеть от анонимных авторов и некоторых других технических слов. Найдите ненужные вам ключевые слова:
```
‘‘[ANON’’,
‘‘WORLD_’’, OK 
‘‘INSTITUT_’’, OK
‘‘U_S’’, OK
‘‘*US’’, OK
‘‘WHO_’’, OK
‘‘*WHO’’, OK
‘‘WHO(’’. 
‘‘AMERICAN_’’, OK 
‘‘DEPARTME_’’, OK 
‘‘*DEP’’, OK 
‘‘NATIONAL_’’, OK 
‘‘UNITED_’’, ‘‘CENTERS_’’, OK 
‘‘INTERNAT_’’, OK 
‘‘EUROPEAN_’’.OK 
‘‘ANONYM’’
```
Затем убираем каждое выражение: 
```
Create Partition - Mathcing regular expression - ^[ANON
Binaraze partition
Extract Network + Partition 
```
## Boundary network - Ограниченная сеть 
Для преодоления проблемы определения границы сети (Boundary problem), т.к. многие публикации не цитируются или цитируются 1-2 раза создается ограниченная сеть CiteB:
```
Partition – Indegree (степень входящей центральности) 
Choose Treshhold = 2 (выбираем сами на основе распределения Indegree) 
Vector - Indegree
Vector - Make Partition - by intervals
(or: Partition - Binarize Partition - [3-*])
```
Далее выбираем: 
```
Partition DC
Partition of Indegree
Partitions – Max
```
Info on network

## Построение ацикличной сети   
Для дальнейшего анализа сеть цитирования должна быть ацикличной – не иметь нетривиальных сильных компонентов. Для их выявления используйте команды:
```
Net/Components/Strong [2] (компоненты минимум из 2 узлов) 
Operations/Extract from Network/Partition [1-*]
Operations/Transform/Remove Lines/Between Clusters
```
Чтобы кластеры располагались в порядке убывания, делаем следующее:
```
Partition - Canonical Partition - With Decreasing Frequences 
```
Чтобы преобразовать сеть в ациклическую сеть с помощью функции preprint transformation, используйте команду:
```
Network/Acyclic Network/Transform/Preprint Transformation
```
В новой сети будет больше узлов и связей (на то количество узлов, которые нашли через strong components). 

## Расчет весов SPC 
(SPC weights and search path count) 
В сети все связи равны 1. Нужно рассчитать новые веса для связей на основе важности прохождения через них информации (цитирования):  
```
Acyclic Network – Create Weighted Network + Vector 
```
## Поиск основного пути 
### Обычный поиск 
Есть разные алгоритмы расчета, чаще всего мы используем Main path или Key Routes:  
```
Acyclic Network – Create (Sub)Network – Main Paths – Global search – Standard / Key-Route 
```
### Поиск через нужные узлы 
Есть также вариант, когда мы смотрим на то, как работы конкретных авторов интегрированы в основной путь (путь через "seeds"): 
Выберите работы, через которые должен пройти основной путь, создайте с ними разделение (Partition):
```
Partition - Constant Partition [0]
Info - Vertex label -> Vertex Number (найдите номера выбранных вами работ)
Идем в Constant Partition - View \ Edit mode - Меняем 0 на 1      
Partition - Make Cluster   
```
Дальше используем алгоритм: 
```  
Network - Acyclic network - Create Subnetwork - Main path - Global search - Through vertices in cluster 
```        
### Использование Probabilistic flow
Еще один вариант поиска основных путей (обычно очень поход на результаты Main path) 
```
Network - Acyclic - Created Weighted Network + Vector - Probabilistic Flow Info (+100)`
```
См. пример [здесь](https://github.com/Daria-Maltseva/pajek/wiki/sem6). 