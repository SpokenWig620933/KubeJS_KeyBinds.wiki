Events are how KubeJS runs everything.

# Available Events:
- [MODIFICATION](https://github.com/SpokenWig620933/KubeJS_KeyBinds/wiki/Events#modification) \> KeyBindExtendedEvents.modification
- [CATEGORIES](https://github.com/SpokenWig620933/KubeJS_KeyBinds/wiki/Events#categories) \> KeyBindExtendedEvents.categories

# Events:
## Modification:
Used to modify KeyBinds!

### Available Methods:
- [getKeyMapping(String name)](https://github.com/SpokenWig620933/KubeJS_KeyBinds/wiki/Events#keymapping-getkeymappingstring-name)
- [hide(String name)](https://github.com/SpokenWig620933/KubeJS_KeyBinds/wiki/Events#void-hidestring-name)
- [remove(String name)](https://github.com/SpokenWig620933/KubeJS_KeyBinds/wiki/Events#void-removestring-name)
- [resetKey(String name)](https://github.com/SpokenWig620933/KubeJS_KeyBinds/wiki/Events#void-resetkeystring-name)
- [setCategory(String name, String category)](https://github.com/SpokenWig620933/KubeJS_KeyBinds/wiki/Events#void-setcategorystring-name-string-category)
- [setDefaultKey(String name, String key)](https://github.com/SpokenWig620933/KubeJS_KeyBinds/wiki/Events#void-setdefaultkeystring-name-string-key)
- [setDefaultKeyWithModifier(String name, String key, String modifier)](https://github.com/SpokenWig620933/KubeJS_KeyBinds/wiki/Events#void-setdefaultkeywithmodifierstring-name-string-key-string-modifier)
- [setKey(String name, String key)](https://github.com/SpokenWig620933/KubeJS_KeyBinds/wiki/Events#void-setkeystring-name-string-key)
- [setKeyWithModifier(String name, String key, String modifier)](https://github.com/SpokenWig620933/KubeJS_KeyBinds/wiki/Events#void-setkeywithmodifierstring-name-string-key-string-modifier)
- [getKeyConflictContext(String name)](https://github.com/SpokenWig620933/KubeJS_KeyBinds/wiki/Events#ikeyconflictcontext-getkeyconflictcontextstring-name)
- [setKeyConflictContext(String name, IKeyConflictContext keyConflictContext)](https://github.com/SpokenWig620933/KubeJS_KeyBinds/wiki/Events#void-setkeyconflictcontextstring-name-ikeyconflictcontext-keyconflictcontext)
- [getKeyConflictContextBuilder()](https://github.com/SpokenWig620933/KubeJS_KeyBinds/wiki/Events#keyconflictcontextbuilder-getkeyconflictcontextbuilder)

### Examples:
#### KeyMapping getKeyMapping(String name);
```
KeyBindExtendedEvents.modification(event => {
    // Retrieves KeyMapping for the Attack/Destroy KeyBind and logs its Category!
    console.log(event.getKeyMapping('key.attack').getCategory());
});
```

#### void hide(String name);
```
KeyBindExtendedEvents.modification(event => {
    // Hides the Open Command KeyBind from Controls, but does not clear its Assigned Key!
    event.hide('key.command');
});
```

#### void remove(String name);
```
KeyBindExtendedEvents.modification(event => {
    // Functionally removes the Cinematic Camera KeyBind from the game!
    event.remove('key.smoothCamera');
});
```

#### void resetKey(String name);
```
KeyBindExtendedEvents.modification(event => {
    // Resets the Command KeyBind to its Default Key!
    event.resetKey('key.command');
});
```

#### void setCategory(String name, String category);
```
KeyBindExtendedEvents.modification(event => {
    // Moved the Highlight Players (Spectator) KeyBind to a custom Debug category!
    event.setCategory('key.spectatorOutlines', 'key.categories.debug');
});
```

#### void setDefaultKey(String name, String key);
```
KeyBindExtendedEvents.modification(event => {
    // Sets the Default Key for the Load Hotbar Activator KeyBind to V!
    event.setDefaultKey('key.loadToolbarActivator', 'KEY_V');
});
```

#### void setDefaultKeyWithModifier(String name, String key, String modifier);
```
KeyBindExtendedEvents.modification(event => {
    // Sets the Default Key + Modifier for the Toggle Fullscreen KeyBind to ALT + F11!
    event.setDefaultKeyWithModifier('key.fullscreen', 'KEY_F11', 'ALT');
});
```

#### void setKey(String name, String key);
```
KeyBindExtendedEvents.modification(event => {
    // Overrides the List Players KeyBind EVERY Launch to TAB!
    event.setKey('key.playerlist', 'KEY_TAB');
});
```

#### void setKeyWithModifier(String name, String key, String modifier);
```
KeyBindExtendedEvents.modification(event => {
    // Overrides the Social Interactions Screen KeyBind EVERY Launch to ALT + P!
    event.setKeyWithModifier('key.socialInteractions', 'KEY_P', 'ALT');
});
```

#### IKeyConflictContext getKeyConflictContext(String name);
```
KeyBindExtendedEvents.categories(event => {
    event.getKeyMappingNames().forEach(keyMapping => {
        if(event.getKeyConflictContext(keyMapping) == KeyConflictContext.UNIVERSAL) {
            console.log('Universal Key: ' + keyMapping);
        }
    });
});
```

#### void setKeyConflictContext(String name, IKeyConflictContext keyConflictContext);
```
KeyBindExtendedEvents.categories(event => {
    event.setKeyConflictContext('key.sneak', KeyConflictContext.IN_GAME);
});
```

#### KeyConflictContextBuilder getKeyConflictContextBuilder();
```
KeyBindExtendedEvents.categories(event => {
    var builder = event.getKeyConflictContextBuilder();
    
    builder.setActive(() -> false);
    builder.setConflicts(keyConflictContext -> false);

    event.setKeyConflictContext('key.spectatorOutlines', builder.build());
});
```

## Categories:
Used to modify KeyBind Categories!

### Available Methods:
- [setDisplayIndex(String name, int index)](https://github.com/SpokenWig620933/KubeJS_KeyBinds/wiki/Events#void-setdisplayindexstring-name-int-index);
- [removeCategory(String name)](https://github.com/SpokenWig620933/KubeJS_KeyBinds/wiki/Events#void-removecategorystring-name);
- [getCategoriesInOrder()](https://github.com/SpokenWig620933/KubeJS_KeyBinds/wiki/Events#liststring-getcategoriesinorder);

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
        // Logs the Category!
        console.log('Categories in Order: ' + category);
    });
});
```