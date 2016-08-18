<sup>[DiscordClient](https://github.com/NoNamer64/sleepy-discord/wiki/DiscordClient) > uploadFile<br />
Version as of Writing: `Prerelease`</sup>

SleepyDiscord::[DiscordClient](https://github.com/NoNamer64/sleepy-discord/wiki/DiscordClient)::[*uploadFile*](https://github.com/NoNamer64/sleepy-discord/blob/master/sleepy_discord/client.cpp#L69)
=====
[Defined in the `client.h`](https://github.com/NoNamer64/sleepy-discord/blob/master/sleepy_discord/client.h#L44)
```cpp
int uploadFile(std::string channel_id, std::string fileLocation, std::string message);
```
Post a file with a message to a channel

##Parameters
* **channel_id** The id of the channel you want to post the message to
* **fileLocation** The Location to the file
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
	client.uploadFile("channel id", "C:/Users/name/Documents/hello.png" "Hello");
}
```
Output: Message sent
```
Hello
```
![](https://upload.wikimedia.org/wikipedia/commons/5/5b/Hello_smile.png)