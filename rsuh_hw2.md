# Домашнее задание 2

Выберите набор сетевых данных из [Students networks](http://vladowiki.fmf.uni-lj.si/doku.php?id=pajek:data:pajek:students) (при этом отметьте выбранную вами сеть в файле [по ссылке](https://docs.google.com/spreadsheets/d/17CdJ1XkvaoQyfLLSIUG8Hv5ggA3P-MPPz7P_0tNhw54/edit?usp=sharing); одну сеть можно выбрать только один раз), опишите вашу сеть и посчитайте все метрики, которые мы считали в классе (основная информаци о сети + все возможные статистики). Опишите словами полученные результаты и проинтерпретируйте ("среднее расстояние между парами узлов составляет ..., что значит ...").

Критерии оценивания: 
- Указана и описана выбранная сеть (приведена ссылка на сайт) - 1 балл 
- Сделано базовое описание сети - 2 балла 
- Рассчитаны сетевые статистики на глобальном уровне - 5 статистик = 5 баллов 
- Проведена интерпретация результатов = 2 балла 

Отправьте отчет через [форму](https://forms.yandex.ru/u/6729c6485d2a068faeb9d804/).

## Пример описания сети и подсчета метрик 

Use dataset [Graph and Digraph Glossary](http://vlado.fmf.uni-lj.si/pub/networks/data/DIC/TG/glossTG.htm) and reproduce everything we have done in class -- describe the network with all possible measures.    

Network [GlossTG](https://vlado.fmf.uni-lj.si/pub/networks/data/DIC/TG/glossTG.paj)     


| Size | Density | Average Degree | 
```
1. GlossTG (72)
==============================================================================
Number of vertices (n): 72
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                   114              4
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density1 [loops allowed]    = 0.02353395
Density2 [no loops allowed] = 0.02386541
Average Degree = 3.27777778
```
This is a directed network of 72 nodes AND 114 arcs, no loops, density is 0.02 (sparse network) and average degree (number of incoming / outgoing arcs of nodes) is 3.2.

|Distancies| 
```
Number of unreachable pairs: 4763
Average distance among reachable pairs: 2.15759
The most distant vertices: Binary Search Tree (10) and Subgraph (65). Distance is 6.
```
On average, the nodes are connected through 2 "handshakes". What is the graph diameter? Correct, it is 6. 

|Strength of ties|
```
All values of lines are equal to 1.000
```
|Degree distribution|
```
1. Input Degree Partition of N1 (72)
==============================================================================
Dimension: 72
The lowest value:   0
The highest value: 17

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0        37   51.3889        37   51.3889 Acyclic Graph
         1        15   20.8333        52   72.2222 Binary Code
         2         5    6.9444        57   79.1667 Connected Component
         3         5    6.9444        62   86.1111 Adjacent
         4         3    4.1667        65   90.2778 Cycle
         5         1    1.3889        66   91.6667 Rooted Tree
         6         1    1.3889        67   93.0556 Digraph
         7         1    1.3889        68   94.4444 Walk
         8         1    1.3889        69   95.8333 Arc
        11         1    1.3889        70   97.2222 Edge
        16         1    1.3889        71   98.6111 Graph
        17         1    1.3889        72  100.0000 Vertex
 ----------------------------------------------------------------
       Sum        72  100.0000
```
The majority of nodes (37) do not have any incoming ties, and only some have many incoming ties: edge (11), graph (16), and vertex (17). 
```
3. Output Degree Partition of N1 (72)
==============================================================================
Dimension: 72
The lowest value:  0
The highest value: 5

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0        12   16.6667        12   16.6667 Ancestor
         1        22   30.5556        34   47.2222 Adjacency Structure
         2        19   26.3889        53   73.6111 Acyclic Graph
         3        15   20.8333        68   94.4444 Arc List
         4         3    4.1667        71   98.6111 Bipartite Graph
         5         1    1.3889        72  100.0000 Loop
 ----------------------------------------------------------------
       Sum        72  100.0000
```
Many nodes (12) do not have outgoing ties, and some has 4 (3 nodes, including Bipartite Graph, but also 2 more), and 5 (Loop) outgoing ties. 

|Network degree centralization|
```
Network Input Degree Centralization = 0.21860742
Network Output Degree Centralization = 0.04721285
Network All Degree Centralization = 7.57142857
```

|Degree Assortativity |
```
Input-Input Degree Assortativity = 0.11368
Input-Output Degree Assortativity of 1. GlossTG (72)
Input-Output Degree Assortativity = -0.13566
Output-Input Degree Assortativity = 0.18711
Output-Output Degree Assortativity = 0.04904
```

|Transitivity|
```
 Watts-Strogatz Clustering Coefficient: 0.17327281
 Network Clustering Coefficient (Transitivity): 0.09512579
```
The clustering coefficient is not really high. 