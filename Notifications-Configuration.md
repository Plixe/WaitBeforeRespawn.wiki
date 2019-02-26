# Configure notifications

When player is in waiting time, a countdown appear. There are two message, first the coutdown and then a after message at the end of the countdown.

All messages are configurable in the **_messages.yml_** file.

## Configure the countdown message

### Chat messages
To enable chat messages for the countdown, open the **_settings.yml_** file, in the section **_"messages-settings"_** and then in **_chat-message_** set : 
> enable: true

If you want space between messages (like backspace) in the same section set : 
> space: true

### Bar messages
To enable bar messages for the countdown, open the **_settings.yml_** file and in the section **_"messages-settings"_** set : 
> bar-messages: true

### Titles messages
To enable titles messages for the countdown, open the **_settings.yml_** file and in the section **_"messages-settings"_** set : 
> titles-messages: true

## Configure After message

To enable after message set open the **_settings.yml_** file, in the section **_"messages-settings"_** and in **_"after-message"_** set :
> enable: true

### Chat message
To enable after message in chat message, open the **_settings.yml_** file, in the section **_"messages-settings"_**, then **_"after-message"_**, and finally **_"chat-message"_** set : 
> enable: true

If you want space between messages (like backspace) in the same section set : 
> space: true

### Bar message
To enable after message in bar message, open the **_settings.yml_** file, in the section **_"messages-settings"_**, then **_"after-message"_** set : 
> bar-message: true

### Title message
To enable after message in title message, open the **_settings.yml_** file, in the section **_"messages-settings"_**, then **_"after-message"_** set : 
> title-message: true
***
On your server, reload the plugin with : 
> /wbr reload