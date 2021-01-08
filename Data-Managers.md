Data Managers are used to define a new data type in the datapack. It offers automatic reload and broadcast from server to client.

### Data
We will work with a simple data:

```java
public class MyData {

	 private String stringValue;
	 private int integerValue;

// getters and setters...
}
```

### DataManager
You first need to create a simple DataManager like this:
```java
public static final IDataManager<MyData> MY_DATA_MANAGER_MANAGER = DataManagerFactory.simple(MyData.class, "mymod_mydata");
```
It's recommended to store it in a static field as it will be used to access the data later.
IT's also possible to set a default value when there is no data like so:
```java
public static final IDataManager<MyData> MY_DATA_MANAGER_MANAGER = DataManagerFactory.defaulted(MyData.class, "mymod_mydata", MyData.DEFAULT_VALUE);
```
Then you can simply need to send an IMC with the DataManager to inform DataPack Anvil of your DataManager.
```java
private void enqueueIMC(InterModEnqueueEvent event) {
	DataManagerIMC.enqueue(() -> new DataManagerIMC<>((new ResourceLoaction("mymod", "mydata"), MY_DATA_MANAGER).withCodec(MyData.CODEC));
}
```

### Serialization
Finally you also need a serializer or a Codec.

You can find more resources about mojang codecs here:  
https://gist.github.com/Drullkus/1bca3f2d7f048b1fe03be97c28f87910  
https://forge.gemwire.uk/wiki/Codecs

If we wanted to use a serializer we would have done something like:
```java
private void enqueueIMC(InterModEnqueueEvent event) {
	DataManagerIMC.enqueue(() -> new DataManagerIMC<>((new ResourceLoaction("mymod", "mydata"), MY_DATA_MANAGER).withSerializer(
	json -> {
		MyData myData = new MyData();

		myData.setStringValue(JSONUtils.getString(json, "stringValue"));
		myData.setIntegerValue(JSONUtils.getInt(json, "integerValue"));
		myData;
	}, buf -> {
		MyData myData = new MyData();

		myData.setStringValue(buf.readString());
		myData.setIntegerValue(buf.readInt());
		myData;
	}, (buf, myData) -> {
		buf.writeString(myData.getStringValue());
		buf.writeInt(myData.getIntegerValue());
	}));
}
```
Both the codec or the serializer are set during the DataManager construction.
