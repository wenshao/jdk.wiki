# step 1
java.lang.StringLatin1 增加
```
  static byte coderFromChar(char c1, char c2) {
        return (byte)((0xff - (c1 | c2)) >>> (Integer.SIZE - 1));
    }

    static byte coderFromChar(char c1, char c2, char c3, char c4) {
        return (byte)((0xff - (c1 | c2 | c3 | c4)) >>> (Integer.SIZE - 1));
    }
```

# step 2
AbstractStringBuilder.java 增加
```
    AbstractStringBuilder append(char c1, char c2) {
        byte coder = this.coder;
        int count = this.count;
        byte[] value = this.value;
        byte newCoder = (byte) (coder | StringLatin1.coderFromChar(c1, c2));
        if (needsNewBuffer(value, coder, count + 2, newCoder)) {
            this.value = value = ensureCapacityNewCoder(value, coder, count, count + 2, newCoder);
            this.coder = coder = newCoder;
        }
        if (isLatin1(coder)) {
            value[count    ] = (byte) c1;
            value[count + 1] = (byte) c2;
        } else {
            StringUTF16.putChar(value, count    , c1);
            StringUTF16.putChar(value, count + 1, c2);
        }
        this.count = count + 2;
        return this;
    }

    AbstractStringBuilder append(char c1, char c2, char c3, char c4) {
        byte coder = this.coder;
        int count = this.count;
        byte[] value = this.value;
        byte newCoder = (byte) (coder | StringLatin1.coderFromChar(c1, c2, c3, c4));
        if (needsNewBuffer(value, coder, count + 4, newCoder)) {
            this.value = value = ensureCapacityNewCoder(value, coder, count, count + 4, newCoder);
            this.coder = coder = newCoder;
        }
        if (isLatin1(coder)) {
            value[count    ] = (byte) c1;
            value[count + 1] = (byte) c2;
            value[count + 2] = (byte) c3;
            value[count + 3] = (byte) c4;
        } else {
            StringUTF16.putChar(value, count    , c1);
            StringUTF16.putChar(value, count + 1, c2);
            StringUTF16.putChar(value, count + 2, c3);
            StringUTF16.putChar(value, count + 3, c4);
        }
        this.count = count + 4;
        return this;
    }
```
注意，这些方法都不能是public。

# step 3
修改JVM优化器的代码， 能够做如下优化：
1) 连续两次调用StringBuilder.append(char)，替换为一次调用AbstractStringBuilder#append(char, char)。包括链式和非链式的都要支持
2) 连续四次调用StringBuilder.append(char)，替换为一次调用AbstractStringBuilder#append(char, char, char, char)。包括链式和非链式的都要支持
3）调用StringBuilder.append(String)，如果String参数是常量，长度为2，替换为调用AbstractStringBuilder#append(char, char)；
4）调用StringBuilder.append(String)，如果String参数是常量，长度为4，替换为调用AbstractStringBuilder#append(char, char, char, char)；

# step 4
编写IR Test构建验证代码，证明这个优化能够被触发。并且MergeStore起作用

使用make test运行生成的Test，验证通过。

构造测试程序，增加JVM启动参数 -XX:+UnlockDiagnosticVMOptions -XX:CompileCommand=TraceMergeStores,java.lang.AbstractStringBuilder::append,SUCCESS 看打印信息确认MergeStore起作用


# step 5
重构jdk.internal.util.DecimalDigits的appendPair/appendQuad方法，使用调用多次append(char)实现，并且编写IR测试，验证优化被触发，MergeStore被触发。

使用make test运行生成的Test，验证通过。

构造测试程序，增加JVM启动参数 -XX:+UnlockDiagnosticVMOptions -XX:CompileCommand=TraceMergeStores,jdk.internal.util.DecimalDigits的appendPair,SUCCESS 看打印信息确认MergeStore起作用

# step 6
检查修改过的文件Copyright 2026

# step 7
使用 ~/git/jtreg/build/images/jtreg 运行make test-tier1 通过测试

# step 8
增加JMH，提供修改前和修改后的数字，证明带来性能的提升。


===
22:47 start
23:33 完成代码，开始跑tier-1