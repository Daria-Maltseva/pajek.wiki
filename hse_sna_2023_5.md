# Расчет базовых статистик: важные узлы и подгруппы
## Важные узлы в сети       
**Степень центральности**     
В семинаре 2 мы уже рассчитывали центральность. В Pajek есть различные меры центральности:        
```
Network - Create vector - Centrality - Degree - Input \ Output \ All 
Network - Create vector - Centrality - Weighted Degree - Input \ Output \ All [для взвешенных (с разным весом связей) сетей] 
Network - Create vector - Centrality - Closenness
Network - Create vector - Centrality - Betweenness 
...
```