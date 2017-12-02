This an older version of the documentation. Here's a more up to date version: https://yourwaifu.github.io/sleepy-discord/documentation.html#editmessage

<sup>[DiscordClient](https://github.com/NoNamer64/sleepy-discord/wiki/DiscordClient) > editMessage<br />
Version as of Writing: `Prerelease`</sup>

SleepyDiscord::[DiscordClient](https://github.com/NoNamer64/sleepy-discord/wiki/DiscordClient)::[*editMessage*](https://github.com/NoNamer64/sleepy-discord/blob/master/sleepy_discord/client.cpp#L78)
=====
[Defined in the `client.h`](https://github.com/NoNamer64/sleepy-discord/blob/master/sleepy_discord/client.h#L45)
```cpp
int editMessage(std::string channel_id, std::string message_id, std::string newMessage);
```
Edit a message

##Parameters
* **channel_id** The id of the channel that has the message you want to edit
* **message_id** The id of the message you want to edit
* **newMessage** The message you want to replace it with

##Return value
A HTTP [response/error code](https://discordapp.com/developers/docs/topics/response-codes#http-responseerror-codes)
