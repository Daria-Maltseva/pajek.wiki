# Важные узлы в сети 
## Центральность узлов    

**Степень центральности**     
Pajek предлагает для расчета различные меры центральности:        
```
Network - Create vector - Centrality - Degree - Input \ Output \ All 
Network - Create vector - Centrality - Weighted Degree - Input \ Output \ All [для взвешенных (с разным весом связей) сетей] 
Network - Create vector - Centrality - Closenness
Network - Create vector - Centrality - Betweenness 
Network - Create vector - Hubs-Authorities
...
```

## Сетевая централизация
Сначала нам нужно получить partition по **степени центральности**:       
```
Network> Create Partition> Degree> All
[or]
Network> Create New Network>Transform> Edges→ Arcs [если в сети есть ненаправленные связи (edges), мы считаем их как входящие и исходящие арки (arcs)] 
Network> Create New Network>Transform> Remove> Multiple Lines
Network>Create New Network>Transform> Remove> Loops 
Network> Create Partition> Degree> All
```

Чтобы получить **централизацию по степени**, нам нужно вычислить вариацию оценок степеней. Для таких расчетов следует использовать **векторы**. Степень централизации сети не сообщается вместе с разделением по степени в виде partition. Мы должны использовать следующее подменю, чтобы получить централизацию по степени на экране с отчетом. Эта команда также сохраняет оценки степени центральности вершин в виде вектора.
```
Create Vector> Centrality> Degree 
[Network - All Degree Centralization]
```

См. также другие метрики, связанные с метрикой степени центральности (degree): 

* [Распределение по степени узла](https://github.com/Daria-Maltseva/pajek/wiki/rsuh_2#%D1%80%D0%B0%D1%81%D0%BF%D1%80%D0%B5%D0%B4%D0%B5%D0%BB%D0%B5%D0%BD%D0%B8%D0%B5-%D0%BF%D0%BE-%D1%81%D1%82%D0%B5%D0%BF%D0%B5%D0%BD%D0%B8-%D1%83%D0%B7%D0%BB%D0%B0)

* [Ассортативность](https://github.com/Daria-Maltseva/pajek/wiki/rsuh_2#%D0%B0%D1%81%D1%81%D0%BE%D1%80%D1%82%D0%B0%D1%82%D0%B8%D0%B2%D0%BD%D0%BE%D1%81%D1%82%D1%8C)         
