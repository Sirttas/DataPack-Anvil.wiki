With Datapack Anvil you can add tags on data managed by `IDataManager`.  
We will use the data manager defined  in [Data Manager](https://github.com/Sirttas/DataPack-Anvil/wiki/Data-Managers) for our example.


# Data Tag Registry

Once you have created a data manager, if you want to use tags you will need to create a `DataTagRegistry`, simply use the default constructor and store it in a static field:

```java
public static final DataTagRegistry<MayData> MY_DATA_TAGS = new DataTagRegistry<>();
```
(I recommend putting your `DataTagRegistry` in your mod tag class).

then you will simply need to send an IMC to pair the `DataTagRegistry` with its data manager:
```java
DataTagIMC.enqueue(() -> new DataTagIMC<>(MY_DATA_MANAGER, MyTags.MyData.MY_DATA_TAGS));
```


## Wrapper tags

`DataTagRegistry` offers a `createWrapperTag` method that works the same way as `BlockTags.makeWrapperTag` and `ItemTags.makeWrapperTag`:
```java
public static final INamedTag<MyData> MY_DATA_TAG1 = MY_DATA_TAGS.createWrapperTag(new ResourceLocation("mymod", "mydata_tag1"));
```

