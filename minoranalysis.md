Для удобства скачайте файл с данными [all data](https://github.com/Daria-Maltseva/pajek/blob/master/all_data.rar)

# Типы сетей в Pajek    
Вернемся к Лекции 3 "Сбор данных и интерпретация" и посмотрим на то, в каких форматах могут быть записаны сетевые данные. Pajek поддерживает все три указанных формата.     

## Простые сети   
**Ваша первая сеть в Pajek**  
Без координат:       
[example1](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/ex1.net)       
[example2](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/ex2.net)     
[example3](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/ex3.mat)   
С координатами:     
[example1](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/ex1c.net)    
[example2](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/ex2c.net)     
[example3](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/ex3c.mat)   
Как сохранить координаты в Pajek: 
```
Pajek main window - Options - Read-Write - Save coordinates of vertices
```
**Простые сети**    
[Сеть студентов](http://vladowiki.fmf.uni-lj.si/doku.php?id=pajek:data:pajek:students)      
Сети:          
[Информирование о новостях](http://vlado.fmf.uni-lj.si/pub/networks/doc/ECPR/assign.1/as10.net)      
`Whom would you select to inform you about important news in school, if you were out of school because of illness? Choose no more than 3 students`     
[Приглашения на ДР](http://vlado.fmf.uni-lj.si/pub/networks/doc/ECPR/assign.1/as8.net)     
`Suppose you have a birthday next week and you organize a party. Whom would you like to invite to the party? Choose no more than 3 students`     
[Заимствование материалов 1](http://vlado.fmf.uni-lj.si/pub/networks/doc/ECPR/assign.1/as11.net)        
`Sometimes you cannot be present at the lectures. From whom would you like to borrow the teaching material? Choose no more than 3 students`  
[Заимствование материалов 2](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/as11val.net)     
`How ofthen did you borrow the teaching materials from the studnets you nominated?`       
[Разделение на группы](https://github.com/Daria-Maltseva/pajek/blob/master/as.clu)    

Другие сети:         
[Сеть студенческого самоуправления](http://vlado.fmf.uni-lj.si/pub/networks/data/esna/student.htm)      

## Сети с несколькими типами связей       
**Социограмма Морено**    
[Оригинальное изображение](http://vlado.fmf.uni-lj.si/vlado/podstat/AO/pics/c13.jpg)    
[Ключи](http://vlado.fmf.uni-lj.si/vlado/podstat/AO/pics/keys.jpg)    
Описания [1](http://vlado.fmf.uni-lj.si/vlado/podstat/AO/pics/soc1.jpg), [2](http://vlado.fmf.uni-lj.si/vlado/podstat/AO/pics/soc2.jpg)    
Структуры [1](http://vlado.fmf.uni-lj.si/vlado/podstat/AO/pics/str1.jpg), [2](http://vlado.fmf.uni-lj.si/vlado/podstat/AO/pics/str2.jpg)     
[Moreno net](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/Moreno.net)     
[Moreno ini](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/Moreno%20ini.ini) (файл в Pajek, который содержит настройки к визуализации, которые автоматически загружаются при его открытии)   

## Двумодальные сети 
2-mode network [DAVIS](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/DAVIS.NET)       

# Визуализация сети    
Первое, с чего мы начинаем, когда работам с небольшими сетями - их визуализация. 
```
Draw - Network / Network 
ИЛИ 
Draw - Network / Network + Partitin / Network + Vector, etc. 
```    
Pajek позволяет использовать различные цвета для всех компонентов графа, использовать символы вместо узлов и т.д.     
![Pic](https://github.com/Daria-Maltseva/pajek/blob/master/PicVis.jpg)      
Но можно делать и красивые картинки:        
![James Moody Collaboration](https://user-images.githubusercontent.com/40298662/200572463-e0700cf3-438a-4921-985b-1725d38bcd0f.png)

[Подсказки для красивой визуализации](https://github.com/Daria-Maltseva/pajek/wiki/Visual) (про визуализацию поговорим на следующем семинаре)       

# Анализ данных в Pajek 
## Информация о сети 
Первое, с чего мы начинаем, когда работам с сетями - это получение информации о них. 
```
Network - Info - General 
```
(или используем кнопку I рядом с окошком Networks) 

## Векторы и разделения на группы (vectors and partitions)    
Могут быть предзаданными и могут рассчитываться в программе. 

### Предзаданные векторы и разделения на группы     
[as.clu](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/as.clu)     
[as.vec](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/as.vec)     

### Создание вектора (vector)     
```
Network - Create vector - Centrality - Degree - Input \ Output \ All 
ИЛИ другие метрики     
можем сохранить файл: 
File - Vector - Save
```
### Создание разделения на группы (partition)           
```
Network - Create partititon - Degree - Input \ Output \ All 
ИЛИ другие метрики     
можем сохранить файл: 
File - Partition - Save
```
Чтобы вывести топ значений - кнопка Info рядом с окошком Partition / Vector и после знака + ставим нужное количество групп / узлов.      
Кнопка с лупой выводит таблицу со значениями для каждого узла в сети (в той же последовательности, что узлы в Network).     

## Обрезка по связям (Link cut) 
для взвешенных (с разными силами связей) сетей      
[as11val.net](https://raw.githubusercontent.com/Daria-Maltseva/pajek/master/as11val.net)
```
[смотрим на line values]
Network - Info - Line values [write the number of clusters to which you`d like to split the line values]
[выбираем пороговое значение]
Network - Create new network - Transform - Remove - Lines with value - Lower than [treshold]
[чтобы удалить узлы-изолянты, которые неизбежно появляются при удалении связей]
Network - Create Partition - Centrality - Degree - All [смотрим на partition, видим кластер 0] 
Operations - Network + Partition - Extract - SubNetwork Induced by Union of Selected Clusters [1-*, т.е. не включаем кластер 0] 
[получаем подсеть без изолянтов]
```
## Расчет центральности 
```
Network - Create vector - Centrality - Degree / Weighted degree / Closenness / Betweenness / etc. 
```
## Трансформация сети 
Иногда имеющуюся сеть нужно трансформировать:
```
Network - Create new network - Transform      
... Remove - Selected vertices / All edges / All Arcs / Miltiple Lines / Loops, etc. 
... Add - Vertcies - добавить узлы 
... Edges->Arcs - ненаправленные связи в направленные 
... Arcs->Edges - All / Bidirected Only - направленные в ненаправленные - все / только взаимно направленные 
... Line values - Set all line values to 1 / Recode / Multiply by / Constant / Normilize, etc. 
```
# Работа с файлами 
## Сохранение / чтение сетей и связанных файлов: 
```
File - Network / Vector / Partition - Read / Save 
[`paj` - проектный файл `ini` - файлы с параметрами визуализации]
File - Pajek project file - Load / Save
File - ini file - Load / Save
```

## Программы для создания файлов Pajek     
Из текста в Pajek [Text2Pajek](http://www.pfeffer.at/txt2pajek/)     
Из Web of Science в Pajek [WoS2Pajek](http://vladowiki.fmf.uni-lj.si/doku.php?id=pajek:wos2pajek)