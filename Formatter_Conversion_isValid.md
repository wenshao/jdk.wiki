```java

static class Conversion {
        static final long FLAG0;
        static final long FLAG1;

        static {
            char[] chars = new char[] {
                    BOOLEAN,
                    BOOLEAN_UPPER,
                    STRING,
                    STRING_UPPER,
                    HASHCODE,
                    HASHCODE_UPPER,
                    CHARACTER,
                    CHARACTER_UPPER,
                    DECIMAL_INTEGER,
                    OCTAL_INTEGER,
                    HEXADECIMAL_INTEGER,
                    HEXADECIMAL_INTEGER_UPPER,
                    SCIENTIFIC,
                    SCIENTIFIC_UPPER,
                    GENERAL,
                    GENERAL_UPPER,
                    DECIMAL_FLOAT,
                    HEXADECIMAL_FLOAT,
                    HEXADECIMAL_FLOAT_UPPER,
                    LINE_SEPARATOR,
                    PERCENT_SIGN
            };

            long flag0 = 0, flag1 = 0;
            for (char c : chars) {
                if ((c >> 6) == 0) {
                    flag0 |= (1L << c);
                } else {
                    flag1 |= (1L << (c & 0b11_1111));
                }
            }
            FLAG0 = flag0;
            FLAG1 = flag1;
        }

        static boolean isValid(char c) {
            long flag = (c >> 6) == 0 ? FLAG0 : FLAG1;
            return (flag & (1L << (c & 0b11_1111))) != 0;
        }
}
```