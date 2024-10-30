# Важные узлы в сети 
## Центральность узлов    

### Расчет метрик центральности    
Pajek предлагает для расчета различные меры центральности. При расчете значения центральности узлов сохраняются в виде векторов (можно сохранять или смотреть через инструмент "лупа").       
```
Network - Create vector - Centrality - Degree - Input \ Output \ All 
Network - Create vector - Centrality - Weighted Degree - Input \ Output \ All [для взвешенных (с разным весом связей) сетей] 
Network - Create vector - Centrality - Closenness
Network - Create vector - Centrality - Betweenness 
Network - Create vector - Hubs-Authorities
...
```

### Распределение центральности узлов по степени  
Можно получить через partition по степени:      
```
Network> Create Partition> Degree> Input / Output / All
```

Для некоторых видов центральности могут понадобиться преобразования сети: 
```
Network> Create New Network>Transform> Edges→ Arcs [если в сети есть ненаправленные связи (edges), мы считаем их как входящие и исходящие арки (arcs)] 
Network> Create New Network>Transform> Remove> Multiple Lines
Network>Create New Network>Transform> Remove> Loops 
```

## Сетевая централизация

Чтобы подсчитать **централизацию по степени**, нам нужно вычислить вариацию значений центральности индивидуальных узлов - то есть использовать **векторы**. При расчете вектора значение централизации сети выводится на экране с отчетом (report).      
    
Например, при расчете:     
```
Create Vector> Centrality> Degree 
[Network - All Degree Centralization]
```
В окне с отчетом получим: 
```
All degree centrality of 1. Strike.net (24)
----------------------------------------------
Network All Degree Centralization = 0.18181818
```` 
Для центральности по Betweenness получим значение: 
```
Network Betweenness Centralization = 0.54751676
```

## Дополнительно 
См. также другие метрики, связанные с метрикой степени центральности (degree): 

* [Распределение по степени узла](https://github.com/Daria-Maltseva/pajek/wiki/rsuh_2#%D1%80%D0%B0%D1%81%D0%BF%D1%80%D0%B5%D0%B4%D0%B5%D0%BB%D0%B5%D0%BD%D0%B8%D0%B5-%D0%BF%D0%BE-%D1%81%D1%82%D0%B5%D0%BF%D0%B5%D0%BD%D0%B8-%D1%83%D0%B7%D0%BB%D0%B0)

* [Ассортативность](https://github.com/Daria-Maltseva/pajek/wiki/rsuh_2#%D0%B0%D1%81%D1%81%D0%BE%D1%80%D1%82%D0%B0%D1%82%D0%B8%D0%B2%D0%BD%D0%BE%D1%81%D1%82%D1%8C)         
