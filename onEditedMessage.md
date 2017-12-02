This an older version of the documentation. Here's a more up to date version: https://yourwaifu.github.io/sleepy-discord/documentation.html#onmessage

<sup>[DiscordClient](https://github.com/NoNamer64/sleepy-discord/wiki/DiscordClient) > onEditedMessage<br />
Version as of Writing: `Prerelease`</sup>

SleepyDiscord::[DiscordClient](https://github.com/NoNamer64/sleepy-discord/wiki/DiscordClient)::*onEditedMessage*
=====
[Defined in the `client.h`](https://github.com/NoNamer64/sleepy-discord/blob/master/sleepy_discord/client.h#L53)
```cpp
virtual void onEditedMessage(JSON* jsonMessage);
```
Called when the Client receives an edited message

##Parameters
* **jsonMessage** Parsed JSON with all the info from the [MESSAGE_UPDATE event](https://discordapp.com/developers/docs/topics/gateway#channel-update)

##Function calls
[sleepy_discord/client.cpp](https://github.com/NoNamer64/sleepy-discord/blob/master/sleepy_discord/client.cpp#L172)

##Example
```
#include <sleepy_discord>

class myClientClass : public SleepyDiscord::DiscordClient {
public:
    //this calls the DiscordClient constructor
    myClientClass(const std::string token) : DiscordClient(token) {}
    void onEditedMessage(JSON* jsonMessage) {
        SleepyDiscord::Message message(this, jsonMessage);
        if (message.content.find("whcg hello") == 0)
            message.reply("Hello " + message.author.username);
    }
};

int main() {
    myClientClass client("token");
    while(true)
         std::this_thread::sleep_for(std::chrono::seconds(1));
}
```
Input: Message received
```
whcg hello(edited)
```
Possible Output: Message sent
```
Hello Sleepy Flower Girl
```