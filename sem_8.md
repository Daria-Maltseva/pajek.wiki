Набор данных [Informal communication within a sawmill on strike](http://vlado.fmf.uni-lj.si/pub/networks/data/esna/strike.htm). 

## Продвинутая сетевая визуализация 
[Ссылка на страницу про продвинутую сетевую визуализацию](https://github.com/Daria-Maltseva/pajek/wiki/visualization).      

## Практика   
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
