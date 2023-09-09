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