<sup>[DiscordClient](https://github.com/NoNamer64/sleepy-discord/wiki/DiscordClient) > onMessage<br />
Version as of Writing: `Prerelease`</sup>

SleepyDiscord::DiscordClient::*onMessage*
=====
Defined in the `client.h`
```cpp
virtual void onMessage(JSON* jsonMessage);
```
Called when the Client receives a new message

##Parameters
* **jsonMessage** Parsed JSON with all the info from the [MESSAGE_CREATE event](https://discordapp.com/developers/docs/topics/gateway#channel-create)

##[Example](https://github.com/NoNamer64/sleepy-discord/wiki/DiscordClient#example)