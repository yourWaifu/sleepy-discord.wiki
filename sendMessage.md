This an older version of the documentation. Here's a more up to date version: https://yourwaifu.github.io/sleepy-discord/documentation.html#sendmessage

<sup>[DiscordClient](https://github.com/NoNamer64/sleepy-discord/wiki/DiscordClient) > sendMessage<br />
Version as of Writing: `Prerelease`</sup>

SleepyDiscord::[DiscordClient](https://github.com/NoNamer64/sleepy-discord/wiki/DiscordClient)::[*sendMessage*](https://github.com/NoNamer64/sleepy-discord/blob/master/sleepy_discord/client.cpp#L63)
=====
[Defined in the `client.h`](https://github.com/NoNamer64/sleepy-discord/blob/master/sleepy_discord/client.h#L43)
```cpp
int sendMessage(std::string channel_id, std::string message);
```
Post a message to a channel.

##Parameters
* **channel_id** The id of the channel you want to post the message to
* **message** The message you want to post

##Return value
A HTTP [response/error code](https://discordapp.com/developers/docs/topics/response-codes#http-responseerror-codes)

##Example
```
#include <sleepy_discord>

class myClientClass : public SleepyDiscord::DiscordClient {
public:
	myClientClass(const std::string token) : DiscordClient(token) {}
};

int main() {
	myClientClass client("token");
	client.waitTilReady();
	client.sendMessage("channel id", "Hello");
}
```
Output: Message sent
```
Hello
```