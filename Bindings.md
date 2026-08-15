Used to expose Utils to use during Events.

Bindings can be used in any Events!

# Available Bindings:
- [KeyBind](https://github.com/SpokenWig620933/KubeJS_KeyBinds/wiki/Bindings#keybind)
- [KeyConflictContext](https://github.com/SpokenWig620933/KubeJS_KeyBinds/wiki/Bindings#keyconflictcontext)

# Bindings:
## KeyBind:
A Utility Class for Events.

### Available Methods:
- [isOptionsSaved](https://github.com/SpokenWig620933/KubeJS_KeyBinds/wiki/Bindings#boolean-isoptionssaved)
- [getKeyMappings](https://github.com/SpokenWig620933/KubeJS_KeyBinds/wiki/Bindings#listkeymapping-getkeymappings)
- [getAvailableKeyMappings](https://github.com/SpokenWig620933/KubeJS_KeyBinds/wiki/Bindings#listkeymapping-getavailablekeymappings)
- [getKeyMapping](https://github.com/SpokenWig620933/KubeJS_KeyBinds/wiki/Bindings#keymapping-getkeymappingstring-name)
- [getKeyMappingNames](https://github.com/SpokenWig620933/KubeJS_KeyBinds/wiki/Bindings#liststring-getkeymappingnames)
- [getKeyMappingCategories](https://github.com/SpokenWig620933/KubeJS_KeyBinds/wiki/Bindings#liststring-getkeymappingcategories)
- [getKeys](https://github.com/SpokenWig620933/KubeJS_KeyBinds/wiki/Bindings#mapstring-integer-getkeys)
- [getKeyNames](https://github.com/SpokenWig620933/KubeJS_KeyBinds/wiki/Bindings#liststring-getkeynames)
- [getKeyModifiers](https://github.com/SpokenWig620933/KubeJS_KeyBinds/wiki/Bindings#liststring-getkeymodifiers)

### Examples:
#### boolean isOptionsSaved();
```
KeyBindExtendedEvents.modification(event => {
    // Determines if the Options.txt file already exists!
    if(KeyBind.isOptionsSaved()) {
        // Overrides the KeyBind on First Launch to Not Bound!
        event.setKey('key.socialInteractions', 'KEY_UNKNOWN')
    }
});
```

#### List\<KeyMapping\> getKeyMappings();
```
KeyBindExtendedEvents.modification(event => {
    // Returns a List<KeyMapping> of all KeyMappings!
    KeyBind.getKeyMappings().forEach(keyMapping => {
        // Logs the KeyMapping's name!
        console.log('KeyMapping: ' + keyMapping.getName());
    });
});
```

#### List\<KeyMapping\> getAvailableKeyMappings();
```
KeyBindExtendedEvents.modification(event => {
    // Returns a List<KeyMapping> of all Available KeyMappings in Controls!
    KeyBind.getAvailableKeyMappings().forEach(keyMapping => {
        // Logs the KeyMapping's name!
        console.log('KeyMapping: ' + keyMapping.getName());
    });
});
```

#### KeyMapping getKeyMapping(String name);
```
KeyBindExtendedEvents.categories(event => {
    // Sets the Order for the Category of the Attack/Destroy KeyBind to the Top!
    event.setDisplayIndex(KeyBind.getKeyMapping('key.attack').getCategory(), 0);
});
```

#### List\<String\> getKeyMappingNames();
```
KeyBindExtendedEvents.modification(event => {
    // Returns a List<String> of all KeyMapping Names!
    KeyBind.getKeyMappingNames().forEach(key => {
        // Logs the Key Name!
        console.log('KeyMapping: ' + key);
    });
});
```

#### List\<String\> getKeyMappingCategories();
```
KeyBindExtendedEvents.modification(event => {
    // Returns a List<String> of all KeyMapping categories!
    KeyBind.getKeyMappingCategories().forEach(category => {
        // Logs the Category!
        console.log('Category: ' + category);
    });
});
```

#### Map\<String, Integer\> getKeys();
```
KeyBindExtendedEvents.modification(event => {
    // Returns a Map of Key Names to KeyCodes!
    KeyBind.getKeys().forEach((key, keyCode) => {
        // Logs the Key Name with it's KeyCode!
        console.log('Key: ' + key + '; KeyCode: ' + keyCode);
    });
});
```

#### List\<String\> getKeyNames();
```
KeyBindExtendedEvents.modification(event => {
    // Returns a List<String> of all Key Names!
    KeyBind.getKeyNames().forEach(key => {
        // Logs the Key Name!
        console.log('Key: ' + key);
    });
});
```

#### List\<String\> getKeyModifiers();
```
KeyBindExtendedEvents.modification(event => {
    // Returns a List<String> of all Key Modifiers!
    KeyBind.getKeyModifiers().forEach(modifier => {
        // Logs the Key Modifier!
        console.log('Modifier: ' + modifier);
    });
});
```

## KeyConflictContext
Contains Default Key Conflict Contexts

### Available Values:
- [UNIVERSAL](https://github.com/SpokenWig620933/KubeJS_KeyBinds/wiki/Bindings#universal)
- [GUI](https://github.com/SpokenWig620933/KubeJS_KeyBinds/wiki/Bindings#gui)
- [IN_GAME](https://github.com/SpokenWig620933/KubeJS_KeyBinds/wiki/Bindings#in_game)

### Examples:
#### UNIVERSAL;
```
KeyBindExtendedEvents.modification(event => {
    event.setKeyConflictContext('key.drop', KeyConflictContext.UNIVERSAL);
});
```

#### GUI;
```
KeyBindExtendedEvents.modification(event => {
    event.setKeyConflictContext('key.swapOffhand', KeyConflictContext.GUI);
});
```

#### IN_GAME;
```
KeyBindExtendedEvents.modification(event => {
    event.setKeyConflictContext('key.sneak', KeyConflictContext.IN_GAME);
});
```