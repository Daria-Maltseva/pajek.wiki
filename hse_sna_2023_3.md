# Ввод данных и базовая визуализация    
Для сети ниже создайте файл формата `net`, откройте его в Pajek и визуализируйте.     
Для отображения размера узлов и цвета разделения на группы используйте файлы форматов `vec` и `clu`.  
![sem11](https://user-images.githubusercontent.com/40298662/200954914-39bedd2e-2d38-49e0-bd3e-c58e2c9cb960.png)    

Сеть:    
```
% HSE seminar 1; 2022
*Vertices 6
1 "a" 
2 "b" 
3 "c" 
4 "d" 
5 "e" 
6 "f" 
*Arcs
1 2
2 1
1 4
1 6
2 6
3 3
5 3
5 6
*Edges
2 5
3 4
```
[Файл net](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/sem1.net)    

Вектор:     
```
*Vertices 6
1
2
3
2
1
3
```
[Файл vec](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/sem1.vec)    
Обратите внимание, что центральность по degree для узла С = 3, т.к. у него имеется петля (поэтому он больше структурно похожего на него узла D).    

Кластеринг / разделение на группы:     
```
*Vertices 6
1
2
1
2
1
2
```
[Файл clu](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/sem1.clu)    

**Визуализация**     
Посмотрите, что меняется при изображении разных компонентов и их комбинаций: 
```
Draw -- Network
Draw -- Network + First Partition
Draw -- Network + First Partition + First Vector 
```  
В окошке Draw зайдите в меню Options и поменяйте цвета и размеры узлов, связей и лейблов. 
```
Options -- Size -- of Vertices / Lines / Arrows etc. 
Options -- Colors -- Edges / Arcs / Vertcies -- Select [выбираем цвет в палитре] 
```
После применения кластеринга цвет узлов определяется через 
```
Partition Colors -- for Vertices
```
Нужно открыть палитру и выбрать цвет для кластеров 1 и 2 (в файле их 2).      
Чтобы отображались различные цвета линий, проверьте, отжата ли галочка в пункте: 
```
Lines - Grey Scale
```
(в обратном случае это хорошая опция для визуализации больших сетей, которая показывает силу связи градиентом серого).    
Сохраните картинку: 
```
Export -- 2D -- JPEG -- RUN [картинка будет максимально приближена к тому, что вы видите на экране] 
Export -- 2D -- SVG -- General [картинка будет отличаться от изображения на экране и будет опосредована параметрами в:] 
Export -- Options
```

# Базовые операции в Pajek 
Используйте сети:    
[Мировая торговля различными изделиями из металла, 1994](http://vlado.fmf.uni-lj.si/pub/networks/data/esna/metalwt.htm)     
[Неформальное общение на лесопилке во время забастовки](http://vlado.fmf.uni-lj.si/pub/networks/data/esna/strike.htm)  

Откройте сети `net` и связанные файлы (`vec`, `clu`), либо файл `paj`, и попробуйте сделать следующие шаги. Внимательно прочтите описание сетей, обратите внимание на их характеристики и подумайте, что из предложенного вы можете сделать, а что нет. 

- выведите основную информацию по сети 
```
Network - Info - General 
```
(или используем кнопку I рядом с окошком Networks)      

- посчитайте для узлов различные виды центральностей, выведите топ значений 
```
Network - Create vector - Centrality - Degree - Input \ Output \ All 
```

- сделайте line cut для сети, удалите узлы-изолянты (node cut)     
```
[смотрим на line values]
Network - Info - Line values [write the number of clusters to which you`d like to split the line values]
[выбираем пороговое значение]
Network - Create new network - Transform - Remove - Lines with value - Lower than [treshold]
[чтобы удалить узлы-изолянты]
Network - Create Partition - Centrality - Degree - All [смотрим на partition, видим кластер 0] 
Operations - Network + Partition - Extract - SubNetwork Induced by Union of Selected Clusters [1-*, т.е. не включаем кластер 0] 
получаем подсеть без изолянтов
```
Для сети `strike` этот пункт невыполним, т.к. сеть является невзвешенной (сила всех связей = 1, что видно из файла). 

- переведите взаимные связи из направленных в ненаправленные 
```
Network - Create New Network - Transform - Arcs->Edges - Bidirected Only [только взаимно направленные]    
```
Для сети `strike` этот пункт невыполним, т.к. сеть является ненаправленной (имеет только edges, видно из файла). С ней можно сделать обратную процедуру: 
```
Network - Create New Network - Transform - Edges->Arcs    
```

- визуализируйте получившуюся сеть, поменяйте цвета, сохраните визуализации (используйте код выше, также см. подсказки [здесь](https://github.com/Daria-Maltseva/pajek/wiki/visualization)
```
Draw -- Network
Draw -- Network + First Partition
Draw -- Network + First Partition + First Vector 
``` 
