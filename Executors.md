CmdControl - Developed by Simon_Flash (mcsimonflash@gmail.com)  
Current Version: 1.0.0  
Status: Active -> New features and updates are in development  

***

## Executors
The executors section of a script is a list of objects each defining an executors for the script. Each executor contains a command, a source, an optional source-meta, and an optional wait value. Executors are order dependent, meaning that the order of the executors in your list correlate directly the order the executors are processed in.

#### Example - Executors
This executor broadcasts a message and is sent from the server (console).
```java
executors=[
    {
        command="broadcast CmdControl is awesome!"
        source="Server"
    }
]
/command
 - Server executes "broadcast CmdControl is awesome!"
```

***

## Executor Command
The command of an executor is the command that will be executed by the given source. Commands may reference argument values as well, as shown below.

#### Example - Executor Command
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
 - server executes "broadcast Simon_Flash is the argument!"
```

***

## Executor Source
The source of an executor is the entity from which the command is executed, which must be either a player or the server (console).

#### Example - Executor Source
```java
executor=[
    {
        command="broadcast Sent from the server"
        type="Server"
    }
]
/command
 - server executes "broadcast Sent from the server"

executor=[
    {
        command="broadcast Sent from the player"
        type="Player"
    }
]
/command
 - player attempts to execute "broadcast Sent from the player"
 - the player must have permission to use "broadcast"
```

***

### Source Meta
The source-meta is only used for one purpose, which is injecting a source from an argument. This can be used to sudo a command from another user, but note that permission checks still apply.

#### Example - Source Meta
This example shows injecting a source through the source-meta.
```java
arguments=[
    {
        name="player"
        type="Player"
    }
]
executors=[
    {
        command="me didn't type this!"
        source="Inject"
        source-meta="<player>"
    }
]
/command Simon_Flash
 - "Simon_Flash" attempts to execute "me didn't type this!"
```

***

### Available Sources
The following sources may be used.

| Source Name | Executes From                     | Source Meta                                                                         |
|-------------|-----------------------------------|-------------------------------------------------------------------------------------|
| Inject      | The player in the source-meta     | The name of a player: `Simon_Flash`, `<player>` (where player is a Player argument) |
| Player      | The player source for this script | None                                                                                |
| Sender      | The source for this script        | None                                                                                |
| Server      | The server (console)              | None                                                                                |

## Executor Wait
An executor may also wait a certain amount of time (in milliseconds) before proceeding to the next executor. An example of this is as follows.

#### Example - Executor Wait
```java
executors=[
    {
        command="broadcast from this time..."
        source="Server"
        wait=3000
    },{
        command="broadcast ...three seconds have passed"
        source="Server"
    }
]
/command
 - server executes "broadcast from this time..."
 - "3000" milliseconds later, server executes "broadcast ...three seconds have passed"
```