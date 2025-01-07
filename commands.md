# build jtreg
```
git clone git@github.com:openjdk/jtreg.git
cd jtreg
sh make/build.sh --jdk ~/Install/jdk20
```

# buid jdk
```
bash configure
make images
```

# run test
```
bash configure --with-jtreg=/Users/wenshao/git/jtreg/build/images/jtreg
make test-tier1
```

# run jmh
```
sh make/devkit/createJMHBundle.sh
bash configure --with-jmh=build/jmh/jars
make test TEST="micro:java.math.BigDecimals.*"
```

# other
```
-XX:+UnlockDiagnosticVMOptions -XX:+PrintInlining
-XX:+UnlockDiagnosticVMOptions -XX:+PrintAssembly -XX:CompileCommand=compileonly,*DecimalDigits.digit -XX:-TieredCompilation -XX:TieredStopAtLevel=4
-XX:-CompactStrings
@Fork(value = 3, jvmArgsAppend="-XX:StartFlightRecording=filename=flight_dec.jfr")
@Fork(value = 3, jvmArgsAppend="--add-opens java.base/java.lang=ALL-UNNAMED")
```

# MergeStore
```
-XX:CompileCommand=TraceMergeStores,String::encodeUTF8_UTF16,SUCCESS,ADJACENCY,ALIASING,BASIC
```