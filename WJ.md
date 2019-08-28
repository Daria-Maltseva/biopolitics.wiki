# Bibliographic coupling among journals
Read `Chapter2.pdf`(especially from p.56)    

(C:\Mail.Ru Cloud\ANR HSE\ANR Projects\Biopolitics\Data)     
`CiteR simplif`    
`WJr simplif`    

```
==============================================================================
1. C:\Mail.Ru Cloud\ANR HSE\ANR Projects\Biopolitics\Data\CiteR simplif.net (3282)
==============================================================================
Number of vertices (n): 3282
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Total number of lines                  7290              0
----------------------------------------------------------
Number of loops                           5              0
Number of multiple lines                  0              0
----------------------------------------------------------
Density [loops allowed] = 0.00067678
Average Degree = 4.44241316
```
Delete loops 
```
==============================================================================
Info on 2-Mode Network 2. C:\Mail.Ru Cloud\ANR HSE\ANR Projects\Biopolitics\Data\WJr simplif.net [2-Mode] (4487)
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
Density [2-Mode] = 0.00083873
Average Degree = 1.47849343
```
### Count Jaccard network:    
CiteR
Play macro BiCon.mcr
Number of nodes - 3282
Exponent: -1.0000 (by default)  - and then used all the default settings    

Pajek produced the following networks: 
`biCo`
`biC`
`Jaccard`
`Hammond`
(uploaded to the <code> `bibliocoupling` folder)

### Multiply    

C = n(WJ)T * S * n(WJ)    
JCoj = n(WJ)T ∗ biCoj ∗ n(WJ)     
biCij - Jaccard coefficient 

WJr - norm2 (3282) - Transpose   
Jaccard
1-mode to 2-mode   
Multiply 
```
==============================================================================
Multiplying networks
==============================================================================
 Working...
 Lines around vertices in input networks sorted in ascending order.
 Sorting lines........ 100.00% finished. Time spent: 0:00:13
 Sorting lines........ 100.00% finished. Time spent: 0:00:00
  100.00% finished.
 Time spent:  0:00:14
```
Multiplied x WJr normalized 
```
==============================================================================
Multiplying networks
==============================================================================
 Working...
 Lines around vertices in input networks sorted in ascending order.
 Sorting lines........ 100.00% finished. Time spent: 0:00:00
 Sorting lines........ 100.00% finished. Time spent: 0:00:07
  100.00% finished.
 Time spent:  0:00:10
```
Resulting network: 
```
==============================================================================
16. ***JCoj*** (1205)
==============================================================================
Number of vertices (n): 1205
----------------------------------------------------------
                                       Arcs          Edges
----------------------------------------------------------
Number of lines with value=1           4908              0
Number of lines with value#1         183431              0
----------------------------------------------------------
Total number of lines                188339              0
----------------------------------------------------------
Number of loops                         165              0
Number of multiple lines                  0              0
----------------------------------------------------------

Density [loops allowed] = 0.12970782
Average Degree = 312.59585062
```
(uploaded to the <code> `bibliocoupling` folder)

Further steps:     
- delete loops    
- delete the node "*****" (it connects different journals) 
- look at the line velues and produce line cut 
- look at the islands   

