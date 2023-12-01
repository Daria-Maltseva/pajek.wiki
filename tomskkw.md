# Сети соприсутствия ключевых слов 
Выбираем сеть и чистим / упрощаем **WKr**: 
```
Create New Network - Transform - Line values - Set all line values to 1
```
## Обычная сеть KK: 
```
WKr: Транспонируем, выбираем как 1-ю сеть
WKr: Выбираем как 2-ю
Networks - Multiply
```
Получаем сеть **KK**, трансформируем: 
```
Arcs to Edges, Bidirected only, MIN 
Get loops (смотрим - это количество раз, когда ключевое слово встречается во всех работах)
Remove loops
```
Дальше анализируем сеть известными методами сетевого анализа, например, используем line cut: 
```
Network - Info - Line values
Remove lines with values lower then (some threshold)
Network - Create partition - Degree 
Operations - Network + Partition - Extract subnetwork - Induced by the union of selected clusters
``` 
## Нормализованная сеть
### Стандартный фракционный подход 

Откройте сеть **WKr**, и запустите для нее нормализацию через macro norm2.mcr (для этого нужно посмотреть кол-во узлов в первом моде). Затем транспонируем полученную сеть и перемножаем сети: 
```
Normalized network - Transpose 2-mode 
Выбираем: 
Transposed Normalized - как 1-ю
Normalized - как 2-ю
```
Получаем сеть **KKnorm**. 

### Нормализованная сеть по Ньюману (строгое условие) 
* Выбираем **WKr** и нормализуем через norm2.mcr, транспонируем      
* Выбираем **WKr** и нормализуем через norm2p.mcr    

Дальше выбираем сети и перемножаем: 
```
Transposed Normalized - выбираем как 1-ю
Newman Normalized - выбираем как 2-ю
Networks - Multiply
```
Получаем сеть **KKnorm'**, упрощаем: 
```
Get Loops
Arcs to Edges - Bidirected - SUM
```

См. пример [здесь](https://github.com/Daria-Maltseva/pajek/wiki/sem7). 

### Выделение ключевых слов для групп: 
[авторов](https://github.com/bavla/SocNet/wiki/CoauthKeys)    
[журналов](https://github.com/bavla/SocNet/wiki/KeywordsJournals)     

Сначала стандартно через перемножение строим извлекаемые сети **AK** и **JK**. Потом выбираем узел или группу, на которую хотим посмотреть, и выбираем ключевые слова, которые с ними встречаются (последовательность действий - в файле выше). 
``` 