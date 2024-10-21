# Расчет базовых статистик: важные узлы и подгруппы
## Важные узлы в сети       
**Степень центральности**     
В Pajek есть различные меры центральности:        
```
Network - Create vector - Centrality - Degree - Input \ Output \ All 
Network - Create vector - Centrality - Weighted Degree - Input \ Output \ All [для взвешенных (с разным весом связей) сетей] 
Network - Create vector - Centrality - Closenness
Network - Create vector - Centrality - Betweenness 
...
```

## Глобальные сетевые характеристики, основанные на центральности 

### Сетевая централизация
Сначала нам нужно получить **степень центральности**:       
```
Network> Create Partition> Degree> All
[or]
Network> Create New Network>Transform> Edges→ Arcs [if the network contain edges, you count the edges as incoming and outgoing arcs] 
Network> Create New Network>Transform> Remove> Multiple Lines
Network>Create New Network>Transform> Remove> Loops 
Network> Create Partition> Degree> All
```

Чтобы получить **централизацию по степени**, нам нужно вычислить вариацию оценок степеней. Для таких расчетов следует использовать **векторы**. Степень централизации сети не сообщается вместе с разделением по степени в виде partition. Мы должны использовать следующее подменю, чтобы получить централизацию по степени на экране с отчетом. Эта команда также сохраняет оценки степени центральности вершин в виде вектора.
```
Create Vector> Centrality> Degree 
[Network - All Degree Centralization]
```

### Распределение по степени узла
```
Network - Create partition - Centrality - Degree - All | Indegree | Outdegree
```
Вы также можете аналогичным образом составить вектор и нарисовать его распределение в R.

### Ассортативность           
Ассортативность по степени (количеству связей, degree) - это феномен в социальных сетях, согласно которому узлы с высокой степенью связей связаны с узлами с высокой степенью связей, тогда как узлы с низкой степенью связаны с узлами с низкой степенью связей (похоже на гомофилию - "Рыбак рыбака видит издалека", но для числовых (не категориальных, как при гомофилии) переменных). Можно сравнивать соответствие значений для "отправителя" и "получателя".
```
Network - Info - Degree Assortativity - Input/Output-Input/Output [для направленных сетей; для ненаправленных подходит любой вариант]
```
Возвращает коэффициент ассортативности - корреляцию Пирсона между числовыми значениями узлов (их степенями). Максимальное значение = 1, минимальное = -1 (дисассортативность).
