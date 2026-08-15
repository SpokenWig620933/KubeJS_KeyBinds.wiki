Events are how KubeJS runs everything.

# Available Events:
- [MODIFICATION](https://github.com/SpokenWig620933/KubeJS_KeyBinds/wiki/Events/#modification) \> KeyBindExtendedEvents.modification
- [CATEGORIES](https://github.com/SpokenWig620933/KubeJS_KeyBinds/wiki/Events/#categories) \> KeyBindExtendedEvents.categories

# Events:
## Modification:
Used to modify KeyBinds!

### Available Methods:
- [getKeyMapping(String name)]()
- [hide(String name)]()
- [remove(String name)]()
- [resetKey(String name)]()
- [setCategory(String name, String category)]()
- [setDefaultKey(String name, String key)]()
- [setDefaultKeyWithModifier(String name, String key, String modifier)]()
- [setKey(String name, String key)]()
- [setKeyWithModifier(String name, String key, String modifier)]()

### Examples:
#### void 
```
KeyBindExtendedEvents.modification(event => {
    // 
    event.
});
```

## Categories:
Used to modify KeyBind Categories!

### Available Methods:
- [setDisplayIndex(String name, int index)](https://github.com/SpokenWig620933/KubeJS_KeyBinds/wiki/Events/#void-setdisplayindexstring-name-int-index);
- [removeCategory(String name)](https://github.com/SpokenWig620933/KubeJS_KeyBinds/wiki/Events/#void-removecategorystring-name);
- [getCategoriesInOrder()](https://github.com/SpokenWig620933/KubeJS_KeyBinds/wiki/Events/#liststring-getcategoriesinorder);

### Examples:
#### void setDisplayIndex(String name, int index);
```
KeyBindExtendedEvents.categories(event => {
    // Moves the Creative KeyBind Category to the top!
    event.setDisplayIndex('key.categories.creative', 0);
});
```

#### void removeCategory(String name);
```
KeyBindExtendedEvents.categories(event => {
    // Removed the category by removing ALL KeyBinds using it!
    event.removeCategory('key.categories.creative');
});
```

#### List\<String\> getCategoriesInOrder();
```
KeyBindExtendedEvents.categories(event => {
    // Returns a List<String> of all sorted categories in the order they will be sorted in!
    event.getCategoriesInOrder().forEach(category => {
        console.log('Categories in Order: ' + category);
    });
});
```