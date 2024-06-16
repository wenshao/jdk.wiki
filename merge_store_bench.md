从测试看来，如下方法MergeStore没有生效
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
Benchmark                    Mode  Cnt      Score     Error  Units
MergeStoreBench.getIntB      avgt   15  14310.070 ±  80.699  ns/op
MergeStoreBench.getIntBU     avgt   15  12523.180 ±  30.688  ns/op
MergeStoreBench.getIntBV     avgt   15   1846.502 ±   5.312  ns/op
MergeStoreBench.getIntL      avgt   15  12956.229 ±  24.863  ns/op
MergeStoreBench.getIntLU     avgt   15  11325.391 ±  38.825  ns/op
MergeStoreBench.getIntLV     avgt   15   3768.575 ±  20.082  ns/op
MergeStoreBench.getIntRB     avgt   15  15539.092 ±  40.245  ns/op
MergeStoreBench.getIntRBU    avgt   15  13862.743 ±  54.321  ns/op
MergeStoreBench.getIntRL     avgt   15  14186.647 ±  35.623  ns/op
MergeStoreBench.getIntRLU    avgt   15  12573.647 ±  23.523  ns/op
MergeStoreBench.getIntRU     avgt   15   4368.234 ±  23.460  ns/op
MergeStoreBench.getIntU      avgt   15   3700.248 ±  17.718  ns/op
MergeStoreBench.getLongB     avgt   15  26513.593 ±  84.012  ns/op
MergeStoreBench.getLongBU    avgt   15  22001.241 ±  47.761  ns/op
MergeStoreBench.getLongBV    avgt   15   4148.252 ±  15.058  ns/op
MergeStoreBench.getLongL     avgt   15  25282.815 ± 130.802  ns/op
MergeStoreBench.getLongLU    avgt   15  21206.815 ±  85.923  ns/op
MergeStoreBench.getLongLV    avgt   15   3777.233 ±   7.117  ns/op
MergeStoreBench.getLongRB    avgt   15  26485.481 ±  40.748  ns/op
MergeStoreBench.getLongRBU   avgt   15  21973.762 ±  32.260  ns/op
MergeStoreBench.getLongRL    avgt   15  25299.502 ±  59.614  ns/op
MergeStoreBench.getLongRLU   avgt   15  21178.624 ±  65.400  ns/op
MergeStoreBench.getLongRU    avgt   15   4388.503 ±  15.022  ns/op
MergeStoreBench.getLongU     avgt   15   3721.682 ±   3.202  ns/op
MergeStoreBench.putChars4    avgt   15  18617.889 ± 194.877  ns/op
MergeStoreBench.putChars4UB  avgt   15  11140.563 ±  35.977  ns/op
MergeStoreBench.putChars4UC  avgt   15  10913.407 ±  30.633  ns/op
MergeStoreBench.setIntB      avgt   15  11670.307 ±  30.119  ns/op
MergeStoreBench.setIntBU     avgt   15  13614.156 ±  79.641  ns/op
MergeStoreBench.setIntBV     avgt   15   1856.985 ±   3.735  ns/op
MergeStoreBench.setIntL      avgt   15   5094.994 ± 143.111  ns/op
MergeStoreBench.setIntLU     avgt   15   4653.661 ±  13.918  ns/op
MergeStoreBench.setIntLV     avgt   15   7364.007 ±  23.713  ns/op
MergeStoreBench.setIntRL     avgt   15   7745.408 ±  19.505  ns/op
MergeStoreBench.setIntRLU    avgt   15   8262.371 ±  17.381  ns/op
MergeStoreBench.setIntRU     avgt   15   7361.715 ±  15.911  ns/op
MergeStoreBench.setIntU      avgt   15   7360.358 ±  18.326  ns/op
MergeStoreBench.setLongB     avgt   15  29724.536 ± 111.106  ns/op
MergeStoreBench.setLongBU    avgt   15  28497.008 ± 141.615  ns/op
MergeStoreBench.setLongBV    avgt   15   5722.789 ±  32.736  ns/op
MergeStoreBench.setLongL     avgt   15  10547.782 ±  31.164  ns/op
MergeStoreBench.setLongLU    avgt   15   8291.086 ±  39.928  ns/op
MergeStoreBench.setLongLV    avgt   15   4614.304 ±  24.229  ns/op
MergeStoreBench.setLongRB    avgt   15  33607.418 ± 293.440  ns/op
MergeStoreBench.setLongRBU   avgt   15  30414.981 ±  74.164  ns/op
MergeStoreBench.setLongRL    avgt   15  13901.427 ±  79.116  ns/op
MergeStoreBench.setLongRLU   avgt   15   9751.634 ± 337.882  ns/op
MergeStoreBench.setLongRU    avgt   15   6305.701 ±  13.433  ns/op
MergeStoreBench.setLongU     avgt   15   5174.620 ±  27.848  ns/op
```

## 2. MacBook M1 Pro (aarch64)
```
Benchmark                    Mode  Cnt      Score    Error  Units
MergeStoreBench.getIntB      avgt   15   6276.095 ?  8.890  ns/op
MergeStoreBench.getIntBU     avgt   15   5224.179 ?  7.839  ns/op
MergeStoreBench.getIntBV     avgt   15   1206.975 ?  1.428  ns/op
MergeStoreBench.getIntL      avgt   15   6176.666 ?  8.032  ns/op
MergeStoreBench.getIntLU     avgt   15   5158.029 ? 12.413  ns/op
MergeStoreBench.getIntLV     avgt   15   2557.943 ?  5.163  ns/op
MergeStoreBench.getIntRB     avgt   15   6881.800 ? 32.049  ns/op
MergeStoreBench.getIntRBU    avgt   15   5764.875 ?  4.086  ns/op
MergeStoreBench.getIntRL     avgt   15   6629.408 ? 14.331  ns/op
MergeStoreBench.getIntRLU    avgt   15   5743.813 ?  5.729  ns/op
MergeStoreBench.getIntRU     avgt   15   2543.876 ?  3.792  ns/op
MergeStoreBench.getIntU      avgt   15   2540.823 ?  2.672  ns/op
MergeStoreBench.getLongB     avgt   15  12082.300 ? 13.923  ns/op
MergeStoreBench.getLongBU    avgt   15   9754.161 ?  7.065  ns/op
MergeStoreBench.getLongBV    avgt   15   2591.503 ?  3.580  ns/op
MergeStoreBench.getLongL     avgt   15  12025.357 ?  9.435  ns/op
MergeStoreBench.getLongLU    avgt   15   9647.499 ? 12.596  ns/op
MergeStoreBench.getLongLV    avgt   15   2557.525 ?  3.723  ns/op
MergeStoreBench.getLongRB    avgt   15  12077.031 ?  6.429  ns/op
MergeStoreBench.getLongRBU   avgt   15   9755.851 ?  9.192  ns/op
MergeStoreBench.getLongRL    avgt   15  12022.155 ? 11.888  ns/op
MergeStoreBench.getLongRLU   avgt   15   9651.847 ?  9.057  ns/op
MergeStoreBench.getLongRU    avgt   15   2545.467 ?  3.683  ns/op
MergeStoreBench.getLongU     avgt   15   2540.537 ?  3.968  ns/op
MergeStoreBench.putChars4    avgt   15   8486.924 ? 12.666  ns/op
MergeStoreBench.putChars4UB  avgt   15   3832.538 ?  8.480  ns/op
MergeStoreBench.putChars4UC  avgt   15   4483.421 ? 22.842  ns/op
MergeStoreBench.setIntB      avgt   15   5099.769 ?  9.492  ns/op
MergeStoreBench.setIntBU     avgt   15   5098.512 ?  6.167  ns/op
MergeStoreBench.setIntBV     avgt   15   1225.143 ?  1.517  ns/op
MergeStoreBench.setIntL      avgt   15   2765.216 ?  4.786  ns/op
MergeStoreBench.setIntLU     avgt   15   2572.634 ?  3.842  ns/op
MergeStoreBench.setIntLV     avgt   15   5108.887 ?  9.307  ns/op
MergeStoreBench.setIntRL     avgt   15   5289.427 ?  6.990  ns/op
MergeStoreBench.setIntRLU    avgt   15   5125.660 ?  2.263  ns/op
MergeStoreBench.setIntRU     avgt   15   5103.037 ?  9.952  ns/op
MergeStoreBench.setIntU      avgt   15   5082.633 ?  2.402  ns/op
MergeStoreBench.setLongB     avgt   15  10246.317 ? 13.302  ns/op
MergeStoreBench.setLongBU    avgt   15  10237.962 ? 12.100  ns/op
MergeStoreBench.setLongBV    avgt   15   2664.246 ?  2.424  ns/op
MergeStoreBench.setLongL     avgt   15   6307.145 ?  6.938  ns/op
MergeStoreBench.setLongLU    avgt   15   2928.025 ? 23.216  ns/op
MergeStoreBench.setLongLV    avgt   15   2684.893 ? 11.599  ns/op
MergeStoreBench.setLongRB    avgt   15  10250.966 ? 10.106  ns/op
MergeStoreBench.setLongRBU   avgt   15  10265.991 ? 54.882  ns/op
MergeStoreBench.setLongRL    avgt   15   6648.075 ? 15.245  ns/op
MergeStoreBench.setLongRLU   avgt   15   3227.649 ?  2.058  ns/op
MergeStoreBench.setLongRU    avgt   15   2610.769 ?  1.971  ns/op
MergeStoreBench.setLongU     avgt   15   2594.423 ?  1.751  ns/op
```

## 3. MacBook 2018 i9 (x64)
* CPU Intel i9
```
Benchmark                    Mode  Cnt      Score      Error  Units
MergeStoreBench.getIntB      avgt   15  12053.315 ?   42.057  ns/op
MergeStoreBench.getIntBU     avgt   15   7622.677 ?   30.494  ns/op
MergeStoreBench.getIntBV     avgt   15    306.368 ?   13.465  ns/op
MergeStoreBench.getIntL      avgt   15  11284.036 ?  393.413  ns/op
MergeStoreBench.getIntLU     avgt   15   7614.109 ?   26.790  ns/op
MergeStoreBench.getIntLV     avgt   15   1953.045 ?   13.911  ns/op
MergeStoreBench.getIntRB     avgt   15  12990.898 ?  244.298  ns/op
MergeStoreBench.getIntRBU    avgt   15   8184.995 ?   25.344  ns/op
MergeStoreBench.getIntRL     avgt   15  11975.442 ?   41.811  ns/op
MergeStoreBench.getIntRLU    avgt   15   8107.313 ?   16.826  ns/op
MergeStoreBench.getIntRU     avgt   15   2430.246 ?   17.050  ns/op
MergeStoreBench.getIntU      avgt   15   2205.792 ?    8.931  ns/op
MergeStoreBench.getLongB     avgt   15  23384.623 ?  104.769  ns/op
MergeStoreBench.getLongBU    avgt   15  14576.762 ?  142.239  ns/op
MergeStoreBench.getLongBV    avgt   15    826.215 ?   18.067  ns/op
MergeStoreBench.getLongL     avgt   15  21957.107 ?   63.268  ns/op
MergeStoreBench.getLongLU    avgt   15  15004.346 ? 1022.921  ns/op
MergeStoreBench.getLongLV    avgt   15   1844.468 ?   32.287  ns/op
MergeStoreBench.getLongRB    avgt   15  21928.111 ?  105.796  ns/op
MergeStoreBench.getLongRBU   avgt   15  13521.400 ?  106.581  ns/op
MergeStoreBench.getLongRL    avgt   15  20571.085 ?  224.015  ns/op
MergeStoreBench.getLongRLU   avgt   15  13442.097 ?  190.322  ns/op
MergeStoreBench.getLongRU    avgt   15   2915.591 ?   44.450  ns/op
MergeStoreBench.getLongU     avgt   15   2871.738 ?   44.636  ns/op
MergeStoreBench.putChars4    avgt   15   5664.439 ?   82.814  ns/op
MergeStoreBench.putChars4UB  avgt   15   3591.503 ?   40.047  ns/op
MergeStoreBench.putChars4UC  avgt   15   8269.822 ?  248.517  ns/op
MergeStoreBench.setIntB      avgt   15   9600.588 ?   35.464  ns/op
MergeStoreBench.setIntBU     avgt   15  11371.159 ?  100.354  ns/op
MergeStoreBench.setIntBV     avgt   15    527.598 ?   15.460  ns/op
MergeStoreBench.setIntL      avgt   15   2255.827 ?   36.031  ns/op
MergeStoreBench.setIntLU     avgt   15   4997.261 ?   51.218  ns/op
MergeStoreBench.setIntLV     avgt   15    720.293 ?   15.675  ns/op
MergeStoreBench.setIntRL     avgt   15   5178.248 ?  128.576  ns/op
MergeStoreBench.setIntRLU    avgt   15   8181.593 ?  171.579  ns/op
MergeStoreBench.setIntRU     avgt   15   1015.409 ?   11.234  ns/op
MergeStoreBench.setIntU      avgt   15    812.079 ?    5.098  ns/op
MergeStoreBench.setLongB     avgt   15  17720.004 ?  212.212  ns/op
MergeStoreBench.setLongBU    avgt   15  26302.538 ?  248.471  ns/op
MergeStoreBench.setLongBV    avgt   15   1050.536 ?   17.069  ns/op
MergeStoreBench.setLongL     avgt   15   3720.698 ?   80.476  ns/op
MergeStoreBench.setLongLU    avgt   15   5314.899 ?  125.283  ns/op
MergeStoreBench.setLongLV    avgt   15   1059.765 ?   28.988  ns/op
MergeStoreBench.setLongRB    avgt   15  18795.109 ?  395.976  ns/op
MergeStoreBench.setLongRBU   avgt   15  26875.723 ?  170.372  ns/op
MergeStoreBench.setLongRL    avgt   15   4256.157 ?  130.789  ns/op
MergeStoreBench.setLongRLU   avgt   15   4432.135 ?   39.165  ns/op
MergeStoreBench.setLongRU    avgt   15   1042.376 ?    7.096  ns/op
MergeStoreBench.setLongU     avgt   15   1048.704 ?   15.113  ns/op
```

## 4. Aliyun ecs.c8a (x64)
* CPU AMD EPYCTM Genoa
```
Benchmark                    Mode  Cnt      Score     Error  Units
MergeStoreBench.getIntB      avgt   15  11948.908 ±  13.555  ns/op
MergeStoreBench.getIntBU     avgt   15   9039.493 ±   9.438  ns/op
MergeStoreBench.getIntBV     avgt   15    303.690 ±   0.242  ns/op
MergeStoreBench.getIntL      avgt   15  10963.232 ± 350.804  ns/op
MergeStoreBench.getIntLU     avgt   15   8866.635 ±   9.003  ns/op
MergeStoreBench.getIntLV     avgt   15   2225.001 ±   0.893  ns/op
MergeStoreBench.getIntRB     avgt   15  12324.856 ±  11.873  ns/op
MergeStoreBench.getIntRBU    avgt   15  11109.184 ±   7.134  ns/op
MergeStoreBench.getIntRL     avgt   15  11200.722 ±  11.539  ns/op
MergeStoreBench.getIntRLU    avgt   15   9344.343 ±   9.064  ns/op
MergeStoreBench.getIntRU     avgt   15   2506.691 ±   1.503  ns/op
MergeStoreBench.getIntU      avgt   15   2493.958 ±   1.378  ns/op
MergeStoreBench.getLongB     avgt   15  26822.202 ±  30.492  ns/op
MergeStoreBench.getLongBU    avgt   15  14193.846 ±  18.017  ns/op
MergeStoreBench.getLongBV    avgt   15    601.866 ±   0.528  ns/op
MergeStoreBench.getLongL     avgt   15  26832.295 ±  24.334  ns/op
MergeStoreBench.getLongLU    avgt   15  14510.744 ±  23.002  ns/op
MergeStoreBench.getLongLV    avgt   15   2226.078 ±   0.596  ns/op
MergeStoreBench.getLongRB    avgt   15  26841.330 ±  33.271  ns/op
MergeStoreBench.getLongRBU   avgt   15  14191.363 ±   7.713  ns/op
MergeStoreBench.getLongRL    avgt   15  26855.962 ±  36.082  ns/op
MergeStoreBench.getLongRLU   avgt   15  14512.040 ±  21.924  ns/op
MergeStoreBench.getLongRU    avgt   15   3059.392 ±   1.277  ns/op
MergeStoreBench.getLongU     avgt   15   3048.382 ±   0.577  ns/op
MergeStoreBench.putChars4    avgt   15  13413.444 ±  17.716  ns/op
MergeStoreBench.putChars4UB  avgt   15   4200.660 ±   3.936  ns/op
MergeStoreBench.putChars4UC  avgt   15   3378.168 ±   4.887  ns/op
MergeStoreBench.setIntB      avgt   15   8033.119 ±   9.816  ns/op
MergeStoreBench.setIntBU     avgt   15  10327.278 ±  34.084  ns/op
MergeStoreBench.setIntBV     avgt   15    596.357 ±   2.084  ns/op
MergeStoreBench.setIntL      avgt   15   2539.184 ±   6.076  ns/op
MergeStoreBench.setIntLU     avgt   15   6113.574 ±  60.507  ns/op
MergeStoreBench.setIntLV     avgt   15    602.886 ±   0.557  ns/op
MergeStoreBench.setIntRL     avgt   15   6214.554 ±  10.837  ns/op
MergeStoreBench.setIntRLU    avgt   15   8316.629 ±  36.541  ns/op
MergeStoreBench.setIntRU     avgt   15    635.285 ±   0.964  ns/op
MergeStoreBench.setIntU      avgt   15    608.552 ±   0.667  ns/op
MergeStoreBench.setLongB     avgt   15  17178.491 ±  18.636  ns/op
MergeStoreBench.setLongBU    avgt   15  21385.713 ±  54.828  ns/op
MergeStoreBench.setLongBV    avgt   15   1182.909 ±   1.334  ns/op
MergeStoreBench.setLongL     avgt   15   3341.141 ±   2.698  ns/op
MergeStoreBench.setLongLU    avgt   15   6203.789 ±   7.159  ns/op
MergeStoreBench.setLongLV    avgt   15   1192.361 ±   1.132  ns/op
MergeStoreBench.setLongRB    avgt   15  17931.830 ±  27.894  ns/op
MergeStoreBench.setLongRBU   avgt   15  21372.452 ±  43.062  ns/op
MergeStoreBench.setLongRL    avgt   15   4027.845 ±   4.303  ns/op
MergeStoreBench.setLongRLU   avgt   15   4846.106 ±   5.258  ns/op
MergeStoreBench.setLongRU    avgt   15   1166.981 ±   1.182  ns/op
MergeStoreBench.setLongU     avgt   15   1192.910 ±   0.900  ns/op
```

## 5. Aliyun ecs.c8i (x64)
CPU CPU Intel® Xeon® Emerald
```
Benchmark                    Mode  Cnt      Score     Error  Units
MergeStoreBench.getIntB      avgt   15  10511.860 ±  15.645  ns/op
MergeStoreBench.getIntBU     avgt   15   9266.039 ±   6.845  ns/op
MergeStoreBench.getIntBV     avgt   15    255.539 ±   0.452  ns/op
MergeStoreBench.getIntL      avgt   15   9693.543 ±  49.901  ns/op
MergeStoreBench.getIntLU     avgt   15   8985.904 ±   5.328  ns/op
MergeStoreBench.getIntLV     avgt   15   2571.258 ±   1.400  ns/op
MergeStoreBench.getIntRB     avgt   15  11282.010 ±   6.479  ns/op
MergeStoreBench.getIntRBU    avgt   15  10401.199 ± 106.579  ns/op
MergeStoreBench.getIntRL     avgt   15  10570.203 ±   5.275  ns/op
MergeStoreBench.getIntRLU    avgt   15   9434.166 ±   3.031  ns/op
MergeStoreBench.getIntRU     avgt   15   2330.003 ±   1.722  ns/op
MergeStoreBench.getIntU      avgt   15   2307.830 ±   2.051  ns/op
MergeStoreBench.getLongB     avgt   15  21702.728 ±  34.799  ns/op
MergeStoreBench.getLongBU    avgt   15  14699.315 ±  21.855  ns/op
MergeStoreBench.getLongBV    avgt   15    653.769 ±   2.660  ns/op
MergeStoreBench.getLongL     avgt   15  21588.872 ±  34.959  ns/op
MergeStoreBench.getLongLU    avgt   15  14352.064 ±  30.938  ns/op
MergeStoreBench.getLongLV    avgt   15   2576.589 ±   1.143  ns/op
MergeStoreBench.getLongRB    avgt   15  21687.600 ±   7.631  ns/op
MergeStoreBench.getLongRBU   avgt   15  14690.320 ±   6.145  ns/op
MergeStoreBench.getLongRL    avgt   15  21586.496 ±   8.444  ns/op
MergeStoreBench.getLongRLU   avgt   15  14351.684 ±  22.078  ns/op
MergeStoreBench.getLongRU    avgt   15   2987.939 ±   3.656  ns/op
MergeStoreBench.getLongU     avgt   15   2943.729 ±   1.873  ns/op
MergeStoreBench.putChars4    avgt   15  10448.060 ±  29.619  ns/op
MergeStoreBench.putChars4UB  avgt   15   3024.418 ±   6.954  ns/op
MergeStoreBench.putChars4UC  avgt   15   5318.289 ±   5.717  ns/op
MergeStoreBench.setIntB      avgt   15   6892.288 ±  13.003  ns/op
MergeStoreBench.setIntBU     avgt   15  10154.150 ±  10.138  ns/op
MergeStoreBench.setIntBV     avgt   15    900.327 ±   4.325  ns/op
MergeStoreBench.setIntL      avgt   15   2889.800 ±   4.134  ns/op
MergeStoreBench.setIntLU     avgt   15   5293.870 ±  55.876  ns/op
MergeStoreBench.setIntLV     avgt   15    951.217 ±   1.564  ns/op
MergeStoreBench.setIntRL     avgt   15   5995.747 ±  15.187  ns/op
MergeStoreBench.setIntRLU    avgt   15   7268.531 ± 117.289  ns/op
MergeStoreBench.setIntRU     avgt   15    962.060 ±   2.258  ns/op
MergeStoreBench.setIntU      avgt   15    992.406 ±   1.464  ns/op
MergeStoreBench.setLongB     avgt   15  15876.943 ±  23.332  ns/op
MergeStoreBench.setLongBU    avgt   15  22886.194 ±  55.065  ns/op
MergeStoreBench.setLongBV    avgt   15   1814.030 ±   8.036  ns/op
MergeStoreBench.setLongL     avgt   15   4326.525 ±  42.742  ns/op
MergeStoreBench.setLongLU    avgt   15   5411.575 ±  34.772  ns/op
MergeStoreBench.setLongLV    avgt   15   1902.140 ±  22.427  ns/op
MergeStoreBench.setLongRB    avgt   15  16994.756 ±  49.498  ns/op
MergeStoreBench.setLongRBU   avgt   15  24946.833 ±  70.678  ns/op
MergeStoreBench.setLongRL    avgt   15   4489.504 ±   7.899  ns/op
MergeStoreBench.setLongRLU   avgt   15   5003.101 ±   8.632  ns/op
MergeStoreBench.setLongRU    avgt   15   1845.570 ±  17.437  ns/op
MergeStoreBench.setLongU     avgt   15   1927.502 ±  12.616  ns/op
```

## 6. Aliyun ecs.c8y (aarch64)
* CPU Aliyun Yitian 710
```
Benchmark                    Mode  Cnt      Score    Error  Units
MergeStoreBench.getIntB      avgt   15   7696.654 ±  5.527  ns/op
MergeStoreBench.getIntBU     avgt   15   6578.620 ±  8.603  ns/op
MergeStoreBench.getIntBV     avgt   15   1361.366 ±  0.378  ns/op
MergeStoreBench.getIntL      avgt   15   6875.555 ±  2.211  ns/op
MergeStoreBench.getIntLU     avgt   15   6058.464 ±  5.285  ns/op
MergeStoreBench.getIntLV     avgt   15   2755.079 ±  0.236  ns/op
MergeStoreBench.getIntRB     avgt   15   8247.168 ±  1.319  ns/op
MergeStoreBench.getIntRBU    avgt   15   7272.366 ±  7.216  ns/op
MergeStoreBench.getIntRL     avgt   15   7694.302 ±  1.585  ns/op
MergeStoreBench.getIntRLU    avgt   15   6690.716 ±  5.057  ns/op
MergeStoreBench.getIntRU     avgt   15   2818.729 ±  2.252  ns/op
MergeStoreBench.getIntU      avgt   15   2862.146 ±  1.149  ns/op
MergeStoreBench.getLongB     avgt   15  13812.327 ±  8.392  ns/op
MergeStoreBench.getLongBU    avgt   15  11798.513 ±  6.103  ns/op
MergeStoreBench.getLongBV    avgt   15   2793.796 ±  1.214  ns/op
MergeStoreBench.getLongL     avgt   15  13313.537 ± 21.096  ns/op
MergeStoreBench.getLongLU    avgt   15  11223.532 ±  6.538  ns/op
MergeStoreBench.getLongLV    avgt   15   2760.778 ±  0.919  ns/op
MergeStoreBench.getLongRB    avgt   15  13812.247 ±  5.342  ns/op
MergeStoreBench.getLongRBU   avgt   15  11793.724 ±  3.192  ns/op
MergeStoreBench.getLongRL    avgt   15  13301.615 ± 29.685  ns/op
MergeStoreBench.getLongRLU   avgt   15  11220.292 ±  7.863  ns/op
MergeStoreBench.getLongRU    avgt   15   2836.905 ±  0.734  ns/op
MergeStoreBench.getLongU     avgt   15   2868.106 ±  2.030  ns/op
MergeStoreBench.putChars4    avgt   15   8893.061 ± 20.336  ns/op
MergeStoreBench.putChars4UB  avgt   15   5500.252 ±  3.129  ns/op
MergeStoreBench.putChars4UC  avgt   15   5112.958 ±  9.616  ns/op
MergeStoreBench.setIntB      avgt   15   6064.480 ±  5.071  ns/op
MergeStoreBench.setIntBU     avgt   15   6658.363 ±  6.483  ns/op
MergeStoreBench.setIntBV     avgt   15   1363.732 ±  0.392  ns/op
MergeStoreBench.setIntL      avgt   15   2826.259 ±  1.089  ns/op
MergeStoreBench.setIntLU     avgt   15   2767.453 ±  0.486  ns/op
MergeStoreBench.setIntLV     avgt   15   5512.036 ±  1.809  ns/op
MergeStoreBench.setIntRL     avgt   15   5523.302 ±  8.156  ns/op
MergeStoreBench.setIntRLU    avgt   15   5626.804 ±  1.776  ns/op
MergeStoreBench.setIntRU     avgt   15   5584.846 ±  2.153  ns/op
MergeStoreBench.setIntU      avgt   15   5466.451 ±  1.700  ns/op
MergeStoreBench.setLongB     avgt   15  13527.629 ±  5.837  ns/op
MergeStoreBench.setLongBU    avgt   15  13613.672 ± 17.990  ns/op
MergeStoreBench.setLongBV    avgt   15   2797.371 ±  1.109  ns/op
MergeStoreBench.setLongL     avgt   15   5550.005 ± 32.171  ns/op
MergeStoreBench.setLongLU    avgt   15   4132.607 ±  2.307  ns/op
MergeStoreBench.setLongLV    avgt   15   2787.649 ±  0.913  ns/op
MergeStoreBench.setLongRB    avgt   15  14302.186 ±  8.402  ns/op
MergeStoreBench.setLongRBU   avgt   15  14508.247 ± 19.711  ns/op
MergeStoreBench.setLongRL    avgt   15   6669.507 ± 13.287  ns/op
MergeStoreBench.setLongRLU   avgt   15   4832.744 ±  5.710  ns/op
MergeStoreBench.setLongRU    avgt   15   3197.387 ±  1.429  ns/op
MergeStoreBench.setLongU     avgt   15   2800.247 ±  1.961  ns/op
```
