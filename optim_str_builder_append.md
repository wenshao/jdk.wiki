在 [PR 16245](https://github.com/openjdk/jdk/pull/16245) (C2 optimizes stores into primitive arrays by combining values ​​into larger stores)之后，我们可以减少Unsafe和VarHandle的使用，使得Java代码更存粹，不用需要黑魔法。

```java
```