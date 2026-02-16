# step 1
AbstractStringBuilder.java 增加
```

    /**
     * Appends two Latin1 characters to this sequence.
     * <p>
     * This method is used internally by the JVM optimizer when it detects
     * two consecutive {@code append(char)} calls where both characters
     * are known to be Latin1 (in the range '\u0000' to '\u00FF').
     * <p>
     * This method combines the two append operations into a single call,
     * reducing the overhead of capacity checks and coder handling.
     *
     * @param   c1  the first {@code char} (must be Latin1).
     * @param   c2  the second {@code char} (must be Latin1).
     * @return  a reference to this object.
     */
    void appendLatin1(char c1, char c2) {
        int count = this.count;
        byte[] value = ensureCapacitySameCoder(this.value, coder, count + 2);
        if (isLatin1(coder)) {
            value[count    ] = (byte)c1;
            value[count + 1] = (byte)c2;
        } else {
            StringUTF16.putChar(value, count, c1);
            StringUTF16.putChar(value, count + 1, c2);
        }
        this.count = count + 2;
        this.value = value;
    }

    /**
     * Appends four Latin1 characters to this sequence.
     * <p>
     * This method is used internally by the JVM optimizer when it detects
     * four consecutive {@code append(char)} calls where all characters
     * are known to be Latin1 (in the range '\u0000' to '\u00FF').
     * <p>
     * This method combines the four append operations into a single call,
     * reducing the overhead of capacity checks and coder handling.
     * When stored to a Latin1-encoded byte array, MergeStores optimization
     * can combine four byte stores into a single 32-bit store.
     *
     * @param   c1  the first {@code char} (must be Latin1).
     * @param   c2  the second {@code char} (must be Latin1).
     * @param   c3  the third {@code char} (must be Latin1).
     * @param   c4  the fourth {@code char} (must be Latin1).
     * @return  a reference to this object.
     */
    void appendLatin1(char c1, char c2, char c3, char c4) {
        int count = this.count;
        byte[] value = ensureCapacitySameCoder(this.value, coder, count + 4);
        if (isLatin1(coder)) {
            value[count    ] = (byte)c1;
            value[count + 1] = (byte)c2;
            value[count + 2] = (byte)c3;
            value[count + 3] = (byte)c4;
        } else {
            StringUTF16.putChar(value, count, c1);
            StringUTF16.putChar(value, count + 1, c2);
            StringUTF16.putChar(value, count + 2, c3);
            StringUTF16.putChar(value, count + 3, c4);
        }
        this.count = count + 4;
        this.value = value;
    }
```
注意，这些方法都不能是public。

# step 2
修改JVM优化器的代码， 能够做如下优化：
1) 连续两次调用StringBuilder.append(char)，如果输入的char都是Latin1， 替换为一次调用AbstractStringBuilder#append(char, char)。包括链式和非链式的都要支持
2) 连续四次调用StringBuilder.append(char)，如果输入的char都是，替换为一次调用AbstractStringBuilder#append(char, char, char, char)。包括链式和非链式的都要支持
3）调用StringBuilder.append(String)，如果String参数是常量，coder是Latin1，长度为2，替换为调用AbstractStringBuilder#append(char, char)；
4）调用StringBuilder.append(String)，如果String参数是常量，coder是Latin1，长度为4，替换为调用AbstractStringBuilder#append(char, char, char, char)；

# step 3
编写IR Test构建验证代码，证明这个优化能够被触发。并且MergeStore起作用

使用make test运行生成的Test，验证通过。

构造测试程序，增加JVM启动参数 -XX:+UnlockDiagnosticVMOptions -XX:CompileCommand=TraceMergeStores,java.lang.AbstractStringBuilder::append,SUCCESS 看打印信息确认MergeStore起作用


# step 4
重构jdk.internal.util.DecimalDigits的appendPair/appendQuad方法，使用调用多次append(char)实现，并且编写IR测试，验证优化被触发，MergeStore被触发。

使用make test运行生成的Test，验证通过。

构造测试程序，增加JVM启动参数 -XX:+UnlockDiagnosticVMOptions -XX:CompileCommand=TraceMergeStores,jdk.internal.util.DecimalDigits的appendPair,SUCCESS 看打印信息确认MergeStore起作用

# step 6
检查修改过的文件Copyright 2026

# step 7
使用 /root/git/jtreg/build/images/jtreg 运行make test-tier1 通过测试

# step 8
增加JMH，提供修改前和修改后的数字，证明带来性能的提升。
