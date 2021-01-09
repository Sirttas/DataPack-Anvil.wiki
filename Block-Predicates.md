DataPack Anvil provide Advanced block predicates that can be serialized in datapacks. They all inherit from the `IBlockPosPredicate`.

# Uage
Lets take back the example we use in [Data Manager](https://github.com/Sirttas/DataPack-Anvil/wiki/Data-Managers), here is our data with a predicate:

```java
public class MyData {

	 private String stringValue;
	 private int integerValue;
	 private IBlockPosPredicate predicate;

// getters and setters...
}
```

We can now call ```java
myData.getPredicate().test(world, blockPos);
```