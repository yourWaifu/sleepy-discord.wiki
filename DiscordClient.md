This an older version of the documentation. Here's a more up to date version: https://yourwaifu.github.io/sleepy-discord/documentation.html#discordclient

<sup>DiscordClient<br />
Version as of Writing: `Prerelease`</sup>

SleepyDiscord::*DiscordClient*
=====
[Defined in the `client.h`](https://github.com/NoNamer64/sleepy-discord/blob/master/sleepy_discord/client.h#L28)
```cpp
class DiscordClient {
```
The DiscordClient class is the base class for a client that can be used to send and read messages.

##Functions
* [sendMessage](https://github.com/NoNamer64/sleepy-discord/wiki/sendMessage) Post a messages to a channel
* [uploadFile](https://github.com/NoNamer64/sleepy-discord/wiki/uploadFile) Post a file to a channel with a message
* [editMessage](https://github.com/NoNamer64/sleepy-discord/wiki/editMessage) Edit a previously sent message
* [deleteMessage](https://github.com/NoNamer64/sleepy-discord/wiki/deleteMessage) Delete a message.
* [addReaction](https://github.com/NoNamer64/sleepy-discord/wiki/addReaction)

##[Events](https://github.com/NoNamer64/sleepy-discord/wiki/Events)
* [onReady](https://github.com/NoNamer64/sleepy-discord/wiki/onReady) Called when the Client is ready
* [onMessage](https://github.com/NoNamer64/sleepy-discord/wiki/onMessage) Called when the Client receives a new message
* [onEditedMessage](https://github.com/NoNamer64/sleepy-discord/wiki/onEditedMessage) Called when the Client receives an edited message
* [onHeartbeat](https://github.com/NoNamer64/sleepy-discord/wiki/onHeartbeat) Called after the Client sends a heartbeat

##Example
```cpp
#include <sleepy_discord>

class myClientClass : public SleepyDiscord::DiscordClient {
public:
    //this calls the DiscordClient constructor
    myClientClass(const std::string token) : DiscordClient(token) {}
    void onMessage(JSON* jsonMessage) {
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
whcg hello
```
Possible Output: Message sent
```
Hello Sleepy Flower Girl
```