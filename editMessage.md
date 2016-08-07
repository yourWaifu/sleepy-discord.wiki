<sup>[DiscordClient](https://github.com/NoNamer64/sleepy-discord/wiki/DiscordClient) > editMessage<br />
Version as of Writing: `Prerelease`</sup>

SleepyDiscord::DiscordClient::*editMessage*
=====
Defined in the `client.h`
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
