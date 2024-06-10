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