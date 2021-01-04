Data Managers are used to define a new data type in the datapack. It offers automatic reload and broadcast from server to client.

We will work with a simple data like this:

```java
public class MyData {

	 private String stringValue;
	 private int integerValue;

// getters and setters...
}
```

You first need to create a simple DataManager like this:
```java
public class MyDataManager extends DataManager<MyData> {

	public MyDataManager() {
		super(MyData.class, MyData.SERIALIZER, "mymod_mydata");
	}

	@Override
	public String getName() {
		return "mymod mydata";
	}

	@Override
	protected void refresh() {
		// action to do upon refresh of this data
	}
}
```
Then you can simply need to send an IMC with the DataManager to inform DataPack Anvil of your DataManager.
```java
private void enqueueIMC(InterModEnqueueEvent event) {
	MY_DATA_MANAGER.enqueueIMC(new ResourceLoaction("mymod", "mydata"));
}
```
It's recommended to store it in a static field as it will be used to access the data later.