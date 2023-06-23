# Commands

```
git clone https://github.com/wenshao/jdk
cd jdk
git checkout optimize_to_hex_string
bash configure
make images
sh make/devkit/createJMHBundle.sh
bash configure --with-jmh=build/jmh/jars
make test TEST="micro:java.lang.Longs.toHexStringSmall"
make test TEST="micro:java.lang.Longs.toHexStringBig"  
make test TEST="micro:java.lang.Integers.toHexStringTiny" 
make test TEST="micro:java.lang.Integers.toHexStringSmall"
make test TEST="micro:java.lang.Integers.toHexStringBig"
```

* branch https://github.com/wenshao/jdk/tree/optimize_to_hex_string

# 1. MacBook Pro M1 Max

* Longs.toHexStringSmall (+126.20%)
``` diff
 Benchmark               (size)  Mode  Cnt  Score   Error  Units
-Longs.toHexStringSmall     500  avgt   15  4.488 ± 0.335  us/op
+Longs.toHexStringSmall     500  avgt   15  1.984 ± 0.013  us/op
```

* Longs.toHexStringBig (+175.08%)
``` diff
 Benchmark             (size)  Mode  Cnt  Score   Error  Units
-Longs.toHexStringBig     500  avgt   15  7.686 ± 2.097  us/op
+Longs.toHexStringBig     500  avgt   15  2.794 ± 0.013  us/op
```

* Integers.toHexStringTiny (+70.03%)
``` diff
 Benchmark                 (size)  Mode  Cnt  Score   Error  Units
-Integers.toHexStringTiny     500  avgt   15  3.416 ± 0.101  us/op
+Integers.toHexStringTiny     500  avgt   15  2.009 ± 0.141  us/op
```

* Integers.toHexStringSmall (+149.67%)
``` diff
 Benchmark                  (size)  Mode  Cnt  Score   Error  Units
-Integers.toHexStringSmall     500  avgt   15  5.408 ± 0.855  us/op
+Integers.toHexStringSmall     500  avgt   15  2.166 ± 0.408  us/op
```

* Integers.toHexStringBig + (708.08%)
``` diff
 Benchmark                (size)  Mode  Cnt   Score   Error  Units
-Integers.toHexStringBig     500  avgt   15  14.885 ± 1.780  us/op
+Integers.toHexStringBig     500  avgt   15  1.842 ± 0.006  us/op
```

# 2. MacBookPro M1 Pro

* Longs.toHexStringSmall (+67.26%)
``` diff
 Benchmark               (size)  Mode  Cnt  Score   Error  Units
-Longs.toHexStringSmall     500  avgt   15  3.270 ± 0.086  us/op
+Longs.toHexStringSmall     500  avgt   15  1.955 ± 0.015  us/op
```

* Longs.toHexStringBig (+84.21%)
``` diff
 Benchmark             (size)  Mode  Cnt  Score   Error  Units
-Longs.toHexStringBig     500  avgt   15  5.285 ± 0.147  us/op
+Longs.toHexStringBig     500  avgt   15  2.869 ± 0.016  us/op
```

* Integers.toHexStringTiny (+49.92%)
``` diff
 Benchmark                 (size)  Mode  Cnt  Score   Error  Units
-Integers.toHexStringTiny     500  avgt   15  2.910 ± 0.006  us/op
+Integers.toHexStringTiny     500  avgt   15  1.941 ± 0.013  us/op
```

* Integers.toHexStringSmall (+40.57%)
``` diff
 Benchmark                  (size)  Mode  Cnt  Score   Error  Units
-Integers.toHexStringSmall     500  avgt   15  3.059 ± 0.228  us/op
+Integers.toHexStringSmall     500  avgt   15  2.176 ± 0.439  us/op
```

* Integers.toHexStringBig (+310.84%)
``` diff
 Benchmark                (size)  Mode  Cnt  Score   Error  Units
-Integers.toHexStringBig     500  avgt   15  8.788 ± 2.446  us/op
+Integers.toHexStringBig     500  avgt   15  2.139 ± 0.360  us/op
```

# 3. MacBook 2016 i9

* Longs.toHexStringSmall (+31.27%)
``` diff
 Benchmark               (size)  Mode  Cnt  Score   Error  Units
-Longs.toHexStringSmall     500  avgt   15  4.218 ± 0.054  us/op
+Longs.toHexStringSmall     500  avgt   15  3.213 ± 0.109  us/op
```

* Longs.toHexStringBig (+56.08%)
``` diff
 Benchmark             (size)  Mode  Cnt  Score   Error  Units
-Longs.toHexStringBig     500  avgt   15  6.231 ± 0.095  us/op
+Longs.toHexStringBig     500  avgt   15  3.992 ± 0.042  us/op
```

* Integers.toHexStringTiny (+81.38%)
``` diff
 Benchmark                 (size)  Mode  Cnt  Score   Error  Units
-Integers.toHexStringTiny     500  avgt   15  3.965 ± 0.040  us/op
+Integers.toHexStringTiny     500  avgt   15  2.186 ± 0.024  us/op
```

* Integers.toHexStringSmall (+82.45%)
``` diff
 Benchmark                  (size)  Mode  Cnt  Score   Error  Units
-Integers.toHexStringSmall     500  avgt   15  4.264 ± 0.043  us/op
+Integers.toHexStringSmall     500  avgt   15  2.337 ± 0.026  us/op
```

* Integers.toHexStringBig (+95.43%)
``` diff
 Benchmark                (size)  Mode  Cnt  Score   Error  Units
-Integers.toHexStringBig     500  avgt   15  5.568 ± 0.103  us/op
+Integers.toHexStringBig     500  avgt   15  2.849 ± 0.033  us/op
```

# 4. aliyun_ecs_c8i.xlarge

* Longs.toHexStringSmall (+32.54%)
``` diff
 Benchmark               (size)  Mode  Cnt  Score   Error  Units
-Longs.toHexStringSmall     500  avgt   15  4.394 ± 0.017  us/op
+Longs.toHexStringSmall     500  avgt   15  3.315 ± 0.022  us/op
```

* Longs.toHexStringBig (+39.27%)
``` diff
 Benchmark             (size)  Mode  Cnt  Score   Error  Units
-Longs.toHexStringBig     500  avgt   15  6.028 ± 0.028  us/op
+Longs.toHexStringBig     500  avgt   15  4.328 ± 0.016  us/op
```

* Integers.toHexStringTiny (+25.35%)
``` diff
 Benchmark                 (size)  Mode  Cnt  Score   Error  Units
-Integers.toHexStringTiny     500  avgt   15  3.940 ± 0.061  us/op
+Integers.toHexStringTiny     500  avgt   15  3.143 ± 0.017  us/op
```

* Integers.toHexStringSmall (+38.20%)
``` diff
 Benchmark                  (size)  Mode  Cnt  Score   Error  Units
-Integers.toHexStringSmall     500  avgt   15  4.424 ± 0.016  us/op
+Integers.toHexStringSmall     500  avgt   15  3.201 ± 0.017  us/op
```

* Integers.toHexStringBig (+48.78%) 
``` diff
 Benchmark                (size)  Mode  Cnt  Score   Error  Units
-Integers.toHexStringBig     500  avgt   15  5.252 ± 0.016  us/op
+Integers.toHexStringBig     500  avgt   15  3.530 ± 0.011  us/op
```

# 5. aliyun_ecs_c8a.xlarge

* Longs.toHexStringSmall (+85.68%)
``` diff
 Benchmark               (size)  Mode  Cnt  Score   Error  Units
-Longs.toHexStringSmall     500  avgt   15  3.996 ± 0.184  us/op
+Longs.toHexStringSmall     500  avgt   15  2.152 ± 0.007  us/op
```

* Longs.toHexStringBig (+72.66%)
``` diff
 Benchmark             (size)  Mode  Cnt  Score   Error  Units
-Longs.toHexStringBig     500  avgt   15  6.242 ± 0.006  us/op
+Longs.toHexStringBig     500  avgt   15  3.615 ± 0.039  us/op
```

* Integers.toHexStringTiny (+55.09%)
``` diff
 Benchmark                 (size)  Mode  Cnt  Score   Error  Units
-Integers.toHexStringTiny     500  avgt   15  3.288 ± 0.037  us/op
+Integers.toHexStringTiny     500  avgt   15  2.120 ± 0.001  us/op
```

* Integers.toHexStringSmall (+77.20%)
``` diff
 Benchmark                  (size)  Mode  Cnt  Score   Error  Units
-Integers.toHexStringSmall     500  avgt   15  4.127 ± 0.059  us/op
+Integers.toHexStringSmall     500  avgt   15  2.329 ± 0.004  us/op
```

* Integers.toHexStringBig (+108.30%)
``` diff
 Benchmark                (size)  Mode  Cnt  Score   Error  Units
-Integers.toHexStringBig     500  avgt   15  5.591 ± 0.032  us/op
+Integers.toHexStringBig     500  avgt   15  2.684 ± 0.004  us/op
```

# 6. aliyun_ecs_c8y.xlarge

* Longs.toHexStringSmall (+1.29%)
``` diff
 Benchmark               (size)  Mode  Cnt  Score   Error  Units
-Longs.toHexStringSmall     500  avgt   15  6.735 ± 0.366  us/op
+Longs.toHexStringSmall     500  avgt   15  6.649 ± 0.393  us/op
```

* Longs.toHexStringBig (+19.57%)
``` diff
 Benchmark             (size)  Mode  Cnt  Score   Error  Units
-Longs.toHexStringBig     500  avgt   15  9.473 ± 0.497  us/op
+Longs.toHexStringBig     500  avgt   15  7.922 ± 0.403  us/op
```

* Integers.toHexStringTiny (+10.15%)
``` diff
 Benchmark                 (size)  Mode  Cnt  Score   Error  Units
-Integers.toHexStringTiny     500  avgt   15  6.629 ± 0.270  us/op
+Integers.toHexStringTiny     500  avgt   15  6.018 ± 0.309  us/op
```

* Integers.toHexStringSmall (-15.59%)
``` diff
 Benchmark                  (size)  Mode  Cnt  Score   Error  Units
-Integers.toHexStringSmall     500  avgt   15  6.571 ± 0.338  us/op
+Integers.toHexStringSmall     500  avgt   15  7.785 ± 0.296  us/op
```

* Integers.toHexStringBig (+22.87%)
``` diff
 Benchmark                (size)  Mode  Cnt  Score   Error  Units
-Integers.toHexStringBig     500  avgt   15  7.460 ± 0.383  us/op
+Integers.toHexStringBig     500  avgt   15  6.071 ± 0.276  us/op
```

# 7. Orange Pi 5 Plus

* Longs.toHexStringSmall (+28.66%)
``` diff
 Benchmark               (size)  Mode  Cnt  Score   Error  Units
-Longs.toHexStringSmall     500  avgt   15  9.602 ± 0.196  us/op
+Longs.toHexStringSmall     500  avgt   15  7.463 ± 0.142  us/op
```

* Longs.toHexStringBig (+58.96%)
``` diff
 Benchmark             (size)  Mode  Cnt   Score   Error  Units
-Longs.toHexStringBig     500  avgt   15  15.183 ± 0.312  us/op
+Longs.toHexStringBig     500  avgt   15  9.551 ± 0.151  us/op
```

* Integers.toHexStringTiny (+18.86%)
``` diff
 Benchmark                 (size)  Mode  Cnt  Score   Error  Units
-Integers.toHexStringTiny     500  avgt   15  8.394 ± 0.164  us/op
+Integers.toHexStringTiny     500  avgt   15  7.062 ± 0.151  us/op
```

* Integers.toHexStringSmall (+29.23%)
``` diff
 Benchmark                  (size)  Mode  Cnt  Score   Error  Units
-Integers.toHexStringSmall     500  avgt   15  9.092 ± 0.238  us/op
+Integers.toHexStringSmall     500  avgt   15  7.035 ± 0.164  us/op
```

* Integers.toHexStringBig (+66.97%)
``` diff
 Benchmark                (size)  Mode  Cnt   Score   Error  Units
-Integers.toHexStringBig     500  avgt   15  12.398 ± 0.219  us/op
+Integers.toHexStringBig     500  avgt   15  7.425 ± 0.142  us/op
```
