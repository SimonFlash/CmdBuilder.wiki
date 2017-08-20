CmdControl - Developed by Simon_Flash (mcsimonflash@gmail.com)  
Current Version: 1.1.0-pr1  
Status: Active -> New features and updates are in development  

***

## Overview

The type of an argument is actually a reference to a `ValueType` that encodes the necessary information to handle parsing, parameters, and string conversions. The `ValueType` abstract class is shown below.

```Java
package com.mcsimonflash.sponge.cmdcontrol.api;

import ninja.leaping.configurate.commented.CommentedConfigurationNode;
import org.spongepowered.api.command.args.CommandElement;
import org.spongepowered.api.text.Text;

public abstract class ValueType {

    private final String name;
    public final String getName() {
        return name;
    }

    public ValueType(String name) {
        this.name = name;
    }

    public abstract CommandElement getCmdElem(Text key, CommentedConfigurationNode meta) throws IllegalArgumentException;

    public ValueTypeEntry getParam(Object object, String param) {
        return new ValueTypeEntry(ValueTypes.STRING, getString(object) + "#" + param);
    }

    public String getString(Object object) {
        return object.toString();
    }

}
```
As the `ValueType` class is abstract, it cannot be instantiated and all children must override the abstract method `ValueType#getCmdElem`. It should also be noted that the name of the `ValueType` is set through the constructor and always directly obtainable through `ValueType#getName`.

***

## Creating A ValueType
As `ValueType` is an abstract class, you'll need to create an instance of it that overrides `ValueType#getCmdElem`. The example below uses inline instantiation, but you're welcome to create a separate class and extend `ValueType` if you'd like.

#### Example: String ValueType
This example shows the String `ValueType` instantiation.
```Java
public static final ValueType STRING = new ValueType("String") {

    @Override
    public CommandElement getCmdElem(Text key, CommentedConfigurationNode meta) throws IllegalArgumentException {
        return GenericArguments.onlyOne(GenericArguments.string(key));
    }

};
```

### Important Note
Some methods of the `ValueType` class such as `ValueType#getParam` may run into situations where the overridden method does not apply (such as a nonexistent parameter). In cases like this, you should return the `super` method (from `ValueType`) as shown in the Player `ValueType`.

### Constructor & Name
The constructor for `ValueType` accepts a single `String` for the name `ValueType`, which is the key for the `ValueType` in the `TypeRegistry` and thus the same name used in the `type` section of an argument. The name itself should cleanly represent the type of data that it holds and be in `UpperCamelCase` - though in practice their use is case independent.

In the event that there are two plugins attempting to register a `ValueType` with the same name, the extended name may be used - `pluginId:ValueTypeName`. If the extended name is also registered, you're doing it wrong.

### Command Element
The `ValueType#getCmdElem` method returns a `CommandElement` that should represent the exact set of all accepted values for that type. The CommandElement must have a key identical to the `Text key` parameter passed into the method.

Some `ValueType`s use meta information to further specify allowed values, an example being the Integer `ValueType` using a range meta. For this reason, a `CommentedConfigurationNode` is also included that is an identical copy to the one found in the user's config file. This node may be used to house any additional information needed, but it cannot be written back to.

### Parameters
Currently one of the lesser used features, the method `ValueType#getParam` is an attempt to simulate method calls on a given object. For example, the Player `ValueType` has the `world` parameter that returns the `World` the `Player` is in.

Note that the return value of this method is a `ValueTypeEntry`, which contains both the `Object` itself as well as it's `ValueType`. If the `ValueType` returned is not an exact match for all potential values, 

### String Form
Some `Object`s, may not have a `toString` method that prints a `String` representation that is usable for commands (or even something sane!). If an `Object` of your `ValueType` would not be usable in a command, you must override the `ValueType#getString` method so it is.

***

## Registering A ValueType
After creating your `ValueType`, it must be registered in the `TypeRegistry`. All registration methods require both the `ValueType` itself as well as the `PluginContainer` for your plugin. This container is used as a record in the event of duplicate registrations and to retrieve your plugin Id for the extended name.

CmdControl scripts are loaded during the `GamePostInitialization` phase. As such, you should register your custom `ValueType`s before then, preferably during the `GameInitialization` phase. The `TypeRegistry` is not reloaded on `sponge plugins reload`; the server must be restarted.

#### Example: ValueType Registration
The following example shows an example registration of a custom `ValueType`.
```Java
pluginContainer //The PluginContainer for your plugin
valueType //The ValueType being registered
logger //The logger for your plugin

public static void register() {
    if (TypeRegistry.register(pluginContainer, valueType)) {
        logger.info("Successfully registered ValueType " + valueType.getName() + "!");
    } else {
        Optional<PluginContainer> otherContainer = TypeRegistry.getContainer(valueType.getName());
        if (otherContainer.isPresent()) {
            logger.error("A ValueType named " + valueType.getName() + " was already registered by " + otherContainer.get().getId();
        } else {
            //This should never occur.
        }
    }
}
```