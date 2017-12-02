This an older version of the documentation. Here's a more up to date version: https://yourwaifu.github.io/sleepy-discord/documentation.html#onmessage

<sup>[DiscordClient](https://github.com/NoNamer64/sleepy-discord/wiki/DiscordClient) > onMessage<br />
Version as of Writing: `Prerelease`</sup>

SleepyDiscord::[DiscordClient](https://github.com/NoNamer64/sleepy-discord/wiki/DiscordClient)::*onMessage*
=====
[Defined in the `client.h`](https://github.com/NoNamer64/sleepy-discord/blob/master/sleepy_discord/client.h#L52)
```cpp
virtual void onMessage(JSON* jsonMessage);
```
Called when the Client receives a new message

##Parameters
* **jsonMessage** Parsed JSON with all the info from the [MESSAGE_CREATE event](https://discordapp.com/developers/docs/topics/gateway#channel-create)

##Function calls
[sleepy_discord/client.cpp](https://github.com/NoNamer64/sleepy-discord/blob/master/sleepy_discord/client.cpp#L170)

##[Example](https://github.com/NoNamer64/sleepy-discord/wiki/DiscordClient#example)