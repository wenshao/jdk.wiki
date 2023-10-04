```java
package java.lang;
class AbstractStringBuilder {
    public AbstractStringBuilder append(boolean b) {
        // ...
        if (isLatin1()) {
            if (b) {
                // 连续4个，优化成putInt
                val[count++] = 't';
                val[count++] = 'r';
                val[count++] = 'u';
                val[count++] = 'e';
            } else {
                // 连续5个，前面4个优化成putInt
                val[count++] = 'f';
                val[count++] = 'a';
                val[count++] = 'l';
                val[count++] = 's';
                val[count++] = 'e';
            }
        } else {
            if (b) {
                // 连续4个，优化成putLong
                StringUTF16.putChar(val, count++, 't');
                StringUTF16.putChar(val, count++, 'r');
                StringUTF16.putChar(val, count++, 'u');
                StringUTF16.putChar(val, count++, 'e');
            } else {
                // 连续5个，前面4个优化成putLong
                StringUTF16.putChar(val, count++, 'f');
                StringUTF16.putChar(val, count++, 'a');
                StringUTF16.putChar(val, count++, 'l');
                StringUTF16.putChar(val, count++, 's');
                StringUTF16.putChar(val, count++, 'e');
            }
        }
    }

    private AbstractStringBuilder appendNull() {
        ensureCapacityInternal(count + 4);
        int count = this.count;
        byte[] val = this.value;
        if (isLatin1()) {
            // 连续4个，优化成putInt
            val[count++] = 'n';
            val[count++] = 'u';
            val[count++] = 'l';
            val[count++] = 'l';
        } else {
            // 连续4个，优化成putLong
            count = StringUTF16.putCharsAt(val, count, 'n', 'u', 'l', 'l');
        }
        this.count = count;
        return this;
    }
}
```

```java
package java.lang;

class StringLatin1 {
    static void writeDigitPair(byte[] buf, int charPos, int value) {
        short pair = DecimalDigits.digitPair(value);
        // 需要优化成putShort
        buf[charPos] = (byte)(pair);
        buf[charPos + 1] = (byte)(pair >> 8);
    }
}

class StringUTF16 {
    static void putPair(byte[] buf, int charPos, int v) {
        int packed = (int) DecimalDigits.digitPair(v);
        putChar(buf, charPos, packed & 0xFF);
        putChar(buf, charPos + 1, packed >> 8);
    }
}
```

```java
package jdk.internal.classfile.impl;
public final class ClassReaderImpl
  @Override
    public int readInt(int p) {
        int ch1 = buffer[p] & 0xFF;
        int ch2 = buffer[p + 1] & 0xFF;
        int ch3 = buffer[p + 2] & 0xFF;
        int ch4 = buffer[p + 3] & 0xFF;
        return (ch1 << 24) + (ch2 << 16) + (ch3 << 8) + ch4;
    }
  }
}