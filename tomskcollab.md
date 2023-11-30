# Сети соавторства и коллабораций 
### Начало работы 
Используем сеть **WAr.** 
* Всегда начинаем с просмотра информации о сети:
```
Network - Info - General
Network - Info - Line values
``` 
Перед началом работы с сетью упрощаем ее: приводим все веса связей к 1. 
```
Network - Create New Network - Transform - Line Values - Set all line values to 1
```
## Различные типы сетей коллаборации 
Описание и детали создания разных типов сетей соавторства и коллаборации представлены в статье [Batagelj and Cerinšek (2013)](https://doi.org/10.1007/s11192-012-0940-1). 

### 1-ая сеть коллаборации Co
Транспонируем оригинальную сеть для последующего перемножения: 
```
WAr - Network - 2-mode Network - Transpose 2-mode
```
Затем перемножаем сети: 
```
Transposed WAr - выбираем как 1-ую сеть 
WAr Simpl - выбираем как вторую сеть (в окошке под 1-ой сетью) 
Networks - Multiply Networks 
```
Получаем сеть Co. Помним, что петли к этой сети обозначают количество публикаций для каждого автора, поэтому можем выгрузить для себя эту информацию: 
```
Network - Create Vector - Get loops
```
Вектор можно сохранить отдельно (File - Vector - Save), а потом удалить, чтобы эта информация не мешала при дальнейшем анализе, загружая оперативную память. По этой же причине сеть нужно сделать асимметричной, т.к. она является направленной по природе своего построения (но содержательно отношения соавторства не имеют направления). 
```
Network - Create New Network - Transform - Remove - Loops
... Transform - Arcs to Edges - All 
```
Дальше можно делать анализ данных -- например, найти авторов с самым большим числом публикаций: 
```
Network - Info - Line values (смотрим и выбираем какое-то пороговое значение) 
... Transform - Remove lines with value - Lower then (указываем выбранное пороговое значение) 
Network - Create Partition - Input 
Operations - Network + Partition (выбираем 1 и все, что больше, если есть) 
```
Получаем подсеть и сохраняем. Визуализируем и изучаем (Draw - Network). 

### 2-я сеть коллаборации 
Для построение сетей в дальнейшем нам понадобятся [макросы в Pajek]( https://github.com/bavla/biblio/tree/master/Pajek/macro). Открываем ссылку и сохраняем себе в папку (можно туда, где находится Pajek).     
Макро для этой сети - norm2.mcr. Когда мы используем его, нам нужно указать количество строк (работ). 
```
Выбираем сеть WAr.
Macro -- Play 
Получаем нормализованную сеть
```
Выбираем: 
```
Транспонированную сеть, которая получилась при построении первой сети (Transposed WAr) - как 1-ую 
Только что нормализованную сеть (через norm2.mcr) - как 2-ую 
Networks - Multiply Networks 
```
Получаем сеть **Cn**. Дальше следует анализ этой сети: 
```
**Индекс коллаборативности / Collaborativeness index** считается как:        
Total contribution (in sense of fractional approach) –  the diagonal of Cn to a vector (get loops) = 
self-sufficiency [v] = total [v] (total contribution) / indegree [v] (author`s N of works).      

Рассчитываем **self-sufficiency**:    
```
select the WAr 
Network/Create Vector/Centrality/Degree/Input
Network/2-Mode Network/Partition into 2 Modes
select the 2-Mode partition
Operations/Vector+Partition/Extract SubVector [2]
File/Vector/Change Label [author's total N of works]
- select the Total contribution vector as First
- select the author's total N of works vector as Second
Vectors/Divide (First/Second)
File/Vector/Change Label [self-sufficiency]
```
Рассчитываем **collaborativeness** = 1 - self-sufficiency (которая уже подсчитана) 
```
select the Collaboration Cn network
Vector/Create Constant Vector [OK]
   Constant [1.0000] vector (количество узлов) - по 1.0000 
select the self-sufficiency vector as Second
Vectors/Subtract (First-Second) (1 - self-suff. = collaborativeness]
File/Vector/Change Label [collaborativeness]
```
Теперь нужно выставить результаты в правильном порядке - **ordering**: 
```
Order by Total contribution:
select the Total contribution vector
Vector/Make Permutation - те, у кого больше, оказались с самыми высокими значениями permutation, поэтому: 
Permutation/Mirror Permutation - сделали их на первых местах 
Operations/Network+Permutation/Reorder Network - по этому permutation изменили порядок сети 
File/Network/Change Label: Reordered Collaboration 2 [Cn]]
Operations/Vector+Permutation/Reorder Vector - изменили порядок вектора self-contribution 
File/Vector/Change Label [Ordered self-contribution]
...
Выбираем the author's total vector 
```
Operations/Vector+Permutation/Reorder Vector - то же самое с вектором  author's total N of works 
File/Vector/Change Label [Ordered total N]
...
Выбираем collaborativeness vector
```
Operations/Vector+Permutation/Reorder Vector
File/Vector/Change Label [Ordered collaborativeness]
...
Результатом будет таблица с рассчитанными показателями: 
- ordered total contribution 
- ordered total N of works 
- ordered collaborativeness
Сохраняем как векторы (vec) 
Сохраняем сеть с новым порядком узлов (reordered)    
Вставляем в таблицу Excel

### 4th collaboration network Ct`
Здесь также используем macro2p.mcr (Newman normalization) для сети WAr (также нужно указать число узлов в rows), получаем сеть, нормализованную по Ньюману (Newman Normalized Тetwork N`). Также нам понадобится сеть, нормализованная обычным образом (Standard Normalized Network N), но транспонированная: 
```
Standard Normalized Network N - Transpose
```
После получения этой сети выбираем:  
```
Transposed Standard Normalized Network N - выбираем как 1-ю 
Newman Normalized Тetwork N`- выбираем как 2-ю 
Networks - Multiply
```
Здесь не должно быть петель. Можно делать анализ этой сети различными способами анализа 1-модальных сетей.    