Data Managers are used to define a new data type in the datapack. It offers automatic reload and broadcast from server to client.

You first need to create a simple DataManager like this:
```java
public class MyDataManager extends DataManager<MyData> {

	public MyDataManager () {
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