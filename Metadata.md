CmdControl - Developed by Simon_Flash (mcsimonflash@gmail.com)  
Current Version: 1.0.0  
Status: Active -> New features and updates are in development  

***

## Metadata
The metadata section of a script contains a variety of different options you may use to add more customization to a script.

#### Example - Metadata
This example shows setting an alias and a cooldown (in milliseconds) for a script.
```java
metadata {
    aliases=[
        "command"
    ]
    cooldown=30000
}
/script <script-name>, or:
/command
 - Player must wait "30000" milliseconds (30 seconds) before running the script again.
```

### Available Metadata
The following metadata values may be used inside any script.

| Name        | Value           | Effect                                       | Notes                                                                                         |
|-------------|-----------------|----------------------------------------------|-----------------------------------------------------------------------------------------------|
| aliases     | List of Strings | Adds each string as an alias for this script | Must be a single word, see override                                                           |
| cooldown    | int             | Adds a cooldown to this script               | In milliseconds, can be bypassed with `cmdcontrol.scripts.<script-name>.nocooldown            |
| cost        | double          | Adds a cost to this script                   | Requires an economy plugin, can be bypassed with `cmdcontrol.scripts.<script-name>.nocooldown |
| description | String          | No effect; currently personal use            | Will be used in an info command for scripts Soon™                                             |
| override    | boolean         | Allows aliases to replace existing commands  | Commands can still be accessed by using the modid first - `/minecraft:overridedcommand`       |
| permissions | List of Strings | Defines additional required permissions      | Best used for commands in executors that require the player to have a permission for          |