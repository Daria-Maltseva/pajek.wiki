# Seminar 7. Bibliometric network analysis 

## Acyclic networks and Main path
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

# Co-occurrence networks

### Сеть соавторства
Теперь добавим к этим работам еще несколько работ, чтобы у нас было больше данных (откройте и посмотрите ссылки):    
* [Exploratory Social Network Analysis with Pajek](https://www.amazon.com/Exploratory-Social-Network-Analysis-Pajek/dp/1108474144)      
* [Analysis and visualization of large networks with program package Pajek](https://casmodeling.springeropen.com/articles/10.1186/s40294-016-0017-8)    
 
Соединив эти данные с предыдущим файлом, получаем двумодальную сеть AW:      
* [Pajek network AW](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/AW.net)    

Построим первую сеть коллаборации: 
`Co = AW x WA `  
Мы уже умеем транспонировать и перемножать сеть через `Networks - Multiply networks`. Постройте сеть соавторства `Co` (умножьте оригинальную сеть на транспонированную), визуализируйте ее и проинтерпретируйте. 

### Сеть со-встречаемости ключевых слов: стандартный подход 
Мы с вами уже сталкивались с построением одномодальной сети соавторства. На этом занятии мы посмотрим, как построить сеть совстречаемости (соприсутствия) ключевых слов. Для работы снова возьмем реальную сеть из проекта, посвященного изучению тематики здоровых городов. Результаты этой работы описаны в статье:      
[Мальцева Д. В.](https://www.hse.ru/staff/dariamaltseva#sci), [Щеглова Т. Е.](https://www.hse.ru/org/persons/46755899), [Ващенко В. А.](https://www.hse.ru/org/persons/305064962), [Моисеев С. П.](https://www.hse.ru/org/persons/65832822) [Здоровые города: Выделение актуальных трендов исследований в научной литературе и социальных медиа](https://publications.hse.ru/view/790384149) // Социодиггер. 2022. Т. 3. № 9(21). С. 41-59.     

Для работы берем сеть [WK](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/WK.net)      
Все традиционно: 
```
Network -- Info: 
```
```
==============================================================================
Info on 2-Mode Network 3. C:\Users\d_mal\YandexDisk-dmaltseva@hse.ru\Майнор\Рабочие файлы\Майнор год 2\Майнор_Семинары_2022\Seminar 12 - Pajek_Biblio2\WK.net [2-Mode] (157996)
==============================================================================
2-Mode Network.
Number of vertices (n): 157996
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                112675              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                 33              0
----------------------------------------------------------
2-Mode Network: Rows=149742, Cols=8254
Density [2-Mode] = 0.00009116
Average Degree = 1.42630193
```
Видим, что в нашей сети есть множественные связи, избавляемся от них: 
```
Network - Create new network - Transform - Remove - Multiple Lines - Single line
```
Заменили множественные связи на одинарные, проверили снова по `Info`.
Чтобы построить сеть KK, нам нужно перемножить транспонированную сеть KW на оригинальную сеть WK. Эти коды есть в семинарах выше.     
KK = KW * WK     
```
Transposed Network - as 1st 
Original Network - as 2nd 
Networks - Multiply networks - [Result is 1-mode network? - Yes] 
```
Смотрим инфо по получившейся сети: 
```
5. Multiplying N4 * N3 [1-Mode] (8254)
==============================================================================
Number of vertices (n): 8254
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1         756069              0
Number of lines with value#1         306801              0
----------------------------------------------------------
Total number of lines               1062870              0
----------------------------------------------------------
Number of loops                        8254              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density [loops allowed] = 0.01560096
Average Degree = 257.54058638
```
Значение loops - это связи узла с самим собой. То есть, этот показатель показывает частоту встречаемости слова в нашем наборе данных. Посмотрим на топ-30 слов: 
```
Network - Create vector - Get loops 
```
Получаем вектор с петлями, выводим топ-30 
```
Info - +30
```
```
2. Loops from N5 (8254)
==============================================================================
Dimension: 8254
The lowest value:                         1.0000
The highest value:                     3824.0000

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1        11                   3824.0000   health
         2        13                   2781.0000   urban
         3        79                   1240.0000   risk
         4        61                   1118.0000   care
         5        25                   1115.0000   city
         6        68                    817.0000   use
         7       193                    729.0000   community
         8       100                    707.0000   social
         9       200                    687.0000   hiv
        10        23                    655.0000   study
        11        72                    647.0000   environment
        12       139                    626.0000   disease
        13       381                    596.0000   population
        14        74                    595.0000   state
        15        33                    595.0000   public
        16       462                    590.0000   woman
        17        63                    578.0000   prevalence
        18        56                    566.0000   factor
        19       245                    563.0000   drug
        20       129                    559.0000   mortality
        21       309                    555.0000   behavior
        22       230                    550.0000   child
        23        62                    538.0000   neighborhood
        24        71                    512.0000   disparity
        25       177                    510.0000   adult
        26       398                    501.0000   service
        27        66                    491.0000   unit
        28       337                    489.0000   new
        29        24                    486.0000   impact
        30        67                    454.0000   physical
--------------------------------------------------------
Sum (all values):                    112741.0000
```
Напомню, что этот набор содержит библиографические данные, посвященные тематике здоровых городов.     
Это то же самое, что получается при расчете `Indegree`.     

Поскольку петли утяжеляют расчеты и фактически не приносят много содержания, мы можем их удалить для последующего анализа: 
```
Network - Create new network - Transform - Remove - Loops
```
А теперь можно попробовать разные варианты редукции сети - через line / node cut, islands, components, cores и т.д.    
Вот остров размером в 50 узлов, который получается при 
```
Network - Create Partition - Islands - Generate Networks with Islands 
Network - Create Partition - Islands - Line Weights 
```
![image](https://user-images.githubusercontent.com/40298662/207670769-6cfe0b38-b55c-4e1f-ab3c-e82805230819.png)

### Сеть со-встречаемости ключевых слов: фракционный подход 
А теперь попробуем сделать все то же самое, только изначально применим [фракционный поход](https://arxiv.org/abs/1903.00605) к нашей оригинальной сети (все помнят, что такое фракционный подход и зачем он нужен?).      
Смотрим на `Info` оригинальной сети еще раз, чтобы знать, сколько у нас строк и столбцов (узлов в первом и втором наборах). 
```
2-Mode Network: Rows=149742, Cols=8254
```
Чтобы нормализовать сеть с помощью фракционного подхода, используем макрос (доступные макросы лежат в папке Pajek). 
Файл [norm2.mcr](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/norm2.mcr)      
```
Macros - Play - [выбираем в папке] - norm2 - [в открывшемся окошке указываем количество узлов в первом наборе (1st mode)]
```
Теперь транспонируем нормализованную сеть и выбираем ее как первую, выбираем просто нормализованную сеть как вторую, и перемножаем. Делаем все то же самое. Обратите внимание, что значения петель стали не цельночисленными, а дробными: 
```
9. Loops from N11 (8254)
==============================================================================
Dimension: 8254
The lowest value:                         0.0004
The highest value:                       20.5291

Highest values: 

      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1        11                     20.5291   health
         2        13                     16.1967   urban
         3        25                      4.9573   city
         4        61                      4.2203   care
         5        79                      2.4572   risk
         6        33                      2.4202   public
         7       193                      2.1280   community
         8       100                      2.1061   social
         9       337                      2.0865   new
        10        72                      2.0269   environment
        11        55                      1.9416   infection
        12       139                      1.7943   disease
        13        68                      1.7782   use
        14       398                      1.7678   service
        15       230                      1.7340   child
        16        23                      1.6839   study
        17       381                      1.6316   population
        18        74                      1.6193   state
        19        92                      1.6099   policy
        20       200                      1.5736   hiv
        21       335                      1.5250   york
        22       129                      1.5226   mortality
        23       462                      1.4646   woman
        24        24                      1.2769   impact
        25       245                      1.2727   drug
        26        63                      1.2397   prevalence
        27        56                      1.2036   factor
        28         7                      1.1810   research
        29       159                      1.1296   base
        30        71                      1.1287   disparity
--------------------------------------------------------
Sum (all values):                       365.4482
```
И здесь при попытке построить острова размером [5 - 50] узлов получается уже более интересная картинка, т.к. выделяется не только основной компонент, но и другие локально важные подгруппы: 
![image](https://user-images.githubusercontent.com/40298662/207673605-c3e03768-8db6-4792-9fd5-b2d3aeed9a62.png)

### Упражнения с Pajek 
Посмотрите еще раз zip-файл [Data](http://mrvar.fdv.uni-lj.si/sola/info4/uvod/net/data.zip), найдите интересную сеть и потренируйтесь в ее анализе и визуализации, рассчитывая метрики, которые представляются вам адекватными для изучения этой сети.    
