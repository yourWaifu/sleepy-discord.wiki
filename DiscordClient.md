Defined in the `client.h`

    class DiscordClient

The DiscordClient class is the base class for a client that can be used to send and read messages.

##Example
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