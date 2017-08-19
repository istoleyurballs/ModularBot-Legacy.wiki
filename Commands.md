## Creating a command object
With ModularBot, commands are declared like this in a new class:
```java
public class ExampleCommand extends Command {

    public ExampleCommand() {
        super("example",
                Contexts.EVERYWHERE,
                AccessLevel.EVERYONE);
    }
}
```
Let's look at this:
- The class **must** extends `Command`
- In the constructor, 3 parameters must be given:
    - The name of the command wich is just the 1st alias.
    - The [Context](https://github.com/JesusCrie/ModularBot/wiki/Commands#defining-a-context), an `EnumSet` of `ChannelType` where the command can be typed, otherwise a exception will be raised.
    - The [`AccessLevel`](https://github.com/JesusCrie/ModularBot/wiki/Commands#the-differents-access-levels) of the command wich is some kind of `Predicate`.

These are the minimal informations that the framework require but you can set additional stuff like adding more aliases or set a description like this:
```java
public class ExampleCommand extends Command {

    public ExampleCommand() {
        super("example", Contexts.EVERYWHERE, AccessLevel.EVERYONE);
        aliases.add("ex");
        description = "An example command !";
    }
}
```

## Defining a context
Defining a context in Modular means saying in wich channels the command can be executed.
For example some commands required a guild to be executed properly (moderation commands).
To do this we will use an `EnumSet` of JDA's `ChannelType`.

There are 5 pre-made contexts in ModularBot:
- `Contexts.EVERYWHERE`, the command can be executed regardless of the channel type.
- `Contexts.GUILD`, the command can only be executed in a guild.
- `Contexts.GROUP`, the command can only be executed in a private group. (wich is impossible, you can't invite a bot in a group).
- `Contexts.PRIVATE`, the command can only be executed by PMs (private messages).
- `Contexts.NOT_GUILD`, the command can only be executed outside of a guild.

You can of course create you own context, it's just an `EnumSet<ChannelType>`.

## The differents access levels
These are object that will be used to determinate if an user has the right to use the attached command.

By default, there are 6 different access levels:
- `AccessLevel.EVERYONE`, allow everybody without any checks.
- `AccessLevel.BOT`, allow only the accounts marked as `Bot`.
- `AccessLevel.MODERATOR` allow only the members of a guild with the permission `MESSAGE_MANAGE` and members with the access level `ADMINISTRATOR`.
- `AccessLevel.ADMINISTRATOR`, allow only the members of a guild with the permission `ADMINISTRATOR` and members with the access level `SERVER_OWNER`.
- `AccessLevel.SERVER_OWNER`, allow only the user that have the ownership of the current guild and members with the access level `CREATOR`.
- `AccessLevel.CREATOR`, allow only you, the creator of the bot. Based on the id stored in `ConfigHandler#getCreatorId` (it's my Id by default).

These are the default access levels but you can create your owns like this:
```java
AccessLevel voiceOnly = new AccessLevel((user, guild) -> guild.getMember(user).getVoiceState().inVoiceChannel());
```
This one allow only the users connected to a voice channel.