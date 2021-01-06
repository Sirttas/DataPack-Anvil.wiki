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
public class MyDataManager extends DataManager<MyData> {

	public MyDataManager() {
		super(MyData.class, new MyDataSerializer() /*or MyData.CODEC*/, "mymod_mydata");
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

### Serialization
Finally you also need a serializer or a Codec.

You can find more resources about mojang codecs here:  
https://gist.github.com/Drullkus/1bca3f2d7f048b1fe03be97c28f87910  
https://forge.gemwire.uk/wiki/Codecs

Here is a simple serializer examble:
```java
public class MyDataSerializer implements IJsonDataSerializer<MyData> {

	@Override
	public MyData read(JsonObject json) {
		MyData myData = new MyData();

		myData.setStringValue(JSONUtils.getString(json, "stringValue"));
		myData.setIntegerValue(JSONUtils.getInt(json, "integerValue"));
		myData;
	}

	@Override
	public MyData read(PacketBuffer buf) {
		MyData myData = new MyData();

		myData.setStringValue(buf.readString());
		myData.setIntegerValue(buf.readInt());
		myData;
	}

	@Override
	public void write(MyData myData, PacketBuffer buf) {
		buf.writeString(myData.getStringValue());
		buf.writeInt(myData.getIntegerValue());
	}
}
```
Both the codec or the serializer are set during the DataManager construction.
