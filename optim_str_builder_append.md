# 1 背景
在 [PR 16245](https://github.com/openjdk/jdk/pull/16245) (C2 optimizes stores into primitive arrays by combining values ​​into larger stores)之后，我们可以减少Unsafe和VarHandle的使用，使得Java代码更存粹，不用需要黑魔法。

从此之后，以下的三个方法setInt0/setInt1/setInt2的性能都会是一样的。
```java
    public static void setInt0(byte[] array, int offset, int value) {
        array[offset    ] = (byte)  value;
        array[offset + 1] = (byte) (value >> 8);
        array[offset + 2] = (byte) (value >> 16);
        array[offset + 3] = (byte) (value >> 24);
    }

    public static void setInt1(byte[] array, int offset, int value) {
        UNSAFE.putInt(array, Unsafe.ARRAY_BYTE_BASE_OFFSET + offset, value);
    }

    private static final VarHandle INT = MethodHandles.byteArrayViewVarHandle(int[], ByteOrder.BIG_ENDIAN);
    public static void setInt2(byte[] array, int offset, int value) {
        INT.set(array, offset, value);
    }
```

因此，我给OpenJDK提交了一个“去ByteArrayLittleEndian的优化”，看这里：https://github.com/openjdk/jdk/pull/19610


# 2 进一步优化StringBuilder的append boolean & null
我为此准备了三个分支：
* upstream_master_a6fc2f8 https://github.com/wenshao/jdk/tree/upstream_master_a6fc2f8
* optim_str_builder_append_202406 https://github.com/wenshao/jdk/tree/optim_str_builder_append_202406
* optim_str_builder_append_202406_unsafe https://github.com/wenshao/jdk/tree/optim_str_builder_append_202406_unsafe

## 2.1 代码比较

### 2.1.1 upstream_master_a6fc2f8代码实现
这个是基于 commit-id a6fc2f839a5e494b940ee473cbd942ec5f884324 创建的分支，在此之上补充了三个分支一样的testcase。

```java
class AbstractStringBuilder {
    private AbstractStringBuilder appendNull() {
        ensureCapacityInternal(count + 4);
        int count = this.count;
        byte[] val = this.value;
        if (isLatin1()) {
            val[count++] = 'n';
            val[count++] = 'u';
            val[count++] = 'l';
            val[count++] = 'l';
        } else {
            count = StringUTF16.putCharsAt(val, count, 'n', 'u', 'l', 'l');
        }
        this.count = count;
        return this;
    }

    public AbstractStringBuilder append(boolean b) {
        ensureCapacityInternal(count + (b ? 4 : 5));
        int count = this.count;
        byte[] val = this.value;
        if (isLatin1()) {
            if (b) {
                val[count++] = 't';
                val[count++] = 'r';
                val[count++] = 'u';
                val[count++] = 'e';
            } else {
                val[count++] = 'f';
                val[count++] = 'a';
                val[count++] = 'l';
                val[count++] = 's';
                val[count++] = 'e';
            }
        } else {
            if (b) {
                count = StringUTF16.putCharsAt(val, count, 't', 'r', 'u', 'e');
            } else {
                count = StringUTF16.putCharsAt(val, count, 'f', 'a', 'l', 's', 'e');
            }
        }
        this.count = count;
        return this;
    }
}
```

### 2.1.2 optim_str_builder_append_202406代码实现
这个是基于[PR 16245](https://github.com/openjdk/jdk/pull/16245) 的改进实现

```java
class AbstractStringBuilder {
    private AbstractStringBuilder appendNull() {
        int count = this.count;
        ensureCapacityInternal(count + 4);
        byte[] val = this.value;
        if (isLatin1()) {
            val[count    ] = 'n';
            val[count + 1] = 'u';
            val[count + 2] = 'l';
            val[count + 3] = 'l';
        } else {
            StringUTF16.putCharsAt(val, count, 'n', 'u', 'l', 'l');
        }
        this.count = count + 4;
        return this;
    }

    public AbstractStringBuilder append(boolean b) {
        int count = this.count;
        int spaceNeeded = count + (b ? 4 : 5);
        ensureCapacityInternal(spaceNeeded);
        byte[] val = this.value;
        if (isLatin1()) {
            if (b) {
                val[count    ] = 't';
                val[count + 1] = 'r';
                val[count + 2] = 'u';
                val[count + 3] = 'e';
            } else {
                val[count    ] = 'f';
                val[count + 1] = 'a';
                val[count + 2] = 'l';
                val[count + 3] = 's';
                val[count + 4] = 'e';
            }
        } else {
            if (b) {
                StringUTF16.putCharsAt(val, count, 't', 'r', 'u', 'e');
            } else {
                StringUTF16.putCharsAt(val, count, 'f', 'a', 'l', 's');
                StringUTF16.putChar(val, count + 4, 'e');
            }
        }
        this.count = spaceNeeded;
        return this;
    }
}
```

### 2.1.3 optim_str_builder_append_202406_unsafe代码实现
这个是使用unsafe进行优化实现的代码
```java
class AbstractStringBuilder {
    static final Unsafe UNSAFE = Unsafe.getUnsafe();

    static final int NULL_LATIN1;
    static final int TRUE_LATIN1;
    static final int FALS_LATIN1;

    static final long NULL_UTF16;
    static final long TRUE_UTF16;
    static final long FALS_UTF16;

    static {
        byte[] bytes4 = new byte[4];
        byte[] bytes8 = new byte[8];

        bytes4[0] = 'n';
        bytes4[1] = 'u';
        bytes4[2] = 'l';
        bytes4[3] = 'l';
        NULL_LATIN1 = UNSAFE.getInt(bytes4, Unsafe.ARRAY_BYTE_BASE_OFFSET);
        StringUTF16.inflate(bytes4, 0, bytes8, 0, 4);
        NULL_UTF16 = UNSAFE.getLong(bytes8, Unsafe.ARRAY_BYTE_BASE_OFFSET);

        bytes4[0] = 't';
        bytes4[1] = 'r';
        bytes4[2] = 'u';
        bytes4[3] = 'e';
        TRUE_LATIN1 = UNSAFE.getInt(bytes4, Unsafe.ARRAY_BYTE_BASE_OFFSET);
        StringUTF16.inflate(bytes4, 0, bytes8, 0, 4);
        TRUE_UTF16 = UNSAFE.getLong(bytes8, Unsafe.ARRAY_BYTE_BASE_OFFSET);

        bytes4[0] = 'f';
        bytes4[1] = 'a';
        bytes4[2] = 'l';
        bytes4[3] = 's';
        FALS_LATIN1 = UNSAFE.getInt(bytes4, Unsafe.ARRAY_BYTE_BASE_OFFSET);
        StringUTF16.inflate(bytes4, 0, bytes8, 0, 4);
        FALS_UTF16 = UNSAFE.getLong(bytes8, Unsafe.ARRAY_BYTE_BASE_OFFSET);
    }

    private AbstractStringBuilder appendNull() {
        ensureCapacityInternal(count + 4);
        int count = this.count;
        byte[] val = this.value;
        if (isLatin1()) {
            UNSAFE.putInt(
                    val,
                    Unsafe.ARRAY_BYTE_BASE_OFFSET + count,
                    NULL_LATIN1);
        } else {
            UNSAFE.putLong(
                    val,
                    Unsafe.ARRAY_BYTE_BASE_OFFSET + (count << 1),
                    NULL_UTF16);
        }
        this.count = count + 4;
        return this;
    }

    public AbstractStringBuilder append(boolean b) {
        int count = this.count;
        int spaceNeeded = count + (b ? 4 : 5);
        ensureCapacityInternal(spaceNeeded);
        byte[] val = this.value;
        if (isLatin1()) {
            UNSAFE.putInt(
                    val,
                    Unsafe.ARRAY_BYTE_BASE_OFFSET + count,
                    b ? TRUE_LATIN1 : FALS_LATIN1);
            if (!b) {
                val[count + 4] = 'e';
            }
        } else {
            UNSAFE.putLong(
                    val,
                    Unsafe.ARRAY_BYTE_BASE_OFFSET + (count << 1),
                    b ? TRUE_UTF16 : FALS_UTF16);
            if (!b) {
                StringUTF16.putChar(val, count + 4, 'e');
            }
        }
        this.count = spaceNeeded;
        return this;
    }
}
```

# 3 Benchmark

## 3.1 branche
* master_a6fc2f8 upstream_master_a6fc2f8
* optim_202406 optim_str_builder_append_202406
* optim_202406_unsafe optim_str_builder_append_202406_unsafe

## 3.2 环境
* aliyun ecs.c8y
* orangepi5plus
* Apple M1 Pro
* Apple 2018 i9
* aliyun ecs.c8i
* aliyun ecs.c8a

## 3.3 Benchmark Case
* Bool8Latin1
* Bool8Utf16
* Null8Latin1
* Null8Utf16

## 3.4 数据
* 单位 ns/op

|               | branche              |  Bool8Latin1 | Bool8Utf16 | Null8Latin1| Null8Utf16|
|---------------|----------------------|--------------|------------|------------|-----------|
| aliyun ecs.c8y| master_a6fc2f8       | 11.314       | 22.821     | 10.646     | 14.338    | 
|               | optim_202406         | 11.614       | 28.523     |  8.009     | 12.573    |
|               | optim_202406_unsafe  | 11.563       | 11.680     |  8.680     | 11.012    |
| orangepi5plus | master_a6fc2f8       | 21.742       | 31.152     | 21.151     | 27.675    |
|               | optim_202406         | 18.089       | 25.063     | 16.553     | 29.890    |
|               | optim_202406_unsafe  | 18.480       | 23.532     | 16.274     | 24.229    |
|               | optim_202406_setLong | 17.022       | 33.215     | 16.272     | 25.804    |
| Apple M1 Pro  | master_a6fc2f8       |  7.420       |  9.619     |  7.072     |  9.304    | 
|               | optim_202406         |  6.435       |  8.687     |  5.556     |  8.107    |
|               | optim_202406_unsafe  |  6.390       |  7.312     |  5.440     |  6.937    |
|               | optim_202406_setLong |  6.422       |  8.941     |  5.560     |  8.430    |
| Apple 2018 i9 | master_a6fc2f8       | 12.334       | 19.325     | 27.572     | 29.507    | 
|               | optim_202406         | 13.423       | 23.104     | 25.690     | 28.866    |
|               | optim_202406_unsafe  | 12.435       | 20.088     | 26.552     | 31.676    |
|               | optim_202406_setLong | 15.285       | 22.399     | 26.160     | 26.543    |
| aliyun ecs.c8i| master_a6fc2f8       |  7.813       | 15.260     | 17.399     | 20.206    | 
|               | optim_202406         | 15.173       | 16.644     | 22.481     | 18.361    |
|               | optim_202406_unsafe  | 14.545       | 16.239     | 20.280     | 22.831    |
| aliyun ecs.c8a| master_a6fc2f8       |  7.606       | 10.836     | 23.225     | 26.121    | 
|               | optim_202406         | 13.026       |  8.939     | 11.088     | 13.450    |
|               | optim_202406_unsafe  | 12.841       | 16.897     |  5.492     |  7.699    |
|               | optim_202406_setLong | 14.939       | 19.222     | 22.059     | 22.580    |

