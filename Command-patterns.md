## Introduction to patterns
Let's start with some basics:
- A `CommandPattern` is an object that represent one way to use the command.
- A pattern contains an array of `Argument`s and none of them are optional.
- An action is associated with each `CommandPattern` and in most cases it will be a command reference.
- When a pattern is valid, the arguments can't be null, if you have a `NullPointerException`, you have made a mistake.

## The arguments
- An `Argument` is an object that represent how the user have to type this argument, for this, we use some regex.
- The `Argument` is also used to convert the given string to a proper Object.
- An argument can be set as `repeatable`, this means that if the argument is the last of the pattern, he can be repeated an infite amount of times.

For example `Argument.CHANNEL` recognize the mention of a channel and can return the channel.
```java
public static final Argument<TextChannel> CHANNEL = new Argument<>("<#(?<id>[0-9]*)>",
        (matcher, shard) -> shard.getTextChannelById(matcher.group("id")), TextChannel.class);
```
An argument is made of 4 things:
- `T` the type of value that will be returned.
- A string that contains a regex used to recognize the argument.
- A `BiFunction` or just a `Function` that give you the matcher returned by the regex and the current shard of your bot.
- (Optionnal) The class of the return type of your argument, only used for the `#toString()` method and can be usefull for an help command.

Note: all pattern are case-insensitive and the unicde is enabled.

## Creating a `CommandPattern`
To create a `CommandPattern` you just need an `Array` of arguments in the right order and a method wich takes a `CommandEvent` and a `List<Object>` (optional) for arguments.

Don't forget to register your patterns !

For example if you have a config command, you proably need these 2 patterns: `/config set <key> <newValue>` and `/config get <key>`. If you translate this into `CommandPattern`, you have this:
```java
CommandPattern get = new CommandPattern(new Argument[] {
        Argument.forString("get"),
        Argument.STRING
}, this::onGet);

CommandPattern set = new CommandPattern(new Argument[] {
        Argument.forString("set"),
        Argument.STRING,
        Argument.STRING.getRepeatable()
}, this::onSet);

registerPatterns(get, set);
```
Notice that we've used `Argument.forString(String)` wich create an argument that match the given string.

For the `set` pattern, we've used `getRepeatable()` to allow the possibility of passing a String with spaces.

### Pattern with no arguments
You can create patterns with no arguments, just replace the `Argument[]` by `null`.

This pattern will only be triggered when no arguments are given, usefull for help messages.

### Possible conflicts
When a command is triggered, the patterns are checked in the order given when they are registered, and this can create problems.

For example, here the second pattern is unreachable:
```java
registerPatterns(
        new CommandPattern(new Argument[] {
                Argument.STRING
        }, this::onCommand),

        new CommandPattern(new Argument[] {
                Argument.forString("test")
        }, this::onTest)
);
```
Here the solution is to flip the 2 patterns but with bigger commands this can be tricky.