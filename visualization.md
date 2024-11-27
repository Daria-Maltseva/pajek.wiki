### Данные:     
[Неформальное общение на лесопилке во время забастовки](http://vlado.fmf.uni-lj.si/pub/networks/data/esna/strike.htm)      
`Strike.net`: 24 узлов (работники), 38 связей (обсуждали забастовку с какой-то минимальной частотой), отсутствие арок, петлей, силы связей.      
`Strike_groups.clu`: классификация (24) работников возрасту и этнической группе:      
1. Испано-говорящие работники     
2. Молодые (30 или моложе) англо-говорящие работники    
3. Взрослые (старше 30) англо-говорящие работники           
`Strike.paj`: Pajek project file, содержащий оба файла.      

## Подсказки для визуализации - часть 1
### Репрезентация в Pajek и JPEG     
```
Draw -- Network     
Draw -- Network + 1st Partition   
```

Визуализация:
```
Options -- 
* Mark vertices using -- ... 
* Lines -- ...    
* Size -- ... 
* Size -- of Fonts -- Use Third Partition for Font Size (Mark Vertices using labels, and nothing else should be chosen) 
* Colors -- ... 
* Colors -- Partition colors -- For vertices [select each color according to the numbers of partitions]      
```
Экспорт: 
```
Export -- 2D -- JPEG -- RUN - такая же картинка, как на экране      
Export -- 2D -- SVG -- General -- картинка может быть другой, открывается в браузере   
```

### Репрезентация в форматах SVG / EPS  
SVG -- Scalable Vector Graphics; EPS -- Encapsulated PostScript.     
В окне Draw выбираем:     
```
Export -- Options 
* EPS/ SVG vertex default   
** Shapes -- can be applied if no different shapes are specified in the net file      
** Exporting options overwrite Shapes files -- should be chosen     
* EPS/ SVG line default     
** Besier curves [кривые Безье]: для прямой линии: Angle1 = 0, Velocity1 = 1, Angle2 = 0, Velocity2 = 1; для кривых, попробуйте: Angle1 = 10, Velocity1 = 1, Angle2 = 10, Velocity2 = 1.                    
* EPS/ SVG/ X3D/ VRML Size of vertices       
* Background colors    
* EPS Border    
```

### Убывающий порядок весов связей     
Может быть полезным для лучшей визуализации:    
```
Network - Create new network - Transform - Sort lines - Line values - Descending 
```

## Подсказки для визуализации - часть 2 
### Кастомизированная репрезентация для узлов, арок и ребер    
Откройте файл `net.` и сделайте изменения внутри него, после указания на vertices / edges / arcs: 
```
*Vertices 
....
6 "John" 0.3337  0.5746 0.5000 [пишем здесь]
% номер узла, лейбл, координаты, []
...
*Edges
2 3 1 [пишем здесь]
% узел 1, узел 2, вес связи, []
... 
*Arcs 
1 4 1 [пишем здесь]    
% узел 1, узел 2, вес связи, []
``` 
*Vertices*:    
* ic - interior color     
* bc - border color      
* bw - border width      
* phi - shape angle   
* x_fact / y_fact - x/y ratio       
* fos - font size      
* la - label angle      
Label position: 
* lr - polar radius
* lphi - polar angle   
* Shapes: ellipse, box, diamond, triangle, cross, house, man, woman, empty 
* Colors     
** Разные форматы: RGBFFCC00, RGB(1,0.8,0), CMYK0033FF00, CMYK(0,0.2,1,0)        
** Названия цветов в Pajek (можно просто написать их) - [Pajek manual стр. 103](http://mrvar.fdv.uni-lj.si/pajek/pajekman.pdf)        
** Обязательно выберите: Options -- Colors -- Vertices / Vertcies border / Arcs /  -- As defined in input file      

```
*Vertices     24
1 "Frank"  0.0410  0.6175 0.5000 man ic RGB(1,0.8,0) bc RGB(1,1,0) bw 3 phi 90 fos 20 la 90 lr 10 lphi 336
```
*Edges* 
* color - c      
* p - dots / solid      
* w - width     
* s - arrow size    
* fos - font size    
* lp - label position
Label position     
* lr - label pos. radius     
* lphi - label pos. angle      
* la - label angle  
```
*Edges
1 2  1 c Gray95 p Dots w 2 fos 20 lp 0.6 lr 10 la 270
``` 
*Arcs* 
* ap - arrowhead position on the line 
```
*Arcs
2 3  1 ap 0.5
```
** Для ребер и арок параметры следует указывать на каждой строке отдельно (или, если вы хотите одинаковые параметры для ВСЕХ связей, используйте окно `Options` в `Export`). 

### Использование символов 
Добавить: 
```
Options -- Mark Vertices Using -- Cluster Symbols of Second Partition   
```       
Выбрать символы: 
```
Options -- Symbols for Partition Clusters     
```
Размер: 
```
Options -- Size of Symbols -- Select (window opens: 0.75 = 75% of vertex size; negative value -20 = absolute size in pixels, 20 is a recommended value)     
```
Сделать узлы невидимыми: нарисуйте сеть без разделения на группы (partition), установите границы вершин = 0, и цвета узлов = white; в файле с сетью не должно быть никаких указаний на цвета узлов.    

## Дополнительные возможности визуализаций в SVG и EPS
[Большое про использование символов в визуализациях](http://mrvar.fdv.uni-lj.si/pajek/Symbols/symbols-examples.htm)    
[Символы «дом», «мужчина» и «женщина» в Pajek](http://mrvar.fdv.uni-lj.si/pajek/Transparent/ManWomanHouse.htm)    
[Кривые Безье как формы линий по умолчанию в Pajek](http://mrvar.fdv.uni-lj.si/pajek/Exports/Bezier.htm)       
[Прозрачность (непрозрачность) ребер и дуг в Pajek](http://mrvar.fdv.uni-lj.si/pajek/Transparent/Transparent.htm)      
[Решение проблемы нежелательной видимости линий за прозрачными вершинами в Pajek](http://mrvar.fdv.uni-lj.si/pajek/Transparent/BorderCenter.htm)    
[Градиенты цветов линий в Pajek](http://mrvar.fdv.uni-lj.si/pajek/Transparent/GradientLines.htm)     
[Включение разных типов отношений в мульти-реляционных сетях](http://mrvar.fdv.uni-lj.si/pajek/Exports/uscounties2.htm)      
     
