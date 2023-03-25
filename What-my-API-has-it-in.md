# What my API has it in
Now that you have added the mod to your build.gradle, you can start using it.

## This is a list of what the API can do
* Has comments on how to use inside of it
* Has registry methods that you can use
  - You can use this one to register blocks
```java
// To use. Just extend and use the methods or import `import static net.origamiking.mcmods.oapi.blocks.BlocksUtils.registerBlock;`and use the method

    public static Block registerBlock(String id, String name, Block block) {
        registerBlockItem(id, name, block);
        return Registry.register(Registries.BLOCK, new Identifier(id, name), block);
    }
```
* You can use this to register items
```java
// To use. Just extend and use the methods or import `import static net.origamiking.mcmods.oapi.blocks.ItemUtils.registerItem;`and use the method

    public static Item registerItem(String id, String name, Item item) {
        return Registry.register(Registries.ITEM, new Identifier(id, name), item);
    }
```
There are more things just like those in the api.
* There are Recipes that can be used for data-generation
* More to come
* Open an issue if you have something I should add!
    
