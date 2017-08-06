CmdControl - Developed by Simon_Flash (mcsimonflash@gmail.com)
Current Version: 1.0.0
Status: Active -> New features and updates are in development

***

## Arguments
The arguments section of a script is a list of object each defining an argument for the script. Each argument contains a name, a type, and an optional type-meta. Arguments are order dependent, meaning that the order of the arguments in your list correlate directly the order the arguments must be entered in.

#### Example - Arguments
This argument accepts the name of a player followed by a message of any length.
```java
arguments=[
    {
        name="player"
        type="Player"
    },{
        name="message"
        type="JoinedStrings"
    }
]
/command Simon_Flash CmdControl is awesome!
 - Argument 1: Simon_Flash
 - Argument 2: CmdControl is awesome!
```

***

## Argument Name
The name of an argument acts as the placeholder that may be used inside of a command, as shown below.

#### Example - Argument Name
This demonstrates referencing an argument from a command.
```java
arguments=[
    {
        name="player"
        type="Player"
    }
]
executors=[
    {
        command="broadcast <player> is the argument!"
        source="Server"
    }
]
/command Simon_Flash
 - broadcast Simon_Flash is the argument!
```

***

## Argument Type
The type of an argument represents some type of expected pattern or value that the argument must match. If the provided argument does not match the expected type, the script will stop execution before any commands are run.

#### Example - Argument Type
```java
arguments=[
    {
        name="player"
        type="Player"
    }
]
/command Simon_Flash
 - If a player named 'Simon_Flash' is not online, the check check fails

arguments=[
    {
        name="number"
        type="Integer"
    }
]
/command 7
 - '7' is a valid integer, so the type check succeeds
/command seven
 - 'seven' is not a valid integer, so the type check fails
```

***

### Type Meta
Some types, such as Integer, contain an additional value known as the type meta. Including the type meta changes how an argument is processed, most of the time as an additional verification check.

#### Example - Type Meta
This example shows the use of type meta to modify the handling of a potential argument.
```java
arguments=[
    {
        name="number"
        type="Integer"
        type-meta="0 < #"
    },{
        name="message"
        type="JoinedStrings"
        type-meta="+"
    }
]
/command -4 test one two
 - `-4` is an integer, but is not within the range `0 < #`
 - `test+one+two` becomes the value of the message argument
```
### Available Types
The following argument types may be used. The expected value for the argument is shown in the indented bullet point below the name of the type.

| Type Name     | Expected Value                  | Type Meta                                                                                                                      |
|---------------|---------------------------------|--------------------------------------------------------------------------------------------------------------------------------|
| Boolean       | `true` or `false`               | None                                                                                                                           |
| Choices       | Choice in meta                  | List of choices, comma separated: `a, b, c, d`                                                                                  |
| Double        | A double (decimal) number       | Range of acceptable doubles: `0 < #` (greater than 0), `-10 <= # <= 10` (between -10 & 10 inclusive  |
| Inject        | Injects a value into a variable | The value to be injected: `Server Name`                                                                                         |
| Integer       | An integer (whole) number       | Range of acceptable integers: `0 < #` (greater than 0), `-10 <= # <= 10` (between -10 & 10 inclusive) |
| Item          | An item id                      | None                                                                            |
| JoinedStrings | A list of strings               | The character to join strings together: ` ` (space), `+`                                                                                |
| Player        | A player (online) name          | None                                                                                                                           |
| String        | Any word, letter, or character  | None                                                                                                                           |
| Tristate      | `true`, `false`, or `undefined` | None                                                                                                                           |
| User          | A users (offline) name          | None                                                                                                                           |
| UUID          | A UUID                          | None                                                                                                                           |
| World         | A world name                    | None       