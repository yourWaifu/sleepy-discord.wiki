This an older version of the documentation. Here's a more up to date version: https://yourwaifu.github.io/sleepy-discord/documentation.html#onready

<sup>[DiscordClient](https://github.com/NoNamer64/sleepy-discord/wiki/DiscordClient) > onReady<br />
Version as of Writing: `Prerelease`</sup>

SleepyDiscord::[DiscordClient](https://github.com/NoNamer64/sleepy-discord/wiki/DiscordClient)::*onReady*
=====
[Defined in the `client.h`](https://github.com/NoNamer64/sleepy-discord/blob/master/sleepy_discord/client.h#L51)
```cpp
virtual void onReady(JSON* jsonMessage);
```
Called when the Client is ready, but before `isReady()` is true

##Parameters
* **jsonMessage** Parsed JSON with all the info from the [READY event](https://discordapp.com/developers/docs/topics/gateway#ready)

##Function calls
[sleepy_discord/client.cpp](https://github.com/NoNamer64/sleepy-discord/blob/master/sleepy_discord/client.cpp#L167)
