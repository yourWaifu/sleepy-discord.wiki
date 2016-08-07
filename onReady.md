<sup>[DiscordClient](https://github.com/NoNamer64/sleepy-discord/wiki/DiscordClient) > onReady<br />
Version as of Writing: `Prerelease`</sup>

SleepyDiscord::DiscordClient::*onReady*
=====
Defined in the `client.h`
```cpp
virtual void onReady(JSON* jsonMessage);
```
Called when the Client is ready, but before `isReady()` is true

##Parameters
* **jsonMessage** Parsed JSON with all the info from the [READY event](https://discordapp.com/developers/docs/topics/gateway#ready)