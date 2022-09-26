## API Support
**TerminatorPlus offers an API to allow Developers to interface with this Plugin and integrate their own ideas.**
***

The Jar artifact can be used as a dependency for your own plugins. Below is an example of a simple bot creation method.

Currently, the API is very minimal and limited but we may improve this in a future update.
***

```java
Location loc = player.getLocation();
Bot bot = bot.createBot(loc, "bob");
```