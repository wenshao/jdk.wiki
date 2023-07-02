Optimization for StringLatin UpperLower

* branch https://github.com/wenshao/jdk/tree/optimization_for_string_latin1_upper_lower

# Benchmark Result

```
sh make/devkit/createJMHBundle.sh
bash configure --with-jmh=build/jmh/jars
make test TEST="micro:java.lang.StringUpperLower.*"
```


## 1. [aliyun_ecs_c8i.xlarge](https://help.aliyun.com/document_detail/25378.html#c8i)
* cpu : intel xeon sapphire rapids (x64)

``` diff
-Benchmark                      Mode  Cnt   Score   Error  Units (baseline)
-StringUpperLower.lowerToLower  avgt   15  27.180 ± 0.017  ns/op
-StringUpperLower.lowerToUpper  avgt   15  47.196 ± 0.066  ns/op
-StringUpperLower.mixedToLower  avgt   15  32.307 ± 0.072  ns/op
-StringUpperLower.mixedToUpper  avgt   15  44.005 ± 0.414  ns/op
-StringUpperLower.upperToLower  avgt   15  32.310 ± 0.033  ns/op
-StringUpperLower.upperToUpper  avgt   15  42.053 ± 0.341  ns/op

+Benchmark                      Mode  Cnt   Score   Error  Units (PR)
+StringUpperLower.lowerToLower  avgt   15  21.479 ± 0.046  ns/op (+26.54%)
+StringUpperLower.lowerToUpper  avgt   15  46.519 ± 0.115  ns/op (+1.45%)
+StringUpperLower.mixedToLower  avgt   15  31.985 ± 0.049  ns/op (+1%)
+StringUpperLower.mixedToUpper  avgt   15  42.131 ± 0.572  ns/op (+4.44%)
+StringUpperLower.upperToLower  avgt   15  31.990 ± 0.059  ns/op (+1%)
+StringUpperLower.upperToUpper  avgt   15  17.399 ± 0.812  ns/op (+141.69%)
```

## 2. [aliyun_ecs_c8a.xlarge](https://help.aliyun.com/document_detail/25378.html#c8a)
* cpu : amd epc genoa (x64)

``` diff
-Benchmark                      Mode  Cnt   Score   Error  Units (baseline)
-StringUpperLower.lowerToLower  avgt   15  22.164 ± 0.021  ns/op
-StringUpperLower.lowerToUpper  avgt   15  46.113 ± 0.047  ns/op
-StringUpperLower.mixedToLower  avgt   15  28.501 ± 0.037  ns/op
-StringUpperLower.mixedToUpper  avgt   15  38.782 ± 0.038  ns/op
-StringUpperLower.upperToLower  avgt   15  28.625 ± 0.162  ns/op
-StringUpperLower.upperToUpper  avgt   15  27.960 ± 0.038  ns/op

+Benchmark                      Mode  Cnt   Score   Error  Units
+StringUpperLower.lowerToLower  avgt   15  17.970 ± 0.139  ns/op (+23.33)
+StringUpperLower.lowerToUpper  avgt   15  47.386 ± 0.356  ns/op (-2.68%)
+StringUpperLower.mixedToLower  avgt   15  28.417 ± 0.065  ns/op (+2.95%)
+StringUpperLower.mixedToUpper  avgt   15  38.152 ± 0.048  ns/op (+1.65%)
+StringUpperLower.upperToLower  avgt   15  28.516 ± 0.053  ns/op (+3.82%)
+StringUpperLower.upperToUpper  avgt   15  17.415 ± 0.015  ns/op (+60.55%)
```


## 3. [aliyun_ecs_c8y.xlarge](https://help.aliyun.com/document_detail/25378.html#c8y)
* cpu : aliyun yitian 710 (aarch64)
``` diff
-Benchmark                      Mode  Cnt   Score   Error  Units (baseline)
-StringUpperLower.lowerToLower  avgt   15  29.035 ± 0.142  ns/op
-StringUpperLower.lowerToUpper  avgt   15  85.791 ± 0.387  ns/op
-StringUpperLower.mixedToLower  avgt   15  40.410 ± 1.023  ns/op
-StringUpperLower.mixedToUpper  avgt   15  72.904 ± 0.682  ns/op
-StringUpperLower.upperToLower  avgt   15  40.495 ± 0.990  ns/op
-StringUpperLower.upperToUpper  avgt   15  39.665 ± 0.036  ns/op

+Benchmark                      Mode  Cnt   Score   Error  Units (PR)
+StringUpperLower.lowerToLower  avgt   15  22.973 ± 0.094  ns/op (+26.38%)
+StringUpperLower.lowerToUpper  avgt   15  84.468 ± 0.394  ns/op (+1.56%)
+StringUpperLower.mixedToLower  avgt   15  40.289 ± 0.981  ns/op (+0.3%)
+StringUpperLower.mixedToUpper  avgt   15  71.733 ± 0.575  ns/op (+1.63%)
+StringUpperLower.upperToLower  avgt   15  40.499 ± 1.391  ns/op (-0.01%)
+StringUpperLower.upperToUpper  avgt   15  17.550 ± 0.210  ns/op (+126.01%)
```

## 4. MacBookPro M1 Pro
``` diff
-Benchmark                      Mode  Cnt   Score    Error  Units (baseline)
-StringUpperLower.lowerToLower  avgt   15  22.454 ±  0.160  ns/op
-StringUpperLower.lowerToUpper  avgt   15  60.394 ±  8.811  ns/op
-StringUpperLower.mixedToLower  avgt   15  57.825 ± 10.782  ns/op
-StringUpperLower.mixedToUpper  avgt   15  57.414 ±  7.899  ns/op
-StringUpperLower.upperToLower  avgt   15  55.500 ± 10.547  ns/op
-StringUpperLower.upperToUpper  avgt   15  24.637 ±  0.146  ns/op

+Benchmark                      Mode  Cnt   Score    Error  Units (PR)
+StringUpperLower.lowerToLower  avgt   15  18.671 ±  0.078  ns/op (+20.26%)
+StringUpperLower.lowerToUpper  avgt   15  58.938 ±  7.744  ns/op (+2.47%)
+StringUpperLower.mixedToLower  avgt   15  54.670 ±  8.518  ns/op (+5.77)
+StringUpperLower.mixedToUpper  avgt   15  58.308 ±  9.204  ns/op (-1.53%)
+StringUpperLower.upperToLower  avgt   15  58.754 ± 12.526  ns/op (-5.53%)
+StringUpperLower.upperToUpper  avgt   15  10.766 ±  0.063  ns/op (+128.84%)
```

## 5. [Orange Pi 5 Plus](http://www.orangepi.org/html/hardWare/computerAndMicrocontrollers/details/Orange-Pi-5-plus.html)
CPU : Rockchip RK3588 (aarch64)

``` diff
-Benchmark                      Mode  Cnt    Score   Error  Units (baseline)
-StringUpperLower.lowerToLower  avgt   15   64.597 ± 0.211  ns/op
-StringUpperLower.lowerToUpper  avgt   15  146.723 ± 1.420  ns/op
-StringUpperLower.mixedToLower  avgt   15   78.629 ± 0.589  ns/op
-StringUpperLower.mixedToUpper  avgt   15  124.889 ± 1.358  ns/op
-StringUpperLower.upperToLower  avgt   15   78.981 ± 1.318  ns/op
-StringUpperLower.upperToUpper  avgt   15   61.466 ± 0.150  ns/op

+Benchmark                      Mode  Cnt    Score   Error  Units (PR)
+StringUpperLower.lowerToLower  avgt   15   48.033 ± 0.136  ns/op (+34.48%)
+StringUpperLower.lowerToUpper  avgt   15  137.806 ± 4.895  ns/op (+6.47%)
+StringUpperLower.mixedToLower  avgt   15   78.654 ± 0.898  ns/op (-0.03%)
+StringUpperLower.mixedToUpper  avgt   15  122.035 ± 1.322  ns/op (+2.33%)
+StringUpperLower.upperToLower  avgt   15   78.650 ± 1.227  ns/op (+0.42%)
+StringUpperLower.upperToUpper  avgt   15   31.019 ± 0.054  ns/op (+98.15%)
```
