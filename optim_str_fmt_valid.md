## MacBook Pro 2018 i9
```
-Benchmark                          Mode  Cnt    Score    Error  Units
-StringFormat.complexFormat         avgt   15  912.122 ? 34.311  ns/op
-StringFormat.decimalFormat         avgt   15  434.737 ?  4.024  ns/op
-StringFormat.stringFormat          avgt   15   48.139 ?  1.968  ns/op
-StringFormat.stringIntFormat       avgt   15  125.339 ?  2.774  ns/op
-StringFormat.widthStringFormat     avgt   15   69.466 ?  1.940  ns/op
-StringFormat.widthStringIntFormat  avgt   15  157.615 ?  2.668  ns/op

+Benchmark                          Mode  Cnt    Score    Error  Units
+StringFormat.complexFormat         avgt   15  897.634 ? 13.848  ns/op
+StringFormat.decimalFormat         avgt   15  432.825 ?  3.611  ns/op
+StringFormat.stringFormat          avgt   15   49.308 ?  1.534  ns/op
+StringFormat.stringIntFormat       avgt   15  123.183 ?  2.785  ns/op
+StringFormat.widthStringFormat     avgt   15   68.166 ?  3.025  ns/op
+StringFormat.widthStringIntFormat  avgt   15  158.748 ?  4.200  ns/op
```

## Orange Pi 5 Plus
```
Benchmark                          Mode  Cnt     Score    Error  Units
-StringFormat.complexFormat         avgt   15  1648.903 ± 66.481  ns/op
-StringFormat.decimalFormat         avgt   15   655.672 ± 23.303  ns/op
-StringFormat.stringFormat          avgt   15    88.888 ±  1.477  ns/op
-StringFormat.stringIntFormat       avgt   15   223.817 ±  3.700  ns/op
-StringFormat.widthStringFormat     avgt   15   140.242 ±  2.623  ns/op
-StringFormat.widthStringIntFormat  avgt   15   292.361 ± 15.633  ns/op

+Benchmark                          Mode  Cnt     Score    Error  Units
+StringFormat.complexFormat         avgt   15  1485.117 ± 32.424  ns/op
+StringFormat.decimalFormat         avgt   15   683.836 ± 13.389  ns/op
+StringFormat.stringFormat          avgt   15    85.298 ±  1.205  ns/op
+StringFormat.stringIntFormat       avgt   15   225.606 ±  6.292  ns/op
+StringFormat.widthStringFormat     avgt   15   133.798 ±  7.305  ns/op
+StringFormat.widthStringIntFormat  avgt   15   264.042 ± 14.270  ns/op
```

## MackBook M1 Pro
```
-Benchmark                          Mode  Cnt    Score    Error  Units
-StringFormat.complexFormat         avgt   15  816.023 ? 20.046  ns/op
-StringFormat.decimalFormat         avgt   15  414.922 ? 17.218  ns/op
-StringFormat.stringFormat          avgt   15   62.544 ?  8.221  ns/op
-StringFormat.stringIntFormat       avgt   15   82.336 ?  2.000  ns/op
-StringFormat.widthStringFormat     avgt   15   47.718 ?  1.438  ns/op
-StringFormat.widthStringIntFormat  avgt   15  131.904 ? 18.783  ns/op

+Benchmark                          Mode  Cnt    Score    Error  Units
+StringFormat.complexFormat         avgt   15  826.719 ? 47.358  ns/op
+StringFormat.decimalFormat         avgt   15  347.478 ?  9.910  ns/op
+StringFormat.stringFormat          avgt   15   79.689 ?  0.965  ns/op
+StringFormat.stringIntFormat       avgt   15   87.741 ?  3.165  ns/op
+StringFormat.widthStringFormat     avgt   15   50.634 ?  0.785  ns/op
+StringFormat.widthStringIntFormat  avgt   15  156.251 ?  7.701  ns/op
```

## Orange Pi AIPro
```
-Benchmark                          Mode  Cnt     Score     Error  Units
-StringFormat.complexFormat         avgt   15  4113.793 ± 339.625  ns/op
-StringFormat.decimalFormat         avgt   15  2078.270 ±  60.985  ns/op
-StringFormat.stringFormat          avgt   15   225.646 ±   3.153  ns/op
-StringFormat.stringIntFormat       avgt   15   757.161 ±  14.387  ns/op
-StringFormat.widthStringFormat     avgt   15   333.789 ±   2.251  ns/op
-StringFormat.widthStringIntFormat  avgt   15   951.207 ±  10.679  ns/op

+Benchmark                          Mode  Cnt     Score     Error  Units
+StringFormat.complexFormat         avgt   15  4449.847 ± 684.244  ns/op
+StringFormat.decimalFormat         avgt   15  2136.727 ±  10.437  ns/op
+StringFormat.stringFormat          avgt   15   220.908 ±   7.849  ns/op
+StringFormat.stringIntFormat       avgt   15   632.622 ±  67.708  ns/op
+StringFormat.widthStringFormat     avgt   15   353.665 ±  58.402  ns/op
+StringFormat.widthStringIntFormat  avgt   15   858.422 ± 112.992  ns/op
```