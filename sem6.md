  * [[Seminar 7. Acyclic networks and Main path|sem6]]
  * [[Seminar 7. Co-occurrence networks|sem7]]

# Seminar 6. Acyclic networks and Main path
На этом и следующем семинарах мы познакомимся с анализом библиографических сетей в Pajek.   
### Библиографическая сеть 
Для начала посмотрим на сеть, которую мы рассматривали на лекции, созданную на основе следующих работ (откройте и посмотрите эти работы):     
* Books [Generalized Blockmodeling](https://www.cambridge.org/tw/academic/subjects/sociology/sociology-general-interest/generalized-blockmodeling)      
* Article [Clustering with relational constraint](https://link.springer.com/article/10.1007/BF02293706)     
* Article [Partitioning signed social networks](https://www.sciencedirect.com/science/article/abs/pii/S0378873308000397)     
* Article [The Strength of Weak Ties](https://www.journals.uchicago.edu/doi/abs/10.1086/225469)       

На основе этой информации мы создали следующие файлы для работы в Pajek:      
* [Pajek project file](http://vlado.fmf.uni-lj.si/pub/vis/EUSN/bib.paj)     
* [Pajek ini file](http://vlado.fmf.uni-lj.si/pub/vis/EUSN/bib.ini)     
Посмотрите эти файлы в TextPad, а потом откройте в Pajek и попробуйте визуализировать так, как это было на лекции.  


### Сеть цитирований между работами 
Здесь мы уже не можем обойтись "игрушечной" сетью, поскольку для применения алгоритма SPC нужна достаточно большая сеть (чтобы был результат), поэтому будем использовать данные одного из наших проектов:
`Maltseva D., Batagelj V. Social network analysis as a field of invasions: bibliographic approach to study SNA development // Scientometrics. 2019. Vol. 121. No. 2. P. 1085-1128. [DOI](https://link.springer.com/article/10.1007/s11192-019-03193-x)`   
* [CiteNet](https://github.com/Daria-Maltseva/pajek/blob/master/CiteB.rar)    

#### Шаг 1. Открываем сеть.       
Это уже ограниченная по количеству узлов сеть **Boundary network - CiteB**. В начале посмотрим на основную информацию по ней:        
```
==============================================================================
9. CiteB (222086)
==============================================================================
Number of vertices (n): 222086
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines               1521434              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------
Density1 [loops allowed]    = 0.00003085
Density2 [no loops allowed] = 0.00003085
Average Degree = 13.70130490
```
#### Шаг 2. Проверяем наличие сильных компонентов 
Зачем, кстати?   
```
Network - Create Partition - Components - Strong [minimum size - 2] 
```
Мы нашли 41 компонент из 103 узлов.     
Чтобы кластеры располагались в порядке убывания, делаем следующее:
```
Partition - Canonical Partition - With Decreasing Frequences 
```
Получаем табличку:       
```
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1        12   11.6505        12   11.6505 GODFREY_S(2009)63:1045
         2         6    5.8252        18   17.4757 VEENSTRA_R(2013)23:399
         3         3    2.9126        21   20.3883 SUEUR_C(2011)73:703
         4         3    2.9126        24   23.3010 HAIM_D(2016)53:472
         5         3    2.9126        27   26.2136 DUQUENNE_V(1996)18:189
         6         3    2.9126        30   29.1262 DORUSSEN_H(2008)52:189
         7         3    2.9126        33   32.0388 GOODREAU_S(2007)29:231
         8         3    2.9126        36   34.9515 OIARZABA_P(2012)38:1469
         9         3    2.9126        39   37.8641 BILECEN_B(2018)53:90
        10         2    1.9417        41   39.8058 FREEMAN_L(1983)5:139
        11         2    1.9417        43   41.7476 GALSTER_G(1995)6:7
        12         2    1.9417        45   43.6893 SNIJDERS_T(1996)21:149
        13         2    1.9417        47   45.6311 SCHNETTL_S(2009)31:165
        14         2    1.9417        49   47.5728 INGOLD_K(2011)39:435
        15         2    1.9417        51   49.5146 YADAV_M(2013)27:311
        16         2    1.9417        53   51.4563 COLLAR_A(2015)22:1
        17         2    1.9417        55   53.3981 SPIEGEL_O(2018)136:207
        18         2    1.9417        57   55.3398 CRAFT_M(2015)370:0107
        19         2    1.9417        59   57.2816 BATAGELJ_V(1992)14:63
        20         2    1.9417        61   59.2233 WILSON_A(2015)69:1617
        21         2    1.9417        63   61.1650 HENNIG_M(2007)29:375
        22         2    1.9417        65   63.1068 LIEBOW_E(1995)17:257
        23         2    1.9417        67   65.0485 KRAUSE_J(2010)365:4099
        24         2    1.9417        69   66.9903 BORNER_K(2004)101:5266
        25         2    1.9417        71   68.9320 DARAGANO_G(2012)34:6
        26         2    1.9417        73   70.8738 TUMMINEL_M(2011):P01019
        27         2    1.9417        75   72.8155 AXHAUSEN_K(2008)35:981
        28         2    1.9417        77   74.7573 FELTON_B(1992)20:103
        29         2    1.9417        79   76.6990 XIA_W(2016)3:46
        30         2    1.9417        81   78.6408 RYBERG_T(2008)24:103
        31         2    1.9417        83   80.5825 PARSEGOV_S(2015):3475
        32         2    1.9417        85   82.5243 WISSINK_B(2016)59:126
        33         2    1.9417        87   84.4660 ALMAHMOU_E(2015)33:152
        34         2    1.9417        89   86.4078 TOCH_E(2012)22:203
        35         2    1.9417        91   88.3495 CARLEY_K(2016)90:48
        36         2    1.9417        93   90.2913 DHIR_A(2016)63:549
        37         2    1.9417        95   92.2330 STRAUS_L(2015)71:465
        38         2    1.9417        97   94.1748 SUBRAHMA_K(2008)29:420
        39         2    1.9417        99   96.1165 HYDE-CLA_N(2013)5:131
        40         2    1.9417       101   98.0583 FAUST_K(1992)14:5
        41         2    1.9417       103  100.0000 WELLMAN_B(2001)45:436
 ----------------------------------------------------------------
       Sum       103  100.0000
```

#### Шаг 3. Используем функцию Preprint transformation   
```
Network - Acyclic Network - Transform - Preprint transformation 
```
Смотрим на новую сеть (что в ней изменилось? сравните с оригинальной) 
```
==============================================================================
11. Preprint Transformation of N9 (222189)
==============================================================================
Number of vertices (n): 222189
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines               1521658              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------
Density1 [loops allowed]    = 0.00003082
Density2 [no loops allowed] = 0.00003082
Average Degree = 13.69696970
```
#### Шаг 4. Рассчитываем метрику SPC - Search path count   
```
Network - Acyclic Network - Create weighted network + Vector - Traversal weights - Search Path Count (SPC)
```
Посмотрите на `Network - Info - Line weights` - что изменилось?

#### Шаг 5. Находим основные пути 
```
Create (Sub)Network - Main Paths - Global search - Standart 
```
Мы находит основной путь размеров в 59 узлов - выделите его и визуализируйте.     

Посмотрите также на различные вариации основного пути - например, Key Routes 
```
Create (Sub)Network - Main Paths - Global search - Key-Route 
```
Укажем Key Routes [1-100] и получим 127 узлов - выделите их и визуализируйте.     
Также можем попытаться извлечь подгруппы с помощью `line cut / islands approach` (это тоже вы знаете, как делать).   

Для визуализации основных путей можно использовать макрос LAYERS: 
```
Macro - Play - [найдите папку с Pajek, там есть папка macro] - draw - [выберите LAYERS / LAYERS1 / LAYERS2]
```
Сохраните картинки. 

