# 1. Commands

* branch [optimize_to_string](https://github.com/wenshao/jdk/tree/optimize_to_string)

```
git clone https://github.com/wenshao/jdk
cd jdk
git checkout optimize_to_string
bash configure
make images
sh make/devkit/createJMHBundle.sh
bash configure --with-jmh=build/jmh/jars
make test TEST="micro:java.lang.Integers.toStringTiny" 
make test TEST="micro:java.lang.Integers.toStringSmall"
make test TEST="micro:java.lang.Integers.toStringBig"
make test TEST="micro:java.lang.StringBuilders.toStringCharWithInt8"
```

# 2. MacBookPro M1 Pro

* Integers.toStringTiny (-17.29%)
``` diff
 Benchmark              (size)  Mode  Cnt  Score   Error  Units
-Integers.toStringTiny     500  avgt   15  2.338 ± 0.033  us/op
+Integers.toStringTiny     500  avgt   15  2.827 ± 0.035  us/op
```

* Integers.toStringSmall (+22.06%)
``` diff
 Benchmark               (size)  Mode  Cnt  Score   Error  Units
-Integers.toStringSmall     500  avgt   15  4.465 ± 0.057  us/op
+Integers.toStringSmall     500  avgt   15  3.658 ± 0.296  us/op
```

* Integers.toStringBig (+266.63%)
``` diff
 Benchmark             (size)  Mode  Cnt   Score   Error  Units
-Integers.toStringBig     500  avgt   15  17.866 ± 4.029  us/op
+Integers.toStringBig     500  avgt   15   4.873 ± 0.049  us/op
```

* StringBuilders.toStringCharWithInt8 (+43.17%)
``` diff
 Benchmark                            Mode  Cnt    Score    Error  Units
-StringBuilders.toStringCharWithInt8  avgt   15  149.447 ± 71.284  ns/op
+StringBuilders.toStringCharWithInt8  avgt   15  104.383 ±  0.845  ns/op
```

# 3. [aliyun_c8i.xlarge](https://help.aliyun.com/document_detail/25378.html#c8i)
cpu : intel xeon sapphire rapids (x64)

* Integers.toStringTiny (+6.73%)
``` diff
 Benchmark              (size)  Mode  Cnt  Score   Error  Units
-Integers.toStringTiny     500  avgt   15  3.770 ± 0.060  us/op
+Integers.toStringTiny     500  avgt   15  3.532 ± 0.074  us/op
```

* Integers.toStringSmall (+22.41%)
``` diff
 Benchmark               (size)  Mode  Cnt  Score   Error  Units
-Integers.toStringSmall     500  avgt   15  4.708 ± 0.013  us/op
+Integers.toStringSmall     500  avgt   15  3.846 ± 0.019  us/op
```

* Integers.toStringBig (+30.98%) 
``` diff
 Benchmark             (size)  Mode  Cnt  Score   Error  Units
-Integers.toStringBig     500  avgt   15  6.747 ± 0.018  us/op
+Integers.toStringBig     500  avgt   15  5.151 ± 0.018  us/op
```

* StringBuilders.toStringCharWithInt8 (+23.67%)
``` diff
 Benchmark                            Mode  Cnt   Score   Error  Units
-StringBuilders.toStringCharWithInt8  avgt   15  88.841 ± 0.629  ns/op
+StringBuilders.toStringCharWithInt8  avgt   15  71.835 ± 0.550  ns/op
```

# 4. [aliyun_c8a.xlarge](https://help.aliyun.com/document_detail/25378.html#c8a)
cpu : amd epc genoa (x64)

* Integers.toStringTiny (+3.10%)
``` diff
 Benchmark              (size)  Mode  Cnt  Score   Error  Units
-Integers.toStringTiny     500  avgt   15  2.754 ± 0.007  us/op
+Integers.toStringTiny     500  avgt   15  2.671 ± 0.146  us/op
```

* Integers.toStringSmall (+27.86%)
``` diff
 Benchmark               (size)  Mode  Cnt  Score   Error  Units
-Integers.toStringSmall     500  avgt   15  4.483 ± 0.005  us/op
+Integers.toStringSmall     500  avgt   15  3.506 ± 0.075  us/op
```

* Integers.toStringBig (+35.50%)
``` diff
 Benchmark             (size)  Mode  Cnt  Score   Error  Units
-Integers.toStringBig     500  avgt   15  6.759 ± 0.008  us/op
+Integers.toStringBig     500  avgt   15  4.988 ± 0.024  us/op
```

* StringBuilders.toStringCharWithInt8 (+30.43%)
``` diff
 Benchmark                            Mode  Cnt   Score   Error  Units
-StringBuilders.toStringCharWithInt8  avgt   15  93.128 ± 0.893  ns/op
+StringBuilders.toStringCharWithInt8  avgt   15  71.397 ± 3.055  ns/op
```

# 5. [aliyun_c8y.xlarge](https://help.aliyun.com/document_detail/25378.html#c8y)
cpu : aliyun yitian 710 (aarch64)

* Integers.toStringTiny (-11.37%)
``` diff
 Benchmark              (size)  Mode  Cnt  Score   Error  Units
-Integers.toStringTiny     500  avgt   15  6.200 ± 0.112  us/op
+Integers.toStringTiny     500  avgt   15  6.996 ± 0.162  us/op
```

* Integers.toStringSmall (+0.22%)
``` diff
 Benchmark               (size)  Mode  Cnt  Score   Error  Units
-Integers.toStringSmall     500  avgt   15  7.204 ± 0.153  us/op
+Integers.toStringSmall     500  avgt   15  7.188 ± 0.255  us/op
```

* Integers.toStringBig (+44.12%)
``` diff
 Benchmark             (size)  Mode  Cnt   Score   Error  Units
-Integers.toStringBig     500  avgt   15  11.942 ± 0.249  us/op
+Integers.toStringBig     500  avgt   15   8.286 ± 0.291  us/op
```

* StringBuilders.toStringCharWithInt8 (-43.22%)
``` diff
 Benchmark                            Mode  Cnt   Score   Error  Units
-StringBuilders.toStringCharWithInt8  avgt   15  53.415 ± 0.844  ns/op
+StringBuilders.toStringCharWithInt8  avgt   15  94.085 ± 1.750  ns/op
```

# 6. [Orange Pi 5 Plus](http://www.orangepi.org/html/hardWare/computerAndMicrocontrollers/details/Orange-Pi-5-plus.html)
cpu : RK3588 (aarch64)

* Integers.toStringTiny (-11.14%)
``` diff
 Benchmark              (size)  Mode  Cnt  Score   Error  Units
-Integers.toStringTiny     500  avgt   15  7.981 ± 0.115  us/op
+Integers.toStringTiny     500  avgt   15  8.979 ± 0.147  us/op
```

* Integers.toStringSmall (+33.79%)
``` diff
 Benchmark               (size)  Mode  Cnt   Score   Error  Units
-Integers.toStringSmall     500  avgt   15  12.827 ± 0.190  us/op
+Integers.toStringSmall     500  avgt   15   9.587 ± 0.150  us/op
```

* Integers.toStringBig (+64.91%)
``` diff
 Benchmark             (size)  Mode  Cnt   Score   Error  Units
-Integers.toStringBig     500  avgt   15  20.530 ± 0.219  us/op
+Integers.toStringBig     500  avgt   15  12.449 ± 0.188  us/op
```

* StringBuilders.toStringCharWithInt8 (-41.03%)
``` diff
 Benchmark                            Mode  Cnt   Score   Error  Units
-StringBuilders.toStringCharWithInt8  avgt   15  94.198 ± 2.066  ns/op
+StringBuilders.toStringCharWithInt8  avgt   15  159.761 ± 2.661  ns/op
```
