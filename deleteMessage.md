This an older version of the documentation. Here's a more up to date version: https://yourwaifu.github.io/sleepy-discord/documentation.html#deletemessage

<sup>[DiscordClient](https://github.com/NoNamer64/sleepy-discord/wiki/DiscordClient) > deleteMessage<br />
Version as of Writing: `Prerelease`</sup>

SleepyDiscord::[DiscordClient](https://github.com/NoNamer64/sleepy-discord/wiki/DiscordClient)::[*deleteMessage*](https://github.com/NoNamer64/sleepy-discord/blob/master/sleepy_discord/client.cpp#L84)
=====
[Defined in the `client.h`](https://github.com/NoNamer64/sleepy-discord/blob/master/sleepy_discord/client.h#L46)
```cpp
int deleteMessage(const std::string channel_id, const std::string* message_id, const int numOfMessages = 1);
```
Delete a message

##Parameters
* **channel_id** The id of the channel that has the message you want to delete
* **message_id** The id of the message you want to delete
* **numOfMessages** doesn't do anything for now

##Return value
A HTTP [response/error code](https://discordapp.com/developers/docs/topics/response-codes#http-responseerror-codes)