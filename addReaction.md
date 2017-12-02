This an older version of the documentation. Here's a more up to date version: https://yourwaifu.github.io/sleepy-discord/documentation.html#addreaction

<sup>[DiscordClient](https://github.com/NoNamer64/sleepy-discord/wiki/DiscordClient) > addReaction<br />
Version as of Writing: `Prerelease`</sup>

SleepyDiscord::[DiscordClient](https://github.com/NoNamer64/sleepy-discord/wiki/DiscordClient)::*addReaction*
=====
Defined in the `client.h`
```cpp
bool addReaction(std::string channel_id, std::string message_id, std::string emoji);
```
Adds reaction to a message. Uses [Create Reaction](https://discordapp.com/developers/docs/resources/channel#create-reaction)

##Parameters
* **channel_id** The id of the channel with the message you want to add a reaction to
* **message_id** The id of the message you want to add a reaction to
* **emoji** The emoji you want to use for the reaction
  * Use [Percent Encoding](https://en.wikipedia.org/wiki/Percent-encoding) for Unicode Emoji
  * For custom emoji, use the id of the emoji (I haven't tested this myself)

##Return value
true on success, otherwise false

##Example
```cpp
#include <sleepy_discord>

class myClientClass : public SleepyDiscord::DiscordClient {
public:
	using DiscordClient::DiscordClient;
};

int main() {
	myClientClass client("token");
	client.waitTilReady();
	client.addReaction("channel id", "message id", "%F0%9F%98%95");
}
```
Output: added 😕 reaction