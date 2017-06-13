Functions are practically Consumers with a return type.
```java
TriFunction<Integer, Integer, Integer, Integer> sumIntegers = (t, u, v) -> t + u + v;
System.out.println(sumIntegers.apply(5, 6, 7));
```