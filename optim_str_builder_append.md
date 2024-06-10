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

## 3.1 OrangePi 5 Plus

| arch    |                 | branch                                 |  Bool8Latin1   | Bool8Utf16   | Null8Latin1  | Null8Utf16 |
|---------|-----------------|----------------------------------------|----------------|--------------|--------------|--------------|
| aarch64 | aliyun ecs.c8y  | upstream_master_a6fc2f8                | 11.314 ns/op   | 22.821 ns/op | 10.646 ns/op | 14.338 ns/op | 
|         |                 | optim_str_builder_append_202406        | 24.439 ns/op * | 28.523 ns/op |  8.009 ns/op | 12.573 ns/op |
|         |                 | optim_str_builder_append_202406_unsafe | 23.896 ns/op * | 11.680 ns/op |  8.680 ns/op | 11.012 ns/op |
|         | orangepi5plus   | upstream_master_a6fc2f8                | 21.742 ns/op   | 31.152 ns/op | 21.151 ns/op | 27.675 ns/op |
|         |                 | optim_str_builder_append_202406        | 18.089 ns/op   | 25.063 ns/op | 16.553 ns/op | 29.890 ns/op |
|         |                 | optim_str_builder_append_202406_unsafe | 18.480 ns/op   | 23.532 ns/op | 16.274 ns/op | 24.229 ns/op |
|         | MacBook M1 Pro  | upstream_master_a6fc2f8                |  7.420 ns/op   |  9.619 ns/op |  7.072 ns/op |  9.304 ns/op | 
|         |                 | optim_str_builder_append_202406        |  6.435 ns/op   |  8.687 ns/op |  5.556 ns/op |  8.107 ns/op |
|         |                 | optim_str_builder_append_202406_unsafe |  6.390 ns/op   |  7.312 ns/op |  5.440 ns/op |  6.937 ns/op |
|   x64   | MacBook 2018 i9 | upstream_master_a6fc2f8                | 12.334 ns/op   | 19.325 ns/op | 27.572 ns/op | 29.507 ns/op | 
|         |                 | optim_str_builder_append_202406        | 13.423 ns/op   | 23.104 ns/op | 25.690 ns/op | 28.866 ns/op |
|         |                 | optim_str_builder_append_202406_unsafe | 12.435 ns/op   | 20.088 ns/op | 26.552 ns/op | 31.676 ns/op |
|         | aliyun ecs.c8i  | upstream_master_a6fc2f8                | ns/op | ns/op  | ns/op | ns/op | 
|         |                 | optim_str_builder_append_202406        | ns/op | ns/op  | ns/op | ns/op |
|         |                 | optim_str_builder_append_202406_unsafe | ns/op | ns/op  | ns/op | ns/op |
|         | aliyun ecs.c8a  | upstream_master_a6fc2f8                | ns/op | ns/op  | ns/op | ns/op | 
|         |                 | optim_str_builder_append_202406        | ns/op | ns/op  | ns/op | ns/op |
|         |                 | optim_str_builder_append_202406_unsafe | ns/op | ns/op  | ns/op | ns/op |

