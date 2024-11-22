# Семинар 4. Влияние и центральность: основные акторы 

На этом семинаре вы узнаете о расчете метрик, позволяющих выделять самые важные узлы в сети, в программе Pajek:
* Метрики центральности узлов 
* Метрики централизации сети 

Сетевые файлы для работы:  
[Мировая торговля различными изделиями из металла, 1994](http://vlado.fmf.uni-lj.si/pub/networks/data/esna/metalwt.htm) или [здесь](https://raw.githubusercontent.com/Daria-Maltseva/pajek/refs/heads/master/world_trade.paj)       
[Неформальное общение на лесопилке во время забастовки](http://vlado.fmf.uni-lj.si/pub/networks/data/esna/strike.htm) или [здесь](https://raw.githubusercontent.com/Daria-Maltseva/pajek/refs/heads/master/strike.paj)       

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
Посчитаем разные типы центральностей для наших сетей.    
Для сети `strike.net` степень центральности узла (degree) мы уже считали. Давайте посчитаем closenness, посмотрим на распределения и сделаем визуализации с учетом информации в векторах. 
```
Network - Create vector - Centrality - Closenness - All
Tools - Excel - Send to Excel - Current vector
```
![image](https://github.com/user-attachments/assets/7f2cdd65-3a47-4e44-96ab-52f6eae74f8d)

Визуализация
```
Draw - Network + First Partition + First Vector
Options - Mark vertices using vector values
```
![image](https://github.com/user-attachments/assets/23122c7a-4484-4a5a-8651-e6fbc8498f65)

Сеть `world_trade.net` является взвешенной (имеет разные веса связей), поэтому в ней интересно посчитать обычную degree и weighted degree (чтобы, например, потом сравнить топ стран по количеству контактов и абсолютным значениям по торговле с ними). Учтем также, что эта сеть - направленная, и посмотрим на исходящие от стран связи. 
```
Network - Create vector - Centrality - Degree - Output 
[Кнопка Info Vector - Вводим "+15", чтобы вывести значения по 15-то юнитам]. 
Network - Create vector - Centrality - Weighted Degree - Output
[Кнопка Info Vector - Вводим "+15", чтобы вывести значения по 15-то юнитам]. 
```
Объединяем в одну таблицу (в TextPad - Сonfigure - Block Select Mode или просто в Excel): 
```
      Rank    Vertex       Value   Id			Vertex           Value   Id
----------------------------------------		------------------------------
         1        26     77.0000   Germany		    78   10795275.0000   United States
         2        78     72.0000   United States	    26   10699134.0000   Germany
         3        38     72.0000   Italy		    39    6460036.0000   Japan
         4        77     63.0000   United Kingdom	    38    4759721.0000   Italy
         5        13     57.0000   China		    24    4138173.0000   France Mon.
         6        39     57.0000   Japan		    13    4128805.0000   China
         7        24     56.0000   France Mon.		    77    3536086.0000   United Kingdom
         8        50     46.0000   Netherlands		    50    2174286.0000   Netherlands
         9         7     45.0000   Belgium /Lux.	    11    2125031.0000   Canada
        10        71     40.0000   Sweden		    72    1950462.0000   Switzerland
        11        72     35.0000   Switzerland		     4    1868332.0000   Austria
        12        69     35.0000   Spain		    41    1747328.0000   Korea. Rep. Of
        13         4     33.0000   Austria		     7    1629959.0000   Belgium /Lux.
        14        31     30.0000   Hong Kong		    71    1580222.0000   Sweden
        15        41     28.0000   Korea. Rep. Of	    48    1039092.0000   Mexico
----------------------------------------		------------------------------
Sum (all values):      1000.0000			         65761594.0000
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

## Централизация сети 

Чтобы подсчитать **централизацию сети**, нам нужно вычислить вариацию значений центральности индивидуальных узлов - то есть использовать **векторы**. При расчете вектора значение централизации сети выводится на экране с отчетом (report).      
    
Например, при расчете центральности по степени:     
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

# Практика 
Для [сети связей между аэропортами](http://vlado.fmf.uni-lj.si/pub/networks/data/mix/USAir97.net) (или файл [здесь](https://raw.githubusercontent.com/Daria-Maltseva/pajek/refs/heads/master/USAir97.net)) посчитайте центральность 1) по степени узла 2) по близости и 3) по посредничеству. Укажите: 
1. Индекс централизации в сети (на основе ц. по степени)
2. Наибольшее значение центральности по близости 
3. Название узла с наибольшим значением ц. по посредничеству 