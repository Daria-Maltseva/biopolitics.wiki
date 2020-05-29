# Keywords for journals    

We use normalized `JKn` network (based on reduced nets):      
WJ norm transp * WK norm    
  
`WJr simplif` 
```
==============================================================================
Info on 2-Mode Network 3. C:\Mail.Ru Cloud\ANR HSE\ANR Projects\Biopolitics\Data\WJr simplif.net [2-Mode] (4487)
==============================================================================
Number of vertices (n): 4487
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                  3317              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=3282, Cols=1205
```
WJr - Normalize - norm2.mcr (specify the number of rows = works) 
```
==============================================================================
Info on 2-Mode Network 4. Normalized network N (4487)
==============================================================================
Number of vertices (n): 4487
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1           3247              0
Number of lines with value#1             70              0
----------------------------------------------------------
Total number of lines                  3317              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=3282, Cols=1205
Density [2-Mode] = 0.00083873
Average Degree = 1.47849343
```    
WJr - Transpose 2-mode     

`WKr simplif normal` 
```
==============================================================================
Info on 2-Mode Network 2. C:\Mail.Ru Cloud\ANR HSE\ANR Projects\Biopolitics\Data\WKr simplif normal.net [2-Mode] (10916)
==============================================================================
Number of vertices (n): 10916
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              6              0
Number of lines with value#1          40429              0
----------------------------------------------------------
Total number of lines                 40435              0
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=3282, Cols=7634
```
WJr norm transp as first     
WJK norm as second     
Multiply networks    
`JKn`
```
==============================================================================
Info on 2-Mode Network 6. JKn (8839)
==============================================================================
Number of vertices (n): 8839
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1              0              3
Number of lines with value#1              0          33684
----------------------------------------------------------
Total number of lines                     0          33687
----------------------------------------------------------
Number of loops                           0              0
Number of multiple lines                  0              0
----------------------------------------------------------

2-Mode Network: Rows=1205, Cols=7634
```

## Keywords extraction 
Ilya made partition for 1205 journals: 
```
4. C:\Mail.Ru Cloud\ANR HSE\ANR Projects\Biopolitics\Analysis\Journal_five_groups_NEW.clu (1205)
==============================================================================
Dimension: 1205
The lowest value:  0
The highest value: 5

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0      1170   97.0954      1170   97.0954         1
         1         3    0.2490      1173   97.3444        85
         2        11    0.9129      1184   98.2573        19
         3        12    0.9959      1196   99.2531         3
         4         4    0.3320      1200   99.5851        86
         5         5    0.4149      1205  100.0000        13
 ----------------------------------------------------------------
       Sum      1205  100.0000
```
1 - Medical group
2 - Geography 
3 - Sociology and Anthropology 
4 - Anthropology + Medical and Health studies 
5 - Philosophy 

### Medical group - 1 
`Journal_five_groups_NEW.clu`       
Partition - Binarize Partition (mean "Select only journals belonging to a given group") [1]
```
5. Binarized C4 [1] (1205)
==============================================================================
Dimension: 1205
The lowest value:  0
The highest value: 1

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0      1202   99.7510      1202   99.7510         1
         1         3    0.2490      1205  100.0000        85
 ----------------------------------------------------------------
       Sum      1205  100.0000
```
Constant partiton with 7634 with 1 (as JK 2-Mode Network: Rows=1205, Cols=7634)         
Binarized - 1st     
Constant - 2nd     
Fuse patitions    
```
7. Fusion of C5 and C6 (8839)
==============================================================================
Dimension: 8839
The lowest value:  0
The highest value: 2

Frequency distribution of cluster values:

   Cluster      Freq     Freq%   CumFreq  CumFreq% Representative
 ----------------------------------------------------------------
         0      1202   13.5988      1202   13.5988 *****
         1         3    0.0339      1205   13.6328 SOC SCI MED
         2      7634   86.3672      8839  100.0000 desire
 ----------------------------------------------------------------
       Sum      8839  100.0000
```
Select JK network     
Operations - Extract 1-*     
this network should be used later  

Input WEIGHTED degree vector     
Partition     
Vecor+Partition - Extract (take out) 2 (extracted the values for K part) 

To get labels we need to complete this with vector
Constant vector of 0 of set A (size of cluster that we search for)
Constant vector [3, 0]     
Choose this constant vector     
Extracted vector      
Fuse vectors

Vector - Info - we can see the labels (most important keywords for certain group)
```
      Rank    Vertex                       Value   Id
--------------------------------------------------------
         1         8                      2.6364   biopolitic
         2        55                      1.0186   health
         3       114                      0.7685   life
         4      1819                      0.5769   asia
         5        59                      0.5323   public
         6       265                      0.5050   biopower
         7       963                      0.4876   cell
         8       378                      0.4863   population
         9       660                      0.3472   medicalization
        10       367                      0.3426   disease
        11       291                      0.3422   science
        12       207                      0.3333   introduction
        13      5805                      0.3333   advance
        14       305                      0.3272   medicine
        15      1714                      0.3220   stem
        16       112                      0.3204   body
        17        97                      0.3185   state
        18        65                      0.3182   politics
        19      1782                      0.3150   bioeconomy
        20       689                      0.2917   crime
        21       774                      0.2869   analysis
        22        96                      0.2865   production
        23      1087                      0.2837   risk
        24       992                      0.2770   practice
        25        37                      0.2524   biopolitical
        26        67                      0.2484   education
        27        83                      0.2383   work
        28       142                      0.2381   governance
        29       566                      0.2303   china
        30        86                      0.2302   social
        31       335                      0.2191   post
        32       891                      0.2181   blood
        33       433                      0.2159   century
        34       219                      0.2101   psychiatry
        35       134                      0.1991   policy
        36       960                      0.1937   brazil
        37      1040                      0.1917   common
        38      3967                      0.1880   experimental
        39       884                      0.1880   singapore
        40      5974                      0.1880   developmental
        41      1665                      0.1870   regulation
        42       383                      0.1678   perspective
        43      7441                      0.1667   corporealize
        44      3556                      0.1667   labyrinth
        45      3555                      0.1667   dangerousness
        46      7047                      0.1667   bioinformatic
        47      3192                      0.1667   bring
        48      6148                      0.1667   sequence
        49       382                      0.1667   datum
        50      2908                      0.1667   criminal
```
 
### Geography - 2 
`Journal_five_groups_NEW.clu`       
Partition - Binarize Partition [2]    
Constant partiton with 7634 with 1          
Binarized - 1st     
Constant - 2nd     
Fuse patitions    

Select JK network     
Operations - Extract 1-* (7645 nodes, this network should be used later) 

Input WEIGHTED degree vector     
Partition     
Vecor+Partition - Extract (take out) 2 (extracted the values for K part) 

To get labels we need to complete this with vector
Constant vector of 0 of set A (size of cluster that we search for)
Constant vector [11, 0]     
Choose this constant vector     
Extracted vector      
Fuse vectors

Vector - Info - we can see the labels (most important keywords for certain group)
```
      Rank    Vertex                       Value   Id
         1        16                     12.7779   biopolitic
         2        76                      7.3100   geography
         3        73                      5.8501   politics
         4       384                      4.9451   security
         5        78                      4.8384   space
         6       122                      4.6927   life
         7       105                      3.3051   state
         8       124                      2.8877   geopolitics
         9       276                      2.8133   war
        10       125                      2.4287   border
        11       381                      1.9979   governmentality
        12       564                      1.9839   citizenship
        13        59                      1.9673   power
        14       120                      1.9014   body
        15       760                      1.6663   borders
        16       399                      1.6252   sovereignty
        17       150                      1.5931   governance
        18       127                      1.5029   political
        19        44                      1.4102   foucault
        20       351                      1.4069   terror
        21       273                      1.3752   biopower
        22       342                      1.3404   human
        23       155                      1.3222   neoliberalism
        24       437                      1.2213   climate
        25       251                      1.1654   animal
        26        63                      1.1407   health
        27        13                      1.1395   future
        28       118                      1.1299   race
        29       147                      1.1294   city
        30       129                      1.1097   violence
        31       294                      1.0677   world
        32        45                      1.0536   biopolitical
        33       436                      1.0478   change
        34       480                      0.9814   camp
        35       756                      0.9668   mobility
        36      1132                      0.9594   technology
        37       573                      0.9527   migration
        38       819                      0.9111   refugee
        39       497                      0.9101   rights
        40       386                      0.8987   population
        41       822                      0.8862   asylum
        42       292                      0.8776   territory
        43        64                      0.8611   govern
        44        99                      0.8608   urban
        45        85                      0.8524   affect
        46       347                      0.8302   exception
        47       142                      0.8290   policy
        48      1245                      0.8149   europe
        49       572                      0.8093   economy
        50        87                      0.7880   identity
Sum (all values):                       263.5000
```
### Sociology and Anthropology - 3 
`Journal_five_groups_NEW.clu`       
Partition - Binarize Partition [3]    
Constant partiton with 7634 with 1          
Binarized - 1st     
Constant - 2nd     
Fuse patitions    

Select JK network     
Operations - Extract 1-* (7646 nodes, this network should be used later) 

Input WEIGHTED degree vector     
Partition     
Vecor+Partition - Extract (take out) 2 (extracted the values for K part) 

To get labels we need to complete this with vector
Constant vector of 0 of set A (size of cluster that we search for)
Constant vector [12, 0]     
Choose this constant vector     
Extracted vector      
Fuse vectors

Vector - Info - we can see the labels (most important keywords for certain group)
```
      Rank    Vertex                       Value   Id
         1        17                     28.4375   biopolitic
         2        74                      5.6076   politics
         3       385                      5.0072   security
         4       123                      4.5770   life
         5        45                      3.8036   foucault
         6       128                      3.3045   political
         7      1096                      3.1847   risk
         8        46                      3.1052   biopolitical
         9       277                      3.0280   war
        10       382                      2.8113   governmentality
        11      1773                      2.5417   teaching
        12        60                      2.5342   power
        13       106                      2.4016   state
        14       300                      1.9723   science
        15       130                      1.7947   violence
        16      1119                      1.7335   disaster
        17       541                      1.7237   global
        18       156                      1.6980   neoliberalism
        19       573                      1.6255   economy
        20        14                      1.5204   future
        21       119                      1.5014   race
        22        90                      1.4454   gender
        23       352                      1.3827   terror
        24       343                      1.3551   human
        25       274                      1.2659   biopower
        26       151                      1.2622   governance
        27      7589                      1.2500   watt
        28      5770                      1.2500   mw
        29      1133                      1.2322   technology
        30       519                      1.2160   emergency
        31        64                      1.2049   health
        32       381                      1.1523   society
        33        77                      1.1452   geography
        34       608                      1.1373   crisis
        35       386                      1.1114   liberalism
        36      1668                      1.1004   inquiry
        37       433                      1.0427   development
        38       121                      1.0248   body
        39       114                      1.0197   death
        40       517                      1.0062   securitization
        41        95                      0.9936   social
        42        62                      0.9869   government
        43       400                      0.9850   sovereignty
        44       267                      0.9494   genealogy
        45       528                      0.9463   liberal
        46       427                      0.9307   resilience
        47      2557                      0.9165   emergence
        48       216                      0.9035   introduction
        49       258                      0.9000   evolution
        50       438                      0.8990   climate
Sum (all values):                       331.0000
```

### Anthropology and Medical and Health studies - 4    
`Journal_five_groups_NEW.clu`       
Partition - Binarize Partition [4]    
Constant partiton with 7634 with 1          
Binarized - 1st     
Constant - 2nd     
Fuse patitions    

Select JK network     
Operations - Extract 1-* (7638 nodes, this network should be used later) 

Input WEIGHTED degree vector     
Partition     
Vecor+Partition - Extract (take out) 2 (extracted the values for K part) 

To get labels we need to complete this with vector
Constant vector of 0 of set A (size of cluster that we search for)
Constant vector [4, 0]     
Choose this constant vector     
Extracted vector      
Fuse vectors

Vector - Info - we can see the labels (most important keywords for certain group)
```
      Rank    Vertex                       Value   Id
         1         9                      5.4014   biopolitic
         2        66                      1.7897   politics
         3        56                      1.3723   health
         4       113                      1.1698   body
         5       208                      1.1302   introduction
         6       262                      0.9193   biology
         7        38                      0.9051   biopolitical
         8       292                      0.7673   science
         9       306                      0.7673   medicine
        10       209                      0.7654   research
        11       115                      0.6816   life
        12       528                      0.6516   south
        13        60                      0.6093   public
        14      1334                      0.6081   hiv
        15      1125                      0.6038   technology
        16       964                      0.5331   cell
        17      2193                      0.5011   biotechnology
        18       524                      0.4976   africa
        19       143                      0.4846   governance
        20        59                      0.4844   care
        21      1339                      0.4721   aid
        22       356                      0.4379   culture
        23       192                      0.4272   theory
        24       223                      0.4183   history
        25      1792                      0.4097   medical
        26       892                      0.4091   blood
        27       461                      0.4021   study
        28       527                      0.4013   international
        29       565                      0.3989   economy
        30      1512                      0.3742   donation
        31        37                      0.3709   foucault
        32      1715                      0.3704   stem
        33        87                      0.3677   social
        34        53                      0.3647   self
        35       265                      0.3592   embodiment
        36       135                      0.3564   policy
        37       489                      0.3457   reproductive
        38        85                      0.3455   experience
        39      2124                      0.3351   biomedicine
        40       737                      0.3322   subject
        41       567                      0.3201   china
        42      1442                      0.3162   evolutionary
        43       178                      0.3130   anthropology
        44       557                      0.3091   citizenship
        45       367                      0.3084   age
        46       335                      0.3048   human
        47        98                      0.3010   state
        48       435                      0.3000   india
        49       384                      0.2994   perspective
        50       554                      0.2950   subjectivity
Sum (all values):                        90.0000
```
### Philosophy - 5    
`Journal_five_groups_NEW.clu`       
Partition - Binarize Partition [5]    
Constant partiton with 7634 with 1          
Binarized - 1st     
Constant - 2nd     
Fuse patitions    

Select JK network     
Operations - Extract 1-* (7639 nodes, this network should be used later) 

Input WEIGHTED degree vector     
Partition     
Vecor+Partition - Extract (take out) 2 (extracted the values for K part) 

To get labels we need to complete this with vector
Constant vector of 0 of set A (size of cluster that we search for)
Constant vector [5, 0]     
Choose this constant vector     
Extracted vector      
Fuse vectors

Vector - Info - we can see the labels (most important keywords for certain group)
```
      Rank    Vertex                       Value   Id
         1        10                      7.2580   biopolitic
         2        38                      2.2694   foucault
         3       116                      1.5375   life
         4        67                      1.3358   politics
         5        53                      0.9824   power
         6       232                      0.9308   agamben
         7       114                      0.8317   body
         8       557                      0.7278   immunity
         9       108                      0.6437   esposito
        10        39                      0.6364   biopolitical
        11       274                      0.6280   think
        12        37                      0.6192   michel
        13       249                      0.5929   ethics
        14       738                      0.5804   subject
        15       336                      0.5651   human
        16       107                      0.5495   death
        17       375                      0.5375   governmentality
        18       228                      0.5325   community
        19       209                      0.4810   introduction
        20        57                      0.4792   health
        21       293                      0.4706   science
        22       394                      0.4345   bare
        23       341                      0.4345   exception
        24       334                      0.4167   resistance
        25       121                      0.3942   political
        26      1280                      0.3667   media
        27      1330                      0.3611   deleuze
        28        99                      0.3512   state
        29       224                      0.3448   history
        30      2518                      0.3333   library
        31      2517                      0.3333   microscope
        32       245                      0.3250   animal
        33      1569                      0.3250   image
        34       149                      0.3233   neoliberalism
        35       552                      0.3212   bio
        36      2743                      0.3095   corpse
        37       193                      0.3061   theory
        38       398                      0.3000   law
        39      1126                      0.3000   technology
        40        58                      0.2917   govern
        41       359                      0.2917   neoliberal
        42      2510                      0.2857   franco
        43       110                      0.2825   roberto
        44        88                      0.2798   social
        45       203                      0.2778   mental
        46       534                      0.2769   global
        47       376                      0.2768   homo
        48      1466                      0.2768   sacer
        49      1340                      0.2714   aid
        50       350                      0.2667   brain
Sum (all values):                        70.0000
```
Line values: 
```
1. 
20. Extracting N18 according to C7 [1-*] (7637)
==============================================================================
Lowest value of line:               0.03448276
Highest value of line:              1.60672106

         Line Values                                   Frequency       Freq%      CumFreq  CumFreq%
---------------------------------------------------------------------------------------------------
 (                       ...                0.0345]            0      0.0000            0    0.0000
 (                0.0345 ...                0.2092]          547     96.1336          547   96.1336
 (                0.2092 ...                0.3839]           14      2.4605          561   98.5940
 (                0.3839 ...                0.5586]            5      0.8787          566   99.4728
 (                0.5586 ...                0.7333]            2      0.3515          568   99.8243
 (                0.7333 ...                0.9080]            0      0.0000          568   99.8243
 (                0.9080 ...                1.0826]            0      0.0000          568   99.8243
 (                1.0826 ...                1.2573]            0      0.0000          568   99.8243
 (                1.2573 ...                1.4320]            0      0.0000          568   99.8243
 (                1.4320 ...                1.6067]            1      0.1757          569  100.0000
---------------------------------------------------------------------------------------------------
  Total                                                      569    100.0000
2. 
22. Extracting N18 according to C10 [1-*] (7645)
==============================================================================
Lowest value of line:               0.02631579
Highest value of line:              3.71099822

         Line Values                                   Frequency       Freq%      CumFreq  CumFreq%
---------------------------------------------------------------------------------------------------
 (                       ...                0.0263]            6      0.2127            6    0.2127
 (                0.0263 ...                0.4357]         2756     97.6959         2762   97.9085
 (                0.4357 ...                0.8451]           43      1.5243         2805   99.4328
 (                0.8451 ...                1.2545]            9      0.3190         2814   99.7519
 (                1.2545 ...                1.6640]            4      0.1418         2818   99.8937
 (                1.6640 ...                2.0734]            2      0.0709         2820   99.9646
 (                2.0734 ...                2.4828]            0      0.0000         2820   99.9646
 (                2.4828 ...                2.8922]            0      0.0000         2820   99.9646
 (                2.8922 ...                3.3016]            0      0.0000         2820   99.9646
 (                3.3016 ...                3.7110]            1      0.0354         2821  100.0000
---------------------------------------------------------------------------------------------------
  Total                                                     2821    100.0000
3. 
23. Extracting N18 according to C14 [1-*] (7646)
==============================================================================
Lowest value of line:               0.02941177
Highest value of line:             11.48803419

         Line Values                                   Frequency       Freq%      CumFreq  CumFreq%
---------------------------------------------------------------------------------------------------
 (                       ...                0.0294]            0      0.0000            0    0.0000
 (                0.0294 ...                1.3026]         2680     99.5173         2680   99.5173
 (                1.3026 ...                2.5758]           11      0.4085         2691   99.9257
 (                2.5758 ...                3.8490]            0      0.0000         2691   99.9257
 (                3.8490 ...                5.1221]            0      0.0000         2691   99.9257
 (                5.1221 ...                6.3953]            1      0.0371         2692   99.9629
 (                6.3953 ...                7.6685]            0      0.0000         2692   99.9629
 (                7.6685 ...                8.9417]            0      0.0000         2692   99.9629
 (                8.9417 ...               10.2149]            0      0.0000         2692   99.9629
 (               10.2149 ...               11.4880]            1      0.0371         2693  100.0000
---------------------------------------------------------------------------------------------------
  Total                                                     2693    100.0000

4. 
24. Extracting N18 according to C17 [1-*] (7638)
==============================================================================
Lowest value of line:               0.03030303
Highest value of line:              1.74289716

         Line Values                                   Frequency       Freq%      CumFreq  CumFreq%
---------------------------------------------------------------------------------------------------
 (                       ...                0.0303]            0      0.0000            0    0.0000
 (                0.0303 ...                0.2206]          893     94.0000          893   94.0000
 (                0.2206 ...                0.4109]           44      4.6316          937   98.6316
 (                0.4109 ...                0.6012]            2      0.2105          939   98.8421
 (                0.6012 ...                0.7915]            3      0.3158          942   99.1579
 (                0.7915 ...                0.9817]            5      0.5263          947   99.6842
 (                0.9817 ...                1.1720]            1      0.1053          948   99.7895
 (                1.1720 ...                1.3623]            0      0.0000          948   99.7895
 (                1.3623 ...                1.5526]            0      0.0000          948   99.7895
 (                1.5526 ...                1.7429]            2      0.2105          950  100.0000
---------------------------------------------------------------------------------------------------
  Total                                                      950    100.0000
5. 
25. Extracting N18 according to C20 [1-*] (7639)
==============================================================================
Lowest value of line:               0.03846154
Highest value of line:              2.22619048

         Line Values                                   Frequency       Freq%      CumFreq  CumFreq%
---------------------------------------------------------------------------------------------------
 (                       ...                0.0385]            0      0.0000            0    0.0000
 (                0.0385 ...                0.2815]          459     93.2927          459   93.2927
 (                0.2815 ...                0.5246]           23      4.6748          482   97.9675
 (                0.5246 ...                0.7677]            5      1.0163          487   98.9837
 (                0.7677 ...                1.0108]            1      0.2033          488   99.1870
 (                1.0108 ...                1.2539]            1      0.2033          489   99.3902
 (                1.2539 ...                1.4970]            0      0.0000          489   99.3902
 (                1.4970 ...                1.7400]            2      0.4065          491   99.7967
 (                1.7400 ...                1.9831]            0      0.0000          491   99.7967
 (                1.9831 ...                2.2262]            1      0.2033          492  100.0000
---------------------------------------------------------------------------------------------------
  Total                                                      492    100.0000
```
