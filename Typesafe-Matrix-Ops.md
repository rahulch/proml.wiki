# Why are Scala Linear Algebra Libs not typesafe?

#### Breeze:
```
scala> m
breeze.linalg.DenseMatrix[Int] = 
0  0  0  0  0  
0  0  0  0  0  
0  0  0  0  0  
0  0  0  0  0  
1  2  3  4  5   
```

#### Nd4s:
```
scala> val arr = (1 to 9).asNDArray(3,3) 
arr: org.nd4j.linalg.api.ndarray.INDArray =
[[1.00,2.00,3.00]
 [4.00,5.00,6.00]
 [7.00,8.00,9.00]]
```

# Make them Typesafe

### Intended:
<img width="487" alt="image" src="https://user-images.githubusercontent.com/2048960/48650531-6c45e700-e9ab-11e8-853d-69d36494dc14.png">    

### Compile Error:
<img width="1245" alt="image" src="https://user-images.githubusercontent.com/2048960/48650590-c2b32580-e9ab-11e8-88ab-eb3d8aa9aa74.png">