https://github.com/wenshao/jdk/tree/parse_int_long

Refactoring the code related to exception handling can make the code smaller and easier to be inlined. The code for constructing exceptions in these methods is encapsulated into methods and can be easily maintained together.

According to [@merykitty](https://github.com/merykitty) 's suggestion, the methods of parseXX(String s, int radix) and parseXX(CharSequence s, int beginIndex, int endIndex, int radix) are merged.

By extracting the code that creates the exception, the CodeSize of these methods is less than the default FreqInlineSize 325.
```
codeSize 350 bytes -> 269 bytes
public static int parseUnsignedInt(CharSequence s, int beginIndex, int endIndex, int radix)

codeSize 327 bytes -> 289 bytes
public static long parseLong(CharSequence s, int beginIndex, int endIndex, int radix)

codeSize 362 bytes -> 281 bytes
public static long parseUnsignedLong(CharSequence s, int beginIndex, int endIndex, int radix)
```

For the scenario where the most commonly used radix is 10 and the coder is LATIN1, fast-path optimization is done, which improves the performance of parseInt(String)/parseLong(String) by about 10%.

Performance numbers running on MacBook M1 Pro:
```diff
-Benchmark                              (size)  Mode  Cnt  Score   Error  Units
-Integers.parseInt                         500  avgt   15  2.676 ? 0.003  us/op
-Integers.parseIntCharSequence             500  avgt   15  2.731 ? 0.009  us/op
-Integers.parseUnisgnedInt                 500  avgt   15  2.422 ? 0.035  us/op
-Integers.parseUnisgnedIntCharSequence     500  avgt   15  4.096 ? 0.028  us/op
-Longs.parseLong                           500  avgt   15  2.995 ? 0.022  us/op
-Longs.parseLongCharSequence               500  avgt   15  4.213 ? 0.041  us/op
-Longs.parseLongUnsigned                   500  avgt   15  2.677 ? 0.031  us/op
-Longs.parseLongUnsignedCharSequence       500  avgt   15  4.388 ? 0.149  us/op

+Benchmark                              (size)  Mode  Cnt  Score   Error  Units
+Integers.parseInt                         500  avgt   15  2.352 ? 0.014  us/op (+13.78)
+Integers.parseIntCharSequence             500  avgt   15  2.655 ? 0.020  us/op (+2.87)
+Integers.parseUnisgnedInt                 500  avgt   15  2.411 ? 0.021  us/op (+0.46)
+Integers.parseUnisgnedIntCharSequence     500  avgt   15  2.401 ? 0.013  us/op (+70.60)
+Longs.parseLong                           500  avgt   15  2.592 ? 0.006  us/op (+15.55)
+Longs.parseLongCharSequence               500  avgt   15  2.885 ? 0.024  us/op (+46.04)
+Longs.parseLongUnsigned                   500  avgt   15  2.464 ? 0.022  us/op (+8.65)
+Longs.parseLongUnsignedCharSequence       500  avgt   15  2.484 ? 0.039  us/op (+76.66)
```