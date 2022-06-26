## Cuts and Islands 
[Vlado`s Lecture 6. Cohesion](http://vladowiki.fmf.uni-lj.si/lib/exe/fetch.php?media=ru:hse:rnet18:pdf:rnet5.pdf)   

### Link cut
at first look at line values
```
[Open network]
Network - Info - Line values [write the number of clusters to which you`d like to split the line values]
```
choose treshold, and then go:
```
Network - Create new network - Transform - Remove - Lines with value - Lower than [treshold]
```

## Islands 
### Islands for 1-mode networks 
### Islands for 2-mode networks 
```
[Open Network]
Network - Create partititon - Islands - Generate networks with islands
Network - Create partititon - Islands - Line Weights [minimum and maximum numbers of nodes in isands] 
```
## Extract subnetwork from 1-mode network using partition 
choose any network
choose its partition
Operations - Network + Partition - Extract - SubNetwork Induced by Union of selected clusters [choose cluster you want]

## Extract subnetwork from 2-mode network using partition 

[open file WA.net] (in directory)
info 
```
==============================================================================
Info on 2-Mode Network 1. C:\Mail.Ru Cloud\ANR HSE\ANR Projects\Biopolitics\Data\WA.net [2-Mode] (153786)
==============================================================================
Number of vertices (n): 153786
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                106276              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                821              0
----------------------------------------------------------
2-Mode Network: Rows=104496, Cols=49290
```
[open file DC.clu]
info 
```
Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0    101214   96.8592    101214   96.8592         1
         1      3282    3.1408    104496  100.0000         4
 ----------------------------------------------------------------
       Sum    104496  100.0000
```
Make constant partition with the number of nodes in the 2nd mode (49290) (value = 1)
Partition - Create constant partition [Dimension = 49290, Constant = 1]
Open    
DC.clu as 1st partition     
Constant partition - 2nd partition    
Partition - Fuse partitions
```
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0    101214   65.8148    101214   65.8148 MALCOLM_J(1982):
         1      3282    2.1341    104496   67.9490 LANE_C(2018)98:343
         2     49290   32.0510    153786  100.0000 LANE_C
 ----------------------------------------------------------------
       Sum    153786  100.0000
```
Extract subnetwork according to partition
[Choose WA]
[Choose Fusion of 2 partitions]
Operations - Network + Partition - Extract - SubNetwork Induced by Union of selected clusters [1-*]
[select resulted network]
Network - 2-mode networks - Partition into 2 modes
```
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         1      3282    6.2429      3282    6.2429         1
         2     49290   93.7571     52572  100.0000      3283
 ----------------------------------------------------------------
       Sum     52572  100.0000
```
Binarize this partition:
Partitin - Binarise partition [1] (choose cluster which should be attributed to 1 in resulted partition, all other clusters will be attributed to 0)
```
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     49290   93.7571     49290   93.7571      3283
         1      3282    6.2429     52572  100.0000         1
 ----------------------------------------------------------------
       Sum     52572  100.0000
```
Count Input degree partition of a previously resulted (sub)network
```
Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     49379   93.9264     49379   93.9264 LANE_C(2018)98:343
         1      2342    4.4548     51721   98.3813 LANE_C
         2       495    0.9416     52216   99.3228 GRIFFIN_R
         3       154    0.2929     52370   99.6158 WALTERS_W
         4        67    0.1274     52437   99.7432 TURDA_M
         5        49    0.0932     52486   99.8364 KRAFTL_P
         6        30    0.0571     52516   99.8935 HARDT_M
         7        19    0.0361     52535   99.9296 NEGRI_A
         8         9    0.0171     52544   99.9467 EVANS_B
         9         8    0.0152     52552   99.9620 COOPER_M
        10         5    0.0095     52557   99.9715 LEMKE_T
        11         2    0.0038     52559   99.9753 ROSE_N
        12         3    0.0057     52562   99.9810 ESPOSITO_R
        14         2    0.0038     52564   99.9848 AGAMBEN_G
        15         1    0.0019     52565   99.9867 GROVE_K
        16         2    0.0038     52567   99.9905 MINCA_C
        17         1    0.0019     52568   99.9924 ANDERSON_B
        21         1    0.0019     52569   99.9943 PETERSON_S
        23         1    0.0019     52570   99.9962 SOMIT_A
        25         1    0.0019     52571   99.9981 DILLON_M
        29         1    0.0019     52572  100.0000 FOUCAULT_M
 ----------------------------------------------------------------
       Sum     52572  100.0000
```
Partitions - Max (First, Second)
```
   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0     46097   87.6836     46097   87.6836 MALCOLM_J
         1      5624   10.6977     51721   98.3813 LANE_C(2018)98:343
         2       495    0.9416     52216   99.3228 GRIFFIN_R
         3       154    0.2929     52370   99.6158 WALTERS_W
         4        67    0.1274     52437   99.7432 TURDA_M
         5        49    0.0932     52486   99.8364 KRAFTL_P
         6        30    0.0571     52516   99.8935 HARDT_M
         7        19    0.0361     52535   99.9296 NEGRI_A
         8         9    0.0171     52544   99.9467 EVANS_B
         9         8    0.0152     52552   99.9620 COOPER_M
        10         5    0.0095     52557   99.9715 LEMKE_T
        11         2    0.0038     52559   99.9753 ROSE_N
        12         3    0.0057     52562   99.9810 ESPOSITO_R
        14         2    0.0038     52564   99.9848 AGAMBEN_G
        15         1    0.0019     52565   99.9867 GROVE_K
        16         2    0.0038     52567   99.9905 MINCA_C
        17         1    0.0019     52568   99.9924 ANDERSON_B
        21         1    0.0019     52569   99.9943 PETERSON_S
        23         1    0.0019     52570   99.9962 SOMIT_A
        25         1    0.0019     52571   99.9981 DILLON_M
        29         1    0.0019     52572  100.0000 FOUCAULT_M
 ----------------------------------------------------------------
       Sum     52572  100.0000
```
[Choose network]
[Choose partitions]
Operations - Network + Partition - Extract subnetwork 
```
==============================================================================
Info on 2-Mode Network 12. WAr [1-*] (6475)
==============================================================================
Number of vertices (n): 6475
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                  5062              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                821              0
----------------------------------------------------------
2-Mode Network: Rows=3282, Cols=3193
```


## Islands approach 
The networks should be valued. 
```
Network -- Create Partition -- Islands -- Line Weights 
Minimum and maximum sizes of islands [2,70]
```
The command
```  
Generate network with islands
```
produces the new network containing all vertices and only the lines that define islands. We remove the vertices that don't belong to islands: 
```
[New network] Degree partition
Operations -- Network + Partition -- Extract -- SubNetwork Induced by the Union of Selected Clusters
```
Obtained network contains only part of the original networks. Create subpartiton for industrical categories and subvector of capital
```
[Choose Industrical categories partition as 1st]
[Choose Islands partition as 2nd partition] 
Partitions -- Extract SubPartition (2nd from 1st) 

[Choose Capital vector] 
[Choose Islands partition]
Operations -- Vector + Partition -- Extract SubVector 
```

Draw it. 
```
Export -- 2D -- SVG -- Line values -- Nested Classes
[accept the default number of classes suggested in the dialog box] 
```