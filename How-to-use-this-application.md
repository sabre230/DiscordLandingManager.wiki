Here's the short and crappy version. A better, more detailed version is in the pipeline.


### config.xml
* Give your bot the token from the [Discord Developer Portal](https://discord.com/developers/applications/)
* Set the Guild (Server) ID by right-clicking the server and clicking "Copy Server ID"
* Set the Channel ID (it must be a text channel), right-click the text channel and click "Copy Channel ID"

### announcement.xml
* Put your stuff in here
* Root is `<Messages>`
* Create a new `<Message>` with `<Text>` and `<File>` attributes. `<File>` can point to any file path on your local machine. `<Text>` will take any text in that attribute and place it in Discord, markdown is supported.