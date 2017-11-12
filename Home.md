# Getting started
In this section i will teach you how to install the framework using Gradle and create your first bot account.

## Installation
First, you need to create a java project with gradle (or maven) and put these lines in your `build.gradle`:
```gradle
repositories {
    jcenter()
    maven {
        url 'https://dl.bintray.com/spacecookie/generic'
    }
}

dependencies {
    compile 'com.jesus_crie:modularbot:1.3.0'
}
```
Then, refresh your project and your IDE will automatically download all the dependencies.

## Creating a bot user
For this part, you need to get [here](https://discordapp.com/developers/applications/me) and create a new app.
Enter the name of your bot and click `Create app`.

Now you should have this:

![](http://i.imgur.com/XgK17WP.png)

Now click `Create bot user` and confirm.

Congratulations, you have your token ! (the token on the image is outdated)

![](http://i.imgur.com/3x4mdOQ.png)

## Quickstart: Starting your bot for the first time
Now that you have your token you we can start the code.
We will use `ModularBuilder` to instantiate the bot.

Note that you can only have one instance of `ModularBot` !

Here is all we need to start the bot:
```java
ModularBot bot = new ModularBuilder("token_here").build();
try {
    bot.connectToDiscord();
} catch (Exception e) {
    e.printStackTrace();
}
```
With just this code, your bot is ready !

Now you have the very base.