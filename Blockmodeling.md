# Direct approach: Blocks - Blockmodeling on Structural and Regular Equivalence

The blue lines divide the adjacency matrix into rectangles, and these rectangles are called **blocks**. We can describe the structure of the network (within and between positions) by analyzing the blocks of the adjacency matrix.
* A block contains the cells of an adjacency matrix that belong to the cross section of one or two classes.
* A blockmodel assigns the vertices of a network to classes, and it specifies the permitted type(s) of relation within and between classes.
* A blockmodel is an efficient device for characterizing the overall structure of a network and the positions of individual vertices.
* The partition assigns vertices to equivalence classes, and it divides the adjacency matrix of the network into blocks.
* Image matrix is a simplified adjacency matrix, which is created by shrinking each class of vertices to one new vertex (entry in the matrix) and mark the block type of each cell in the new matrix, which is either complete (com) or empty (– or null) in the case of structural equivalence. 

In general, blockmodeling consists of three steps.    
1) **We specify the number of classes in the network**, for instance, two classes or positions if we hypothesize a simple core-periphery structure.   
2) **We choose the types of blocks that are permitted to occur** and, optionally, the **locations in the image matrix where they may occur**.   
3) The computer partitions the vertices into the **specified number of classes** according to the **conditions specified by the model** and, if necessary, it **chooses the final image matrix for the model**. The blockmodel is completed.

! We must have some knowledge or expectations about the network to choose an appropriate number of classes and to specify types of relations among classes that make sense.

## Blockmodeling based on Structural Equivalence    
The criterion of structural equivalence: equivalent vertices have identical rows and columns -> Adjacency matrices of networks containing structural equivalence classes have a very remarkable feature, namely, their blocks are either complete or empty (null blocks), if we disregard cells on the diagonal.
=> Structural equivalence: contains only complete and null blocks

### Application 
In the case of structural equivalence we permit only complete and empty blocks to occur and we expect one complete block (the core) and one empty block (the periphery) along the diagonal. 

1) Specify the number of classes 
2) Specify the types of blocks or relations within and between classes that are allowed 
2) The computer completes the blockmodel by searching the partition of vertices into classes that match the hypothesized image matrix best. 
If several image matrices are possible, it chooses the one that fits best. 
The error score shows how well the selected image matrix fits the network.

**1. Prepare the network**    
Select the file `world_trade.paj`    
```
Network `Imports_Manufactures` - Info   
Partition `World_system_1980` - Info    
```
Reduce the network to the clusters 1-4 (as we have done previously): 
```
Operations> Network + Partition> Extract> SubNetwork Induced by Union of Selected Clusters [classes 1–4]
```

**2. Start Blockmodeling** 
Check:
```
Network> Create Partition> Blockmodeling∗> Restricted Options [should be chosen]
Network> Create Partition> Blockmodeling∗> Short Report [should be chosen]
```

Two blockmodeling methods: 
1) searches for the best fitting partition from scratch (Random Start)
2) tries to improve an existing partition (Optimize Partition)

### Optimize 
Choose active partition (it specifies the number of equivalence classes you are looking for)        
```
4. World system_reduced (52)
==============================================================================
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1        11   21.1538        11   21.1538 Belgium /Lux.
         2        17   32.6923        28   53.8462 Argentina
         3        15   28.8462        43   82.6923 Chile
         4         9   17.3077        52  100.0000 El Salvador
 ----------------------------------------------------------------
       Sum        52  100.0000
```
Now let's go to blockmodeling: 
```
Network> Create Partition> Blockmodeling∗ - Optimize Partition - Structural Equivalence - RUN – Standard
```
Go to the Report: 
```
------------------------------------------------------------------------------
Blockmodeling using network: 2. Extracting N1 according to C1 [1-4] (52)
------------------------------------------------------------------------------
Model2 description: Structural Equivalence
------------------------------------------------------------------------------

Image matrix definition:

                   1                2                3                4
-----------------------------------------------------------------------
 1:        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 2:        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 3:        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 4:        [ -  com]        [ -  com]        [ -  com]        [ -  com]

Image matrix penalties:

                   1                2                3                4
-----------------------------------------------------------------------
 1:                1                1                1                1
 2:                1                1                1                1
 3:                1                1                1                1
 4:                1                1                1                1


Initial Image Matrix: 

         1   2   3   4
     1  com com com com
     2   -   -   -   - 
     3   -   -   -   - 
     4   -   -   -   - 

Initial Error Matrix: 

           1    2    3    4
     1    20   37   43   45
     2    36   45   51   25
     3     6   13   17   14
     4     0    0    1   13

Initial error = 366.000

Final Image Matrix: 

         1   2   3   4
     1  com com com com
     2   -   -   -   - 
     3   -   -   -   - 
     4   -   -   -   - 

Final Error Matrix: 

           1    2    3    4
     1     7   28   32   39
     2    36   50   55   28
     3     6   13   17   14
     4     0    0    1   13

Final error = 339.000
```
! By default, Pajek does not take into consideration line values, so it pays no attention to the value of imports here. 

Now we need to compare the obtained partitions - initial and done by the model:    
* Select Initial partition     
* Select New partition      
```
Partitions> Info> Cramer’s V, Rajski, Adjusted Rand Index
```
```
==============================================================================
Cramer's V, Rajski, Adjusted Rand Index
==============================================================================
Rows:    World system_reduced (52)
Columns: Optimized BlockModel [Structural Equivalence] (52)

Crosstabs
          |         1         2         3         4|      Total
---------------------------------------------------------------
         1|        10         1         0         0|         11
         2|         0        17         0         0|         17
         3|         0         0        15         0|         15
         4|         0         0         0         9|          9
---------------------------------------------------------------
     Total|        10        18        15         9|         52

Warning: 14 cells (87.50%) have expected frequencies less than 5!
         The minimum expected cell frequency is 1.56!
---------------------------------------------------------------------
Chi-Square: 148.64646465
Cramer's V: 0.97614648
--------------------------------
Rajski(C1 <-> C2): 0.90236578
Rajski(C1 -> C2): 0.95213980
Rajski(C1 <- C2): 0.94524024
--------------------------------
Adjusted Rand Index: 0.94613406
--------------------------------
```

### Random start 

The second method searches for the best fitting partition without taking into account an initial partition provided by the user of the program. 
```
Network> Create Partition> Blockmodeling∗ - Random start - Structural Equivalence - 4 clusters - RUN – Standard
```
Result: improvement! 

```
Blockmodeling using network: 2. Extracting N1 according to C1 [1-4] (52)
------------------------------------------------------------------------------
Model2 description: Structural Equivalence
------------------------------------------------------------------------------

Image matrix definition:

                   1                2                3                4
-----------------------------------------------------------------------
 1:        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 2:        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 3:        [ -  com]        [ -  com]        [ -  com]        [ -  com]
 4:        [ -  com]        [ -  com]        [ -  com]        [ -  com]

Image matrix penalties:

                   1                2                3                4
-----------------------------------------------------------------------
 1:                1                1                1                1
 2:                1                1                1                1
 3:                1                1                1                1
 4:                1                1                1                1


Final Image Matrix: 

         1   2   3   4
     1  com com com com
     2  com com  -  com
     3   -   -   -   - 
     4   -   -   -   - 


Final Error Matrix: 

           1    2    3    4
     1     0    2   11    6
     2     8    6   25   39
     3     9    3   51   30
     4    10   12   28   41

Final error = 281.000
```
Procedure makes and image matrix, where countries of class 2 export miscellaneous manufactures
of metal to all other countries except for the countries in class 3, whereas class 1 countries export to all other countries. 
Countries of classes 3 and 4 are just importing and not exporting miscellaneous manufactures of metal.     

## Blockmodeling based on Regular Equivalence

Structural equivalence requires that equivalent actors have **the same neighbors**. In several applications of social network analysis, this criterion is too strict because it does not cluster actors who fulfill the same role in different locations, for instance, teachers at different universities who have different students, so they have ties with similar people but not with the same people.

Vertices that are **regular equivalent** do not have to be connected to the same vertices, but **they have to be connected to vertices in the same classes**.

* A regular block contains at least one arc in each row and in each column.
* Structural equivalence is a special kind of regular equivalence, or regular equivalence is more general than structural equivalence.

Instead of using a particular type of equivalence to define the block types that are allowed, we may use **any combination of permitted block types** to characterize a network by specifying the type(s) allowed for each individual block. This is known as **generalized blockmodeling**. 

### Application 

* Structural Equivalence: each block must be either complete (com) or empty (null). 
* Regular equivalence: each block must be either complete, empty, or regular. 
> The user has no control over the location of complete, empty, and regular blocks in the image matrix. 

* Generalized blockmodeling: the possibility of specifying (and fixing) the equivalence type of each block in the image matrix. 

**Prepare the files:**     
File `student_government.paj`     
```
Network - Info    
Partition - Info     
````
```
1. student_government.clu (11)
==============================================================================
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1         3   27.2727         3   27.2727 advisor1
         2         7   63.6364        10   90.9091 minister1
         3         1    9.0909        11  100.0000 pminister
 ----------------------------------------------------------------
       Sum        11  100.0000
```
Based on the formal information about network, we can create the image matrix and count the number of errors in each block (the error matrix), where class 1 contains the prime minister, class 2 contains the ministers, and the advisors are grouped in class 3. This is the solution with the formal roles as equivalence classes. The final error is 8.    
![image](https://user-images.githubusercontent.com/40298662/216064348-6131278d-24bd-4bd0-9f33-c68f3b2d454f.png)

> The student government discussion network is an example of a ranked structure that entails a particular location of block types. In a ranked structure, actors are supposed to choose up. If the ranks are ordered such that the highest rank is in the first rows (and columns) and the lowest rank occupies the last rows (and columns), we should not encounter choices in the blocks above the diagonal of the matrix because they would point from a higher rank (rows) toward a lower rank (columns). Indeed, we find empty (null) blocks only above the diagonal in the image matrix of the student government network, which is a general property of a ranked structure.

### Regular equivalence
```
Network> Create Partition> Blockmodeling∗> Random Start - Regular Equivalence [3 classes] 
```
```
------------------------------------------------------------------------------
Blockmodeling using network: 3. student_government.net (11)
------------------------------------------------------------------------------
Model2 description: Regular Equivalence
------------------------------------------------------------------------------

Image matrix definition:

                   1                2                3
------------------------------------------------------
 1:    [ -  com reg]    [ -  com reg]    [ -  com reg]
 2:    [ -  com reg]    [ -  com reg]    [ -  com reg]
 3:    [ -  com reg]    [ -  com reg]    [ -  com reg]
Image matrix penalties:
                   1                2                3
------------------------------------------------------
 1:                1                1                1
 2:                1                1                1
 3:                1                1                1

Final Image Matrix (for the first obtained solution): 
         1   2   3
     1  reg reg  - 
     2   -  reg  - 
     3  com  -   - 

Final Error Matrix (for the first obtained solution): 
           1    2    3
     1     0    0    0
     2     5    0    0
     3     2    0    0

Final error = 7.000 (6 solutions)
```
The solutions are presented as **Partitions** in the main Pajek window. We find 6 solutions with 7 errors (under regular equivalence with 3classes and 1000 of repetitions). It has the disadvantage that a choice must be
made among seven alternative solutions.     

### Generalized Blockmodeling 
Generalized blockmodeling offers the possibility of specifying (and fixing) the equivalence type of each block in the image matrix. For example, we may want to test whether a regular equivalence blockmodel matches the student government discussion network with three classes in which each class advises higher classes (if any) and all except the lowest class advise members in their own class. We can set up such model. 
```
Network> Create Partition> Blockmodeling∗> Random Start - User defined
```
Use the following options: 
![image](https://user-images.githubusercontent.com/40298662/216060867-31c772c4-4201-45ca-9038-519412104658.png)

Now let's look at the results:     
```
------------------------------------------------------------------------------
Blockmodeling using network: 3. student_government.net (11)
------------------------------------------------------------------------------
Model2 description: User Defined
------------------------------------------------------------------------------

Image matrix definition:

                   1                2                3
------------------------------------------------------
 1:            [reg]            [ - ]            [ - ]
 2:            [reg]            [reg]            [ - ]
 3:            [reg]            [reg]            [ - ]

Image matrix penalties:

                   1                2                3
------------------------------------------------------
 1:                1                1                1
 2:                1                1                1
 3:                1                1                1

Final Image Matrix (for the first obtained solution): 
         1   2   3
     1  reg  -   - 
     2  reg reg  - 
     3  reg reg  - 

Final Error Matrix (for the first obtained solution): 
           1    2    3
     1     0    3    0
     2     0    0    3
     3     0    0    1

Final error = 7.000 (2 solutions)
```
* Can save as MDL (model) File (to be used later) 

The following **strategy for exploratory blockmodeling** is advised: 
(1) use the results of other analyses and theoretical considerations to assemble an image matrix; 
(2) try stricter blockmodels and block types first (structural equivalence is more strict than regular equivalence); 
(3) try a smaller number of classes first. Select the blockmodel with the lowest error score, but if a model with a slightly higher error score yields a single solution that is easy to interpret, you should prefer the latter.
> Blockmodeling is used for hypothesis testing rather than exploration.