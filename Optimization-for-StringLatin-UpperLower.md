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

+Benchmark                      Mode  Cnt   Score   Error  Units (PR)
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

+Benchmark                      Mode  Cnt   Score   Error  Units (PR)
+StringUpperLower.lowerToLower  avgt   15  18.799 ± 0.186  ns/op (+19.44%)
+StringUpperLower.lowerToUpper  avgt   15  48.393 ± 0.290  ns/op (+24.79%)
+StringUpperLower.mixedToLower  avgt   15  36.386 ± 0.383  ns/op (+58.92%)
+StringUpperLower.mixedToUpper  avgt   15  42.399 ± 0.324  ns/op (+35.41%)
+StringUpperLower.upperToLower  avgt   15  36.310 ± 0.324  ns/op (+52.85%)
+StringUpperLower.upperToUpper  avgt   15  11.066 ± 0.242  ns/op (+122.63%)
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
+StringUpperLower.lowerToLower  avgt   15   47.530 ± 0.239  ns/op (+35.90%)
+StringUpperLower.lowerToUpper  avgt   15  137.493 ± 4.776  ns/op (+6.71%)
+StringUpperLower.mixedToLower  avgt   15   77.964 ± 1.029  ns/op (+0.85%)
+StringUpperLower.mixedToUpper  avgt   15  120.855 ± 0.431  ns/op (+3.33%)
+StringUpperLower.upperToLower  avgt   15   78.622 ± 1.145  ns/op (+0.45%)
+StringUpperLower.upperToUpper  avgt   15   30.867 ± 0.233  ns/op (+99.13%)
```
