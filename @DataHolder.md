@DataHolder is an annotation that will automatically set a field with the corresponding data found in the pack. It's realy close to the forge @ObjectHolder.

You can use it like this:
```java
@DataHolder("mymod:mydata") public static MyData MY_DATA;
```

**It is important ton note that if the data isn't present in the pack this will be null and may cause crash is someone remove it from the datapack.**