# Семинар 2. Программа Pajek для анализа и визуализации больших сетей. Ввод сетевых данных и визуализация 

## (1) Программа Pajek для анализа и визуализации больших сетей.
[Установка программы Pajek ](https://github.com/Daria-Maltseva/pajek/wiki/Start)

## (2) Ввод сетевых данных и визуализация

### Различные форматы сетевых данных  
На семинаре мы говорили про разные возможные форматы для ввода сетевых данных в программу Pajek. Ниже представлены примеры того, как может быть "записана" рассмотренная нами сеть. 

![image](https://github.com/user-attachments/assets/1106d1dc-975c-448a-9771-5d04eeb169e5)
 
Посмотрите по очереди на эти примеры и определите, какой формат записи сетевых данных в них реализован:      
[example1](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/ex1.net)       
[example2](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/ex2.net)     
[example3](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/ex3.mat)   

А теперь посмотрите на эти примеры и найдите, в чем разница:  
[example1](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/ex1c.net)    
[example2](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/ex2c.net)     
[example3](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/ex3c.mat)  

Вы можете самостоятельно сохранить сеть с координатами, "включив" эту возможность (но если сохранение положения узлов не принципиально, эту опцию нужно отключать, т.к. она увеличивает размер сетевого файла).    
```
Pajek main window - Options - Read-Write - Save coordinates of vertices
```
Координаты позволяют нам указывать конкретное местоположение узлов на сетевом графе. Pajek дает возможность делать визуализации в 3D, поэтому присутствует и третья колонка в координатах, которая по умолчанию устанавливается как 0.5.      

Посмотрим внимательное, как записывается информация по сети с **разными типами отношений** (каждый тип отношений фиксируется отдельно):          
[example](http://vlado.fmf.uni-lj.si/pub/vis/EUSN/bib.paj)      


## Часть 2

## Упражнение 1 
`Вручную внесем данные о коммуникациях между 6 студентами, создадим сетевой файл, откроем и визуализируем его в программе Pajek. При этом взаимные связи переведем из арок (arcs) в ребра (edges), а размер узлов сделаем соотносимым с популярностью студентов (количеством входящих связей).`

1. Создаем список из всех узлов
```
% Network 1; 2024
*Vertices 6
1 "Anna" 
2 "Boris" 
3 "Carl" 
4 "Dan" 
5 "Elen" 
6 "Fedor" 
```
[Скачать файл](https://raw.githubusercontent.com/Daria-Maltseva/pajek/refs/heads/master/Students.net)
 
2. Вносим информацию о связях в матрицу [по ссылке](https://disk.yandex.ru/i/KXZvj9D9uuIMlw). 

3. Объединяем узлы и связи: дописываем `*Matrix` после списка узлов и вставляем матрицу.     
Сохраняем в разрешении `net`.     
[Скачать файл с матрицей](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/Network1%2Bmat.net)    

4. Открываем файл в Pajek 
```
File - Network - Read
```
или используем кнопку Read Network (первая желтая)         
![image](https://github.com/user-attachments/assets/69740bab-61e3-4dc1-90fe-0ff6565bb6b5)


5. Трансформируем связи в сети 
```
Network - Create New Network - Transform - Arcs to Edges - Bidirected only - SUM
```
6. Рассчитываем входящую центральность
```
Network - Create vector - Centrality - Degree - Input 
```
7. Визуализируем сеть с учетом вектора 
```
Draw - Network + First vector 
```

## Упражнение 2
`Рассмотрим работу с готовыми сетевыми файлами. На примере набора данных про забастовки посмотрим, какой информацией мы обладаем и попробуем представить ее на визуализации. Затем рассчитаем базовые сетевые характеристики.`        

1. Скачаем набор данных      
Informal communication within a sawmill on strike - [скачать](http://vlado.fmf.uni-lj.si/pub/networks/data/esna/strike.htm). 

2. Посмотрим на данные      
Перед нами файл формата `paj`, который содержит два файла - сеть в формате `net` и кластеринг (разделение на группы) в формате `clu`.
```
*Network Strike.net
*Vertices     24
      1 "Frank"                                  0.0410    0.6175    0.5000  ellipse
      2 "Gill"                                   0.1781    0.5504    0.5000
      3 "Ike"                                    0.2640    0.4079    0.5000
      4 "Mike"                                   0.3465    0.3333    0.5000
      5 "Hal"                                    0.2995    0.4824    0.5000
...
*Arcs
*Edges
      1      2       1
      2      3       1
      2      5       1
...
*Partition Strike_groups.clu
*Vertices 24
      2
      2
      2
      2
...
```
3. Откроем файл в Pajek 
```
File - Pajek project file - Read 
```
4. Визуализируем сеть 
```
Draw - Network + First Partition
```
Посмотрите, какие будут изменения, если использовать комбинации ниже: 
```
Draw -- Network
Draw -- Network + First Partition + First Vector 
```  
В окне `Draw` пройдите в меню `Options` и измените цвета и размеры узлов, связей и лейблов. 
```
Options -- Size -- of Vertices / Lines / Arrows etc. 
Options -- Colors -- Edges / Arcs / Vertcies -- Select [выбираем цвет в палитре] 
```
После применения разделения на группы (partition), цвет узлов определяется через
```
Partition Colors -- for Vertices
```
Нужно открыть палитру и выбрать цвет для трех кластеров. 
Чтобы отобразить разные цвета линий проверьте, не поставлена ли галочка в опции:   
```
Lines - Grey Scale
```
(иначе это хорошая опция при визуализации больших сетей, показывающая силу связи градиентом серого цвета).
Сохраните картинку:
```
Export -- 2D -- JPEG -- RUN [the picture will be as close as possible to what you see on the screen] 
Export -- 2D -- SVG -- General [the picture will differ from the image on the screen and will be mediated by the parameters in:] 
Export -- Options
```

## Упражнение 3 
`Вернемся к набору данных про забастовкам. Постараемся использовать продвинутые способы для улучшения визуализации сети (узлы в виде символов или человечков).`
1. Подробнее ознакомимся с правилами введения информации для визуализации [по ссылке](https://github.com/Daria-Maltseva/pajek/wiki/Visual). 

2. Поменяем информацию в файле - например, пробуем задать новые цвета для узлов, помеченных как ellipse и box в исходном файле:        
![image](https://github.com/user-attachments/assets/7500c3ee-1491-4e14-8358-d9216144c26e)

```
ellipse ic Fuchsia bc Lavender
box ic Emerald bc ProcessBlue
```
При визуализации (`Draw - Network`) 
```
Options - Colors - Vertices - As Defined on Input File
```
3. Используем возможности Pajek   
**Вариант с символами**      

Чтобы узлы были невидимы, в самом файле не должно быть спецификации о цветах узлов. Возвращаемся к первому файлу, с которым работали.         
Визуализируем сеть без разделения на группы (partition), обозначаем границы узлов (vertices border) = 0, цвет узлов = white.      
```
Options -- Mark Vertices Using -- Cluster Symbols of Second Partition
Выбираем символы: Options -- Symbols for Partition Clusters
Размер: Options -- Size of Symbols -- Select (в открывающемся окне выбираем: 0.75 = 75% от размера узла; негативное значение -20 = абсолютный размер в пикселях, 20 - рекомендованное значение)
```
Можем получить что-то подобное:    
![image](https://github.com/user-attachments/assets/cac79144-10dd-4bf9-80b1-758bc286a429)

**Вариант с узлами-человечками** 
```
Export - Options - Shape - man 
Options -- Mark Vertices Using -- Cluster Symbols of Second Partition [отжимаем, делаем невыбранной] 
```
Получаем что-то подобное: 
![image](https://github.com/user-attachments/assets/da5593cb-a3a0-4ed0-b494-8367d9abaa78)

Также можем изменить форму узла в самом файле - написать `man` после первого узла. И получить что-то вроде: 
![image](https://github.com/user-attachments/assets/ffb911a7-6294-4f69-b81a-1c4b5f492c9b)

Обратим внимание, что на предыдущей визуализации цвета узлов и подписей (лейблов) разные, потом что их можно выбрать:    
![image](https://github.com/user-attachments/assets/c72928d3-f4c9-4d11-8b69-b2e7a55cc0e4)


## Полезная информация 
1. При сохранении файлов указывайте их расширение в названии и сохраняйте, используя кавычки, например "Network1.net" или "Partition1.clu". Тогда файлы будут сразу же сохраняться в нужном формате. 
2. Если вы потеряли окно с отчетом (`Report`) или какое-то другое, то их можно восстановить, используя опцию:    
```
Info - Child Windows - Report Windows - Show 
```
3. Сохраняйте сделанный анализ с помощью: 
```
File - Pajek Project File - Save
```
4. Чтобы сохранить детали по визуализации, которые вы сделали, используйте: 
```
File - Ini File - Save
```
5. Установите себе ограничение по числу узлов для визуализации, чтобы программа не зависла, когда Вы работаете с очень большими сетями и случайно нажали на кнопку Draw. 
```
Options - Read / Write - Max vertices to Draw [1000] 
```
