# Seminar 5. Two-mode networks
Let us look how to work with two-mode networks in Pajek - create, analyze, and multiply, making standard one-mode networks based out of them. We will need a new network:       
[Data](http://mrvar.fdv.uni-lj.si/sola/info4/uvod/net/data.zip)     
Download the file (you can further need the examples of other networks) and find network `DAVIS.net`. 

## Two-mode networks: data input format 
Notice how we capture the information that the network is a two-mode network:
```
*Vertices 32 18 [the first number is the total number of nodes, the second is the number of nodes in the first dataset] 
1 "EVELYN" [from here to 18 women are represented] 
2 "LAURA"
3 "THERESA"
4 "BRENDA"
5 "CHARLOTTE"
6 "FRANCES"
7 "ELEANOR"
8 "PEARL"
9 "RUTH"
10 "VERNE"
11 "MYRNA"
12 "KATHERINE"
13 "SYLVIA"
14 "NORA"
15 "HELEN"
16 "DOROTHY"
17 "OLIVIA"
18 "FLORA"
19 "E1" [from here, the events are listed] 
20 "E2"
21 "E3"
22 "E4"
23 "E5"
24 "E6"
25 "E7"
26 "E8"
27 "E9"
28 "E10"
29 "E11"
30 "E12"
31 "E13"
32 "E14"
```
Basic information about the network: we get it in the standard way through `Info` (it is said that the network is a two-mode, and rows (rows) and columns (cols) are shown - the network is represented as a matrix):
```
Info on 2-Mode Network 1. C:\Users\d_mal\YandexDisk-dmaltseva@hse.ru\Майнор\Рабочие файлы\Майнор год 2\Майнор_Семинары_2022\Seminar 10 - Pajek\data\DAVIS.NET [2-Mode] (32)
==============================================================================
2-Mode Network.
Number of vertices (n): 32
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                     0             93
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------
2-Mode Network: Rows=18, Cols=14
Density [2-Mode] = 0.36904762
Average Degree = 5.81250000
```
## Two-mode network analysis
Usually, the approach to the analysis of two-mode networks is that we build one-mode networks based on them and analyze them using standard methods. However, there are also algorithms specially designed for the analysis of 2-mode networks. Let's consider some of them. 

**Eigen-vector approach**    
A variant of the analysis of 2-mode networks based on the idea of hubs and authorities proposed by Kleinberg for studying sites on the Internet:
```
According to this approach, there are two main types of web pages useful for finding information. Authoritative sources of information on a topic are called **authorities** (for example, if we want to know about leukemia, this is the National Cancer Institute's leukemia page). On the other hand, there are many pages on the Internet that are hand-crafted lists of links to authoritative web pages on a particular topic. These pages are not themselves authoritative sources of information on a particular topic, but are collections that someone interested in this topic created and can be defined as **hubs**. The proposed approach is to use **hub pages** to discover **authoritative pages**.
A good hub points to many good authorities, a good authority is the one that is pointed by many hubs. Thus, the definition of hubs and authorities is carried out iteratively.
```
For a two-mode network, the value of the vector (x, y) is determined by the links of `y` to all `x`, and of `x` to all `y`. For calculation we use:
```
Network/2-Mode Network/Important Vertices
```
We specify 5 and 5 for our network, and get:
```
1. Important vertices of N1 (32, R=5, C=5)
==============================================================================
Dimension: 32
The lowest value:  0
The highest value: 2

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0        22   68.7500        22   68.7500 CHARLOTTE
         1         5   15.6250        27   84.3750 EVELYN
         2         5   15.6250        32  100.0000 E5
 ----------------------------------------------------------------
       Sum        32  100.0000
```
Then we can calculate `Indegree` for the nodes and visualize through `Draw - Network + First Partition + First Vector` - we see that the nodes that fell into separate groups really differ in the strength of the connection.

<img width="957" alt="2022-12-01" src="https://user-images.githubusercontent.com/40298662/204919400-0ea49f2b-bfca-4e45-8bec-4a4ee827af44.png">      
 
**2-mode cores**     
2-mode cores `(p,q)-core`is a maximum subgraph in a 2-mode network, where the `degree` value for the nodes in one mode is less than the threshold value `p`, and the `degree` value for nodes in the other mode is less than the threshold value `q`. The procedure for calculating the (p,q)-core is similar to the usual procedure for finding cores: we iteratively remove all vertices of degree less than `p` from the first set, and all vertices of degree less than `q` from the second set, until no node can be removed. You can use the following commands:
```
Network/2-Mode Network/Core/2-Mode/Core Review [min degree - 2 в каждом множестве / наборе узлов] 
Network/2-Mode Network/Core/2-Mode/2-Mode Border
```
Result: 
```
2-Mode Core Review 
==============================================================================
 Working...
-----------------------------------------
      k1      k2   #Rows   #Cols   #Comp 
-----------------------------------------
       2       2      18      14       1
       2       3      18      14       1
       2       4      18      12       1
       2       5      16       8       1
       2       6      16       8       1
       2       7      16       6       1
       2       8      16       5       1
       2       9      14       3       1
       3       2      16      14       1
       3       3      16      13       1
       3       4      16      11       1
       3       5      16       8       1
       3       6      16       8       1
       3       7      15       6       1
       4       2      15      14       1
       4       3      15      13       1
       4       4      15      11       1
       4       5      14       8       1
       4       6      13       7       1
       5       2       8      14       1
       5       3       8      13       1
       5       4       8      10       1
       6       2       8      14       1
       6       3       8      13       1
       7       2       7      14       1
       7       3       4       8       1
-----------------------------------------
 Time spent:  12:00:00 am
```
```
2-Mode Core Border
==============================================================================
 Working...
---------------------------------
      k1      k2   #Rows   #Cols 
---------------------------------
       0      14      18       1
       1      14      14       1
       8       0       3      14
       8       1       3      14
       2       9      14       3
       3       7      15       6
       7       2       7      14
       4       6      13       7
       7       3       4       8
       5       4       8      10
---------------------------------
 ...and table sorted on k1       
---------------------------------
      k1      k2   #Rows   #Cols 
---------------------------------
       0      14      18       1
       1      14      14       1
       2       9      14       3
       3       7      15       6
       4       6      13       7
       5       4       8      10
       7       2       7      14
       7       3       4       8 ** выбираем для примера **
       8       0       3      14
       8       1       3      14
---------------------------------
 Time spent:  12:00:00 am
```
`k` shows the bounds for each mode, and Rows and Cols show the number of nodes in the resulting first and second modes (for example, with 8 and 1 tresholds, there will be 3 nodes in the first set and 14 nodes in the second).
After looking at these distributions, we can choose the option we need. In the command below we specify `min degree` in the First Mode and in the Second Mode. 
```
Network/2-Mode Network/Core/2-Mode/2-Mode 
```
For example, we choose 7 and 3, and get partition: 
```
7. 2-Mode Core Partition [7,3] of N1 (32)
==============================================================================
Dimension: 32
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0        20   62.5000        20   62.5000 CHARLOTTE
         1        12   37.5000        32  100.0000 EVELYN
 ----------------------------------------------------------------
       Sum        32  100.0000
```
If we extract network according to clister 1 (`Operations - Network + Partition - Extract - Subnetwork induced by the Union of Selected Clusters`), we get network of 12 nodes with 4 and 8 nodes in 1st and 2nd modes.      

<img width="824" alt="2022-12-01 (2)" src="https://user-images.githubusercontent.com/40298662/204926367-a5be63ed-5402-413b-b2bb-c4114cc8ee31.png">

Since there is no mode division in the new network, it is useful to make:      
```
Network - 2-mode Network - Partition into 2 modes 
```
Result:     
```9. 2-Mode partition of N7 (12)
==============================================================================
Dimension: 12
The lowest value:  1
The highest value: 2

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1         4   33.3333         4   33.3333 EVELYN
         2         8   66.6667        12  100.0000 E1
 ----------------------------------------------------------------
       Sum        12  100.0000
```

**k-rings**  

A **k-ring** is a simple closed chain of length k. Using the k-rings approach, we can define link weights as the number of different k-rings containing a link e ∈ E. Higher weights represent more densely connected parts of the network. There are no 3-rings in a two-mode network. The densest substructures are complete 2-mode subgraphs containing 4-rings.    
* Undirected: 
```
Network/Create New Network/with Ring Counts stored as line values / 4-Rings/Undirected
```
Result: 
```
 389 Undirected 4-rings found.
 Time spent:  12:00:00 
```
Also pay attention to the line weights (in the original network, all links = 1) - they are distributed from 2 to 35.

* Directed: 
```
Network/Create New Network/with Ring Counts stored as line values /4-Rings/Directed` [here we may need to transform edges to arcs] 
```
Types of directed 4-rings:    
<img width="308" alt="2022-12-01 (3)" src="https://user-images.githubusercontent.com/40298662/204929510-64953f0f-c05c-4816-b710-a50efdf902ce.png">      
We can use `line cut` or `Islands approach`, to extract components based on the calculated line weight.

### 2-mode to 1-mode trough network multiplication

In order to get a single-modal network, you need to multiply the network by itself. To do this, the original network needs to be transposed:
```
Network - 2-mode Network - Transpose 2-mode
```
Information on the transposed network is mirror information on the original network:     
```
Info on 2-Mode Network 2. Transpose of N1 [2-Mode] (32)
==============================================================================
2-Mode Network.
Number of vertices (n): 32
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                     0             93
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------
2-Mode Network: Rows=14, Cols=18 [здесь видим изменившееся количество узлов в обоих наборах] 
Density [2-Mode] = 0.36904762
Average Degree = 5.81250000
```

Original network - Women x Events (W x E), transposed - Events x Women (E x W). Accordingly, to get a 1-mode network of connected events EE, we multiply EW x WE, and to get a 1-mode network of connected women WW = WE x EW.   

**Events network EE**: 
```
ChooseTranspose of N1 [2-Mode] as 1st
Choose DAVIS.net as 2nd 
Networks - Multiply Networks - [Result is a 1-mode network? - Yes] 
```
Resulting network:
```
Multiplying N2 * N1 [1-Mode] (14)
==============================================================================
Number of vertices (n): 14
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1             14              0
Number of lines with value#1            132              0
----------------------------------------------------------
Total number of lines                   146              0
----------------------------------------------------------
Number of loops                          14              0
Number of multiple lines                  0              0
----------------------------------------------------------
Density [loops allowed] = 0.74489796
Average Degree = 20.85714286
```

**Women network WW**: 
```
Choose DAVIS.net as 1st
Choose Transpose of N1 [2-Mode] as 2nd
Networks - Multiply Networks - [Result is a 1-mode network? - Yes] 
```
Resulting network:
```
==============================================================================
4. Multiplying N1 * N2 [1-Mode] (18)
==============================================================================
Number of vertices (n): 18
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1             84              0
Number of lines with value#1            212              0
----------------------------------------------------------
Total number of lines                   296              0
----------------------------------------------------------
Number of loops                          18              0
Number of multiple lines                  0              0
----------------------------------------------------------
Density [loops allowed] = 0.91358025
Average Degree = 32.88888889
```

## HW 5 
Use data on [Cities and services](http://vlado.fmf.uni-lj.si/pub/networks/data/2mode/cities.zip) to construct 1-mode networks out of 2-mode networks. Some information about these data:
```
These data consist of the distribution of offices for 46 'global' advanced producer service firms over 55 world cities. Global firms are defined by having offices in at least 15 different cities. World cities are from the GaWC inventory of world cities (see [GaWC Research Bulletin 6](https://github.com/Daria-Maltseva/pajek/wiki/rb/rb6.html)). Service values for a firm in a city are given as 3, 2, 1 or 0 as defined in [Data Set 4](https://github.com/Daria-Maltseva/pajek/wiki/sem5/da4.html).
The data used is from Data Set 6 from the GaWC Research Group and Network (http://www.lboro.ac.uk/gawc/). It was created by P.J. Taylor and D.R.F. Walker as part of their project "[World City Network: Data Matrix Construction and Analysis](https://github.com/Daria-Maltseva/pajek/wiki/projects/project7.html)" and is based on primary data collected by J.V. Beaverstock, R.G. Smith and P.J. Taylor (ESRC project "[The Geographical Scope of London as a World City](https://github.com/Daria-Maltseva/pajek/wiki/projects/project2.html)" (R000222050))
```
First, look at the information: 
```
==============================================================================
Info on 2-Mode Network 1. C:\Users\d_mal\YandexDisk-dmaltseva@hse.ru\Курсы Сетевой анализ\2024_Сетевой анализ Бакалавриат 4 курс\SNA Bachelors_2024\Seminars\Seminar 5\cities\da6+.net [2-Mode] (101)
==============================================================================
2-Mode Network.
Number of vertices (n): 101
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0            752
Number of lines with value#1              0            590
----------------------------------------------------------
Total number of lines                     0           1342
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=55, Cols=46
Density [2-Mode] = 0.53043478
Average Degree = 26.57425743
```
Number of cities is 55, and number of service companies is 46. 

### Network of cities 
For clarification, let's call this network CS, where C is the cities as rows and S is the services. 
To make a network of CC, we need: 
CS x (CS)T (T means transposed) = CS x SC = CC 

```
Network - Transpose
Choose original network as 1st 
Choose transposed network as 2nd
Networks - Multiply networks 
```
For better visualization: 
```
Size of lines / arrows - make smaller 
Network - Create new network - Transform - Sort lines - Line values - Ascending 
```
But we still have a highly connected network:
<img width="945" alt="image" src="https://github.com/Daria-Maltseva/pajek/assets/40298662/98b4019a-50ec-47b2-b4f5-d6839b17d3ab">

We should use some procedures to reduce the network, such as line cut, islands approach, etc.      
Making line cut at the level 100 produces the following network of 23 nodes: 
<img width="944" alt="image" src="https://github.com/Daria-Maltseva/pajek/assets/40298662/294d0d9e-310b-4393-acca-ecc3c36f9361">


### Network of service companies 
The procedure of multiplication is the same, but the order is different: 
```
Choose transposed network as 1st
Choose original network as 2nd 
Networks - Multiply networks 
```
Again, it will result in a highly connected network with the density = 1, and we need to reduce it. I removed loops and removed all line values less than 100. It resulted in a network of 22 nodes. 
<img width="945" alt="image" src="https://github.com/Daria-Maltseva/pajek/assets/40298662/5495c2fd-f473-45e8-9289-cc12c2610bce">
