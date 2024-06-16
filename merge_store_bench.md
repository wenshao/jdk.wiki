从测试看来，如下方法MergeStore没有生效
```
```
getIntB    
getIntBU   
getIntL    
getIntLU   
getIntRB   
getIntRBU  
getIntRL   
getIntRLU  
getLongB   
getLongBU  
getLongL   
getLongLU  
getLongRB  
getLongRBU 
getLongRL  
getLongRLU 
putChars4UC
setIntB    
setIntBU   
setLongB   
setLongBU  
setLongRB  
setLongRBU 
```

还有就是，setLongL的优化效果不如setIntL效果好。

## 1. Orange Pi 5 Plus (aarch64)
* Rockchip RK3588S (8nm LP process)
* http://www.orangepi.org/html/hardWare/computerAndMicrocontrollers/details/Orange-Pi-5-Pro.html
```
Benchmark                   Mode  Cnt      Score     Error  Units
MergeStoreBench.getIntB     avgt   15  14383.898 ±  72.806  ns/op
MergeStoreBench.getIntBU    avgt   15  12594.400 ±  76.668  ns/op
MergeStoreBench.getIntBV    avgt   15   1853.536 ±   2.939  ns/op
MergeStoreBench.getIntL     avgt   15  13048.501 ±  84.816  ns/op
MergeStoreBench.getIntLU    avgt   15  11374.670 ±  52.145  ns/op
MergeStoreBench.getIntLV    avgt   15   3787.574 ±  15.780  ns/op
MergeStoreBench.getIntRB    avgt   15  15627.660 ± 107.623  ns/op
MergeStoreBench.getIntRBU   avgt   15  13940.267 ±  20.456  ns/op
MergeStoreBench.getIntRL    avgt   15  14242.406 ±  30.341  ns/op
MergeStoreBench.getIntRLU   avgt   15  12594.397 ±  25.149  ns/op
MergeStoreBench.getIntRU    avgt   15   4375.852 ±  13.132  ns/op
MergeStoreBench.getIntU     avgt   15   3707.722 ±   8.782  ns/op
MergeStoreBench.getLongB    avgt   15  26538.402 ±  44.270  ns/op
MergeStoreBench.getLongBU   avgt   15  22072.843 ± 109.084  ns/op
MergeStoreBench.getLongBV   avgt   15   4181.040 ±  22.433  ns/op
MergeStoreBench.getLongL    avgt   15  25359.235 ± 134.199  ns/op
MergeStoreBench.getLongLU   avgt   15  21198.941 ±  43.261  ns/op
MergeStoreBench.getLongLV   avgt   15   3783.808 ±   7.005  ns/op
MergeStoreBench.getLongRB   avgt   15  26562.042 ±  53.312  ns/op
MergeStoreBench.getLongRBU  avgt   15  22035.243 ±  74.451  ns/op
MergeStoreBench.getLongRL   avgt   15  25274.885 ±  47.615  ns/op
MergeStoreBench.getLongRLU  avgt   15  21239.017 ± 174.758  ns/op
MergeStoreBench.getLongRU   avgt   15   4412.265 ±  15.456  ns/op
MergeStoreBench.getLongU    avgt   15   3732.186 ±  11.674  ns/op
MergeStoreBench.putChars4   avgt   15  18707.470 ± 283.968  ns/op
MergeStoreBench.putChars4U  avgt   15  11898.358 ±  85.893  ns/op
MergeStoreBench.setIntB     avgt   15  11677.847 ±  67.489  ns/op
MergeStoreBench.setIntBU    avgt   15  13626.969 ±  90.745  ns/op
MergeStoreBench.setIntBV    avgt   15   1856.927 ±   3.234  ns/op
MergeStoreBench.setIntL     avgt   15   5272.345 ±  12.261  ns/op
MergeStoreBench.setIntLU    avgt   15   4664.206 ±  29.242  ns/op
MergeStoreBench.setIntLV    avgt   15   7370.345 ±  52.191  ns/op
MergeStoreBench.setIntRL    avgt   15   7810.072 ±  31.719  ns/op
MergeStoreBench.setIntRLU   avgt   15   8111.996 ±  38.712  ns/op
MergeStoreBench.setIntRU    avgt   15   7390.115 ±  49.510  ns/op
MergeStoreBench.setIntU     avgt   15   7375.043 ±  38.263  ns/op
MergeStoreBench.setLongB    avgt   15  29760.688 ±  74.782  ns/op
MergeStoreBench.setLongBU   avgt   15  28528.102 ± 143.549  ns/op
MergeStoreBench.setLongBV   avgt   15   5753.029 ±  42.653  ns/op
MergeStoreBench.setLongL    avgt   15  10603.663 ±  36.403  ns/op
MergeStoreBench.setLongLU   avgt   15   8375.310 ±  58.722  ns/op
MergeStoreBench.setLongLV   avgt   15   4653.438 ±  11.965  ns/op
MergeStoreBench.setLongRB   avgt   15  33583.445 ± 311.428  ns/op
MergeStoreBench.setLongRBU  avgt   15  30433.727 ±  73.283  ns/op
MergeStoreBench.setLongRL   avgt   15  13909.895 ±  65.081  ns/op
MergeStoreBench.setLongRLU  avgt   15   9328.100 ±  46.414  ns/op
MergeStoreBench.setLongRU   avgt   15   6349.115 ±  24.276  ns/op
MergeStoreBench.setLongU    avgt   15   5220.214 ±  34.922  ns/op
```

## 2. MacBook M1 Pro (aarch64)
```
Benchmark                   Mode  Cnt      Score    Error  Units
MergeStoreBench.getIntB     avgt   15   6271.467 ?  9.422  ns/op
MergeStoreBench.getIntBU    avgt   15   5226.019 ?  8.696  ns/op
MergeStoreBench.getIntBV    avgt   15   1207.755 ?  1.615  ns/op
MergeStoreBench.getIntL     avgt   15   6177.708 ? 13.811  ns/op
MergeStoreBench.getIntLU    avgt   15   5159.148 ? 13.061  ns/op
MergeStoreBench.getIntLV    avgt   15   2554.771 ?  1.176  ns/op
MergeStoreBench.getIntRB    avgt   15   6848.781 ? 10.084  ns/op
MergeStoreBench.getIntRBU   avgt   15   5756.719 ?  6.283  ns/op
MergeStoreBench.getIntRL    avgt   15   6629.000 ? 12.051  ns/op
MergeStoreBench.getIntRLU   avgt   15   5745.233 ?  5.891  ns/op
MergeStoreBench.getIntRU    avgt   15   2556.998 ? 24.463  ns/op
MergeStoreBench.getIntU     avgt   15   2541.454 ?  4.253  ns/op
MergeStoreBench.getLongB    avgt   15  12079.712 ?  3.742  ns/op
MergeStoreBench.getLongBU   avgt   15   9758.629 ? 13.511  ns/op
MergeStoreBench.getLongBV   avgt   15   2591.205 ?  2.088  ns/op
MergeStoreBench.getLongL    avgt   15  12028.717 ? 20.770  ns/op
MergeStoreBench.getLongLU   avgt   15   9676.285 ? 35.044  ns/op
MergeStoreBench.getLongLV   avgt   15   2569.483 ? 10.377  ns/op
MergeStoreBench.getLongRB   avgt   15  12095.786 ? 41.325  ns/op
MergeStoreBench.getLongRBU  avgt   15   9755.793 ?  6.266  ns/op
MergeStoreBench.getLongRL   avgt   15  12023.065 ? 13.357  ns/op
MergeStoreBench.getLongRLU  avgt   15   9645.800 ?  6.997  ns/op
MergeStoreBench.getLongRU   avgt   15   2546.855 ?  4.290  ns/op
MergeStoreBench.getLongU    avgt   15   2539.974 ?  1.467  ns/op
MergeStoreBench.putChars4   avgt   15   8486.371 ? 16.648  ns/op
MergeStoreBench.putChars4U  avgt   15   4458.547 ?  8.111  ns/op
MergeStoreBench.setIntB     avgt   15   5096.062 ?  8.323  ns/op
MergeStoreBench.setIntBU    avgt   15   5096.052 ?  2.563  ns/op
MergeStoreBench.setIntBV    avgt   15   1224.896 ?  1.296  ns/op
MergeStoreBench.setIntL     avgt   15   2763.597 ?  2.202  ns/op
MergeStoreBench.setIntLU    avgt   15   2572.534 ?  3.671  ns/op
MergeStoreBench.setIntLV    avgt   15   5118.206 ? 29.388  ns/op
MergeStoreBench.setIntRL    avgt   15   5307.969 ? 34.726  ns/op
MergeStoreBench.setIntRLU   avgt   15   5127.300 ?  6.783  ns/op
MergeStoreBench.setIntRU    avgt   15   5099.117 ?  8.382  ns/op
MergeStoreBench.setIntU     avgt   15   5086.066 ?  7.233  ns/op
MergeStoreBench.setLongB    avgt   15  10257.840 ? 14.220  ns/op
MergeStoreBench.setLongBU   avgt   15  10239.320 ? 18.447  ns/op
MergeStoreBench.setLongBV   avgt   15   2672.206 ? 31.298  ns/op
MergeStoreBench.setLongL    avgt   15   6305.285 ?  1.259  ns/op
MergeStoreBench.setLongLU   avgt   15   2775.929 ?  3.317  ns/op
MergeStoreBench.setLongLV   avgt   15   2666.817 ?  4.083  ns/op
MergeStoreBench.setLongRB   avgt   15  10256.141 ?  9.849  ns/op
MergeStoreBench.setLongRBU  avgt   15  10243.399 ? 16.179  ns/op
MergeStoreBench.setLongRL   avgt   15   6643.441 ? 10.231  ns/op
MergeStoreBench.setLongRLU  avgt   15   3260.468 ?  7.911  ns/op
MergeStoreBench.setLongRU   avgt   15   2608.440 ?  2.835  ns/op
MergeStoreBench.setLongU    avgt   15   2595.244 ?  2.660  ns/op
```

## 3. MacBook 2018 i9 (x64)
* CPU Intel i9
```
Benchmark                   Mode  Cnt      Score      Error  Units
MergeStoreBench.getIntB     avgt   15  13964.813 ? 1392.081  ns/op
MergeStoreBench.getIntBU    avgt   15   7611.229 ?   27.226  ns/op
MergeStoreBench.getIntBV    avgt   15    301.420 ?    3.928  ns/op
MergeStoreBench.getIntL     avgt   15  11766.882 ?   47.652  ns/op
MergeStoreBench.getIntLU    avgt   15   7620.872 ?   24.027  ns/op
MergeStoreBench.getIntLV    avgt   15   1956.016 ?    8.473  ns/op
MergeStoreBench.getIntRB    avgt   15  12915.373 ?   46.332  ns/op
MergeStoreBench.getIntRBU   avgt   15   8179.638 ?   27.779  ns/op
MergeStoreBench.getIntRL    avgt   15  12029.777 ?   77.529  ns/op
MergeStoreBench.getIntRLU   avgt   15   8107.722 ?   34.164  ns/op
MergeStoreBench.getIntRU    avgt   15   2422.828 ?   12.459  ns/op
MergeStoreBench.getIntU     avgt   15   2201.243 ?    6.293  ns/op
MergeStoreBench.getLongB    avgt   15  23552.148 ?  475.073  ns/op
MergeStoreBench.getLongBU   avgt   15  14448.518 ?   64.895  ns/op
MergeStoreBench.getLongBV   avgt   15    806.366 ?   12.921  ns/op
MergeStoreBench.getLongL    avgt   15  21943.270 ?   71.978  ns/op
MergeStoreBench.getLongLU   avgt   15  14549.972 ?  289.987  ns/op
MergeStoreBench.getLongLV   avgt   15   1975.360 ?   25.940  ns/op
MergeStoreBench.getLongRB   avgt   15  23467.056 ?  336.628  ns/op
MergeStoreBench.getLongRBU  avgt   15  14551.847 ?  102.043  ns/op
MergeStoreBench.getLongRL   avgt   15  22074.226 ?  323.844  ns/op
MergeStoreBench.getLongRLU  avgt   15  14339.441 ?   31.684  ns/op
MergeStoreBench.getLongRU   avgt   15   3274.509 ?   26.956  ns/op
MergeStoreBench.getLongU    avgt   15   3091.486 ?   12.918  ns/op
MergeStoreBench.putChars4   avgt   15   6169.864 ?   81.080  ns/op
MergeStoreBench.putChars4U  avgt   15   8094.635 ?  528.535  ns/op
MergeStoreBench.setIntB     avgt   15  10230.032 ?   90.202  ns/op
MergeStoreBench.setIntBU    avgt   15  12033.428 ?   70.395  ns/op
MergeStoreBench.setIntBV    avgt   15    637.844 ?    6.579  ns/op
MergeStoreBench.setIntL     avgt   15   2393.399 ?   12.070  ns/op
MergeStoreBench.setIntLU    avgt   15   5360.961 ?   47.395  ns/op
MergeStoreBench.setIntLV    avgt   15    778.859 ?    1.765  ns/op
MergeStoreBench.setIntRL    avgt   15   5584.356 ?   31.619  ns/op
MergeStoreBench.setIntRLU   avgt   15   8168.417 ?   22.218  ns/op
MergeStoreBench.setIntRU    avgt   15   1066.303 ?    3.139  ns/op
MergeStoreBench.setIntU     avgt   15    841.959 ?   15.584  ns/op
MergeStoreBench.setLongB    avgt   15  19164.380 ?  278.633  ns/op
MergeStoreBench.setLongBU   avgt   15  28433.544 ?  379.043  ns/op
MergeStoreBench.setLongBV   avgt   15   1262.624 ?   11.067  ns/op
MergeStoreBench.setLongL    avgt   15   4005.349 ?   33.478  ns/op
MergeStoreBench.setLongLU   avgt   15   5893.756 ?   79.803  ns/op
MergeStoreBench.setLongLV   avgt   15   1257.333 ?    9.603  ns/op
MergeStoreBench.setLongRB   avgt   15  20065.835 ?   89.834  ns/op
MergeStoreBench.setLongRBU  avgt   15  29125.296 ?  159.309  ns/op
MergeStoreBench.setLongRL   avgt   15   4613.759 ?   50.838  ns/op
MergeStoreBench.setLongRLU  avgt   15   5005.328 ?   34.325  ns/op
MergeStoreBench.setLongRU   avgt   15   1269.357 ?   16.173  ns/op
MergeStoreBench.setLongU    avgt   15   1256.837 ?    6.314  ns/op
```

## 4. Aliyun ecs.c8a (x64)
* CPU AMD EPYCTM Genoa
```
Benchmark                   Mode  Cnt      Score    Error  Units
MergeStoreBench.getIntB     avgt   15  11972.738 ± 65.174  ns/op
MergeStoreBench.getIntBU    avgt   15   9048.030 ±  4.105  ns/op
MergeStoreBench.getIntBV    avgt   15    305.096 ±  0.519  ns/op
MergeStoreBench.getIntL     avgt   15  10510.529 ±  5.477  ns/op
MergeStoreBench.getIntLU    avgt   15   8848.845 ±  5.947  ns/op
MergeStoreBench.getIntLV    avgt   15   2226.249 ±  0.553  ns/op
MergeStoreBench.getIntRB    avgt   15  12329.703 ± 12.787  ns/op
MergeStoreBench.getIntRBU   avgt   15  11154.819 ±  6.807  ns/op
MergeStoreBench.getIntRL    avgt   15  11202.706 ±  7.319  ns/op
MergeStoreBench.getIntRLU   avgt   15   9343.018 ± 16.514  ns/op
MergeStoreBench.getIntRU    avgt   15   2505.989 ±  1.713  ns/op
MergeStoreBench.getIntU     avgt   15   2493.791 ±  1.837  ns/op
MergeStoreBench.getLongB    avgt   15  26867.627 ± 61.503  ns/op
MergeStoreBench.getLongBU   avgt   15  13979.520 ± 17.563  ns/op
MergeStoreBench.getLongBV   avgt   15    600.390 ±  0.144  ns/op
MergeStoreBench.getLongL    avgt   15  26846.331 ± 29.173  ns/op
MergeStoreBench.getLongLU   avgt   15  14255.097 ± 44.617  ns/op
MergeStoreBench.getLongLV   avgt   15   2226.953 ±  0.576  ns/op
MergeStoreBench.getLongRB   avgt   15  26830.302 ± 13.593  ns/op
MergeStoreBench.getLongRBU  avgt   15  13973.769 ±  9.329  ns/op
MergeStoreBench.getLongRL   avgt   15  26844.356 ± 19.221  ns/op
MergeStoreBench.getLongRLU  avgt   15  14233.767 ± 21.055  ns/op
MergeStoreBench.getLongRU   avgt   15   3060.685 ±  1.008  ns/op
MergeStoreBench.getLongU    avgt   15   3048.927 ±  0.645  ns/op
MergeStoreBench.putChars4   avgt   15  13411.380 ±  5.651  ns/op
MergeStoreBench.putChars4U  avgt   15   3383.489 ±  2.291  ns/op
MergeStoreBench.setIntB     avgt   15   8036.999 ±  7.243  ns/op
MergeStoreBench.setIntBU    avgt   15  10343.434 ± 26.753  ns/op
MergeStoreBench.setIntBV    avgt   15    591.299 ±  0.555  ns/op
MergeStoreBench.setIntL     avgt   15   2582.163 ±  2.502  ns/op
MergeStoreBench.setIntLU    avgt   15   6162.954 ±  8.229  ns/op
MergeStoreBench.setIntLV    avgt   15    596.872 ±  0.563  ns/op
MergeStoreBench.setIntRL    avgt   15   6152.890 ±  6.731  ns/op
MergeStoreBench.setIntRLU   avgt   15   8488.477 ± 77.179  ns/op
MergeStoreBench.setIntRU    avgt   15    615.509 ±  3.788  ns/op
MergeStoreBench.setIntU     avgt   15    605.596 ±  0.139  ns/op
MergeStoreBench.setLongB    avgt   15  17168.729 ±  6.920  ns/op
MergeStoreBench.setLongBU   avgt   15  21280.114 ± 34.553  ns/op
MergeStoreBench.setLongBV   avgt   15   1183.112 ±  1.469  ns/op
MergeStoreBench.setLongL    avgt   15   3344.013 ±  5.997  ns/op
MergeStoreBench.setLongLU   avgt   15   6154.420 ± 21.688  ns/op
MergeStoreBench.setLongLV   avgt   15   1192.946 ±  0.430  ns/op
MergeStoreBench.setLongRB   avgt   15  17934.756 ± 28.680  ns/op
MergeStoreBench.setLongRBU  avgt   15  21224.070 ± 55.404  ns/op
MergeStoreBench.setLongRL   avgt   15   4035.344 ±  8.536  ns/op
MergeStoreBench.setLongRLU  avgt   15   4872.714 ±  5.046  ns/op
MergeStoreBench.setLongRU   avgt   15   1166.367 ±  1.748  ns/op
MergeStoreBench.setLongU    avgt   15   1193.440 ±  1.173  ns/op
```

## 5. Aliyun ecs.c8i (x64)
CPU CPU Intel® Xeon® Emerald
```
Benchmark                   Mode  Cnt      Score    Error  Units
MergeStoreBench.getIntB     avgt   15  10515.904 ± 20.233  ns/op
MergeStoreBench.getIntBU    avgt   15   9270.476 ± 22.225  ns/op
MergeStoreBench.getIntBV    avgt   15    255.243 ±  0.847  ns/op
MergeStoreBench.getIntL     avgt   15   9701.258 ± 52.477  ns/op
MergeStoreBench.getIntLU    avgt   15   8989.861 ± 13.879  ns/op
MergeStoreBench.getIntLV    avgt   15   2571.316 ±  1.662  ns/op
MergeStoreBench.getIntRB    avgt   15  11278.950 ±  4.301  ns/op
MergeStoreBench.getIntRBU   avgt   15  10324.001 ±  6.726  ns/op
MergeStoreBench.getIntRL    avgt   15  10570.418 ± 14.920  ns/op
MergeStoreBench.getIntRLU   avgt   15   9441.778 ± 19.708  ns/op
MergeStoreBench.getIntRU    avgt   15   2329.744 ±  2.037  ns/op
MergeStoreBench.getIntU     avgt   15   2317.706 ±  4.187  ns/op
MergeStoreBench.getLongB    avgt   15  21703.926 ± 58.323  ns/op
MergeStoreBench.getLongBU   avgt   15  14705.824 ±  5.465  ns/op
MergeStoreBench.getLongBV   avgt   15    654.563 ±  3.121  ns/op
MergeStoreBench.getLongL    avgt   15  21603.588 ± 39.452  ns/op
MergeStoreBench.getLongLU   avgt   15  14359.106 ± 18.674  ns/op
MergeStoreBench.getLongLV   avgt   15   2578.298 ±  1.987  ns/op
MergeStoreBench.getLongRB   avgt   15  21698.120 ± 28.885  ns/op
MergeStoreBench.getLongRBU  avgt   15  14721.883 ± 66.588  ns/op
MergeStoreBench.getLongRL   avgt   15  21594.470 ± 26.197  ns/op
MergeStoreBench.getLongRLU  avgt   15  14352.719 ± 11.717  ns/op
MergeStoreBench.getLongRU   avgt   15   2988.145 ±  2.787  ns/op
MergeStoreBench.getLongU    avgt   15   2943.251 ±  1.588  ns/op
MergeStoreBench.putChars4   avgt   15  10446.648 ±  7.355  ns/op
MergeStoreBench.putChars4U  avgt   15   5260.060 ±  9.139  ns/op
MergeStoreBench.setIntB     avgt   15   6903.720 ± 16.518  ns/op
MergeStoreBench.setIntBU    avgt   15  10172.703 ± 23.888  ns/op
MergeStoreBench.setIntBV    avgt   15    898.411 ±  9.088  ns/op
MergeStoreBench.setIntL     avgt   15   2855.847 ±  2.131  ns/op
MergeStoreBench.setIntLU    avgt   15   5301.648 ± 33.690  ns/op
MergeStoreBench.setIntLV    avgt   15    953.354 ±  8.332  ns/op
MergeStoreBench.setIntRL    avgt   15   6020.856 ± 45.425  ns/op
MergeStoreBench.setIntRLU   avgt   15   7199.598 ± 60.923  ns/op
MergeStoreBench.setIntRU    avgt   15    966.113 ± 11.797  ns/op
MergeStoreBench.setIntU     avgt   15    998.013 ±  1.943  ns/op
MergeStoreBench.setLongB    avgt   15  15858.690 ± 13.923  ns/op
MergeStoreBench.setLongBU   avgt   15  22912.086 ± 16.225  ns/op
MergeStoreBench.setLongBV   avgt   15   1819.635 ±  4.124  ns/op
MergeStoreBench.setLongL    avgt   15   4317.974 ± 35.592  ns/op
MergeStoreBench.setLongLU   avgt   15   5413.667 ±  3.516  ns/op
MergeStoreBench.setLongLV   avgt   15   1882.519 ±  9.732  ns/op
MergeStoreBench.setLongRB   avgt   15  16991.125 ± 32.444  ns/op
MergeStoreBench.setLongRBU  avgt   15  24945.221 ± 23.111  ns/op
MergeStoreBench.setLongRL   avgt   15   4494.942 ±  7.915  ns/op
MergeStoreBench.setLongRLU  avgt   15   4893.650 ± 20.299  ns/op
MergeStoreBench.setLongRU   avgt   15   1842.455 ±  6.693  ns/op
MergeStoreBench.setLongU    avgt   15   1937.752 ±  7.115  ns/op
```

## 6. Aliyun ecs.c8y (aarch64)
* CPU Aliyun Yitian 710
```
Benchmark                   Mode  Cnt      Score    Error  Units
MergeStoreBench.getIntB     avgt   15   7694.989 ±  2.817  ns/op
MergeStoreBench.getIntBU    avgt   15   6573.428 ±  3.838  ns/op
MergeStoreBench.getIntBV    avgt   15   1361.106 ±  0.246  ns/op
MergeStoreBench.getIntL     avgt   15   6873.520 ±  1.737  ns/op
MergeStoreBench.getIntLU    avgt   15   6060.433 ±  6.941  ns/op
MergeStoreBench.getIntLV    avgt   15   2755.347 ±  0.541  ns/op
MergeStoreBench.getIntRB    avgt   15   8247.460 ±  2.041  ns/op
MergeStoreBench.getIntRBU   avgt   15   7269.319 ±  6.489  ns/op
MergeStoreBench.getIntRL    avgt   15   7696.707 ±  5.626  ns/op
MergeStoreBench.getIntRLU   avgt   15   6684.824 ±  3.812  ns/op
MergeStoreBench.getIntRU    avgt   15   2819.060 ±  1.987  ns/op
MergeStoreBench.getIntU     avgt   15   2863.613 ±  2.012  ns/op
MergeStoreBench.getLongB    avgt   15  13820.291 ± 12.354  ns/op
MergeStoreBench.getLongBU   avgt   15  11798.244 ±  9.467  ns/op
MergeStoreBench.getLongBV   avgt   15   2793.670 ±  1.117  ns/op
MergeStoreBench.getLongL    avgt   15  13305.844 ± 18.175  ns/op
MergeStoreBench.getLongLU   avgt   15  11221.272 ±  7.588  ns/op
MergeStoreBench.getLongLV   avgt   15   2760.966 ±  0.942  ns/op
MergeStoreBench.getLongRB   avgt   15  13815.186 ±  7.941  ns/op
MergeStoreBench.getLongRBU  avgt   15  11799.997 ±  6.171  ns/op
MergeStoreBench.getLongRL   avgt   15  13313.557 ± 27.433  ns/op
MergeStoreBench.getLongRLU  avgt   15  11221.251 ±  8.860  ns/op
MergeStoreBench.getLongRU   avgt   15   2838.710 ±  1.674  ns/op
MergeStoreBench.getLongU    avgt   15   2866.303 ±  1.637  ns/op
MergeStoreBench.putChars4   avgt   15   8897.447 ± 21.006  ns/op
MergeStoreBench.putChars4U  avgt   15   5106.210 ±  5.267  ns/op
MergeStoreBench.setIntB     avgt   15   6067.635 ±  3.580  ns/op
MergeStoreBench.setIntBU    avgt   15   6665.262 ±  8.312  ns/op
MergeStoreBench.setIntBV    avgt   15   1363.465 ±  0.131  ns/op
MergeStoreBench.setIntL     avgt   15   2826.408 ±  1.073  ns/op
MergeStoreBench.setIntLU    avgt   15   2767.494 ±  0.733  ns/op
MergeStoreBench.setIntLV    avgt   15   5510.311 ±  1.699  ns/op
MergeStoreBench.setIntRL    avgt   15   5526.327 ± 10.679  ns/op
MergeStoreBench.setIntRLU   avgt   15   5625.994 ±  1.394  ns/op
MergeStoreBench.setIntRU    avgt   15   5586.276 ±  1.642  ns/op
MergeStoreBench.setIntU     avgt   15   5468.890 ±  4.941  ns/op
MergeStoreBench.setLongB    avgt   15  13557.245 ± 34.194  ns/op
MergeStoreBench.setLongBU   avgt   15  13629.145 ± 30.630  ns/op
MergeStoreBench.setLongBV   avgt   15   2799.727 ±  1.348  ns/op
MergeStoreBench.setLongL    avgt   15   5582.133 ± 36.389  ns/op
MergeStoreBench.setLongLU   avgt   15   4133.789 ±  1.463  ns/op
MergeStoreBench.setLongLV   avgt   15   2786.967 ±  0.603  ns/op
MergeStoreBench.setLongRB   avgt   15  14332.867 ± 37.129  ns/op
MergeStoreBench.setLongRBU  avgt   15  14510.169 ± 32.285  ns/op
MergeStoreBench.setLongRL   avgt   15   6668.541 ± 11.131  ns/op
MergeStoreBench.setLongRLU  avgt   15   4832.431 ±  3.721  ns/op
MergeStoreBench.setLongRU   avgt   15   3196.690 ±  1.248  ns/op
MergeStoreBench.setLongU    avgt   15   2801.368 ±  3.318  ns/op
```
