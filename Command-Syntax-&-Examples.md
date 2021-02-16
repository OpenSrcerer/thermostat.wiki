# Switches marked in [] are mandatory!

<br>

![](https://raw.githubusercontent.com/OpenSrcerer/thermostat/master/img/monitoring.png)

## Monitor - `monitor`
_**Command Purpose:**_ Monitor or unmonitor channels in your Guild.
_**Switches**_:  
* `[--on]` → Enable monitoring.
* `[--off]` → Disable monitoring.
* `-c <channel1/category1> <channel2/category2> ...` → Specify the channels or categories to monitor.
* `--all` → Perform this action to ALL the channels in your Guild.  

_**Description:**_ Monitoring is the primary feature of Thermostat. When you monitor a channel, Thermostat will change the slowmode of the channel if the messages in a channel are being sent at a high rate.
## Sensitivity - `sensitivity`
_**Command Purpose:**_ Sets the sensitivity level for the channel. Requires a value that is larger than 0, you may use decimal numbers.  
_**Switches**_:  
* `[-s] <sensitivity>` → New value of sensitivity to set.
* `-c <channel1/category1> <channel2/category2> ...` → Specify the channels or categories to modify.

_**Description:**_ The sensitivity for a channel is a specific value that shows how easily Thermostat responds to many messages coming in. The higher the sensitivity, the easier for Thermostat to increase slowmode. Setting the value to a number larger than one will expand the limits of increasing slowmode by a factor of that number. View the table below for an example.

| Sensitivity | Time to enable slowmode compared to default |
| ------------- | ------------- |
| 0.25 | Quarter as fast |
| 0.5  | Half as fast |
| 2  | Twice as fast |
| 4  | Four times as fast |

The sensitivity you pick doesn't have to be from this table! Experiment and find the one suitable for you.

### Default value: _1_
## Set Bounds - `setbounds`
_**Command Purpose:**_ Sets the upper and lower bounds for the slowmode of the channel.  
_**Switches**_:  
* `[-m] <minimum>` → Set the minimum slowmode bound.
* `[-M] <maximum>` → Set the maximum slowmode bound.
* `-c <channel1/category1> <channel2/category2> ...` → Specify the channels to apply this action to.

_**Description:**_ When you set slowmode bounds, the automatic slowmode Thermostat will apply will stay within the bounds you have set.  

## Caching Size - `setcaching`
_**Command Purpose:**_ Sets the Caching Size for your Guild.  
_**Switches**_:  
* `[-s] <size>` → New value of Caching Size to set.
* `-c <channel1/category1> <channel2/category2> ...` → Specify the channels or categories to modify.

_**Description:**_ _Caching Size_ represents the number of messages that need to be sent before Thermostat adjusts the slowmode of a channel. The default caching size is 10, meaning that Thermostat will change the slowmode every 10 messages. Using this command, you can change the caching size to a number sitting inclusively between 5 and 100.  
### Default value: _10_

<br><br><br>

![](https://raw.githubusercontent.com/OpenSrcerer/thermostat/master/img/utility.png)
## [EXPERIMENTAL] Filter - `filter`
_**Command Purpose:**_ Enables/Disables the inappropriate language filter for a channel.
_**Switches**_:  
* `[--on]` → Enable filtering.
* `[--off]` → Disable filtering.
* `-c <channel1/category1> <channel2/category2> ...` → Specify the channels or categories to filter.
* `--all` → Perform this action to ALL the channels in your Guild.  

_**Description:**_ Just like Monitoring, Filtering will make Thermostat constantly keep an eye on the channel. However, with Filtering enabled, Thermostat will delete an inappropriate as soon as it is sent and will replace it with a Webhook message, matching the author's profile picture, nickname, with the inappropriate words removed.

<br><br><br>

![](https://raw.githubusercontent.com/OpenSrcerer/thermostat/master/img/informational.png)
## Chart - `chart`
_**Command Purpose:**_ Shows different charts about your Guild.
_**Switches**_:  
* `[--type]` → Type of chart to show.
* `-c <channel1/category1> <channel2/category2> ...` → Specify the channels or categories _for charts that support multiple channels_.

| Chart Type | Description | Multiple Channels |
| ------------- | ------------- | ------------- |
| slowfreq | Shows how many times your channels have been slowmoded | No |

_**Description:**_ Thermostat collects non-sensitive data about your channel which can be displayed at your convenience in a stylish way. This is the way to access that data.
## Get Monitor - `getmonitor`
_**Command Purpose:**_ Retrieve a list of channels that are being Monitored or Filtered.  
_**Switches**_:  
* None

_**Description:**_ Get Thermostat to post an Embed containing a list of Monitored and Filtered messages.
## Info - `info`
_**Command Purpose:**_ Post an interactive reaction help menu.  
_**Switches**_:  
* `--type <commandname>` → Type of command to show specific information about. Commandname can be the name of any of these commands.

_**Description:**_ Post a reaction help menu. Navigate the menu by reacting to the message.
## Settings - `settings`
_**Command Purpose:**_ Show settings for a specific channel.  
_**Switches**_:  
* `-c <channel>` → Specify the channel to retrieve settings for.

_**Description:**_ Post an embed that shows the settings about a channel (Monitoring/Filtering/Sensitivity/Bounds).

<br><br><br>

![](https://raw.githubusercontent.com/OpenSrcerer/thermostat/master/img/other.png) 

## Prefix - `prefix`
_**Command Purpose:**_ Manages Thermostat's prefix in the server.  
_**Switches**_:  
* `-p <prefix>` → Specify a new prefix for your guild.
* `--reset` → Reset Thermostat's prefix to the default.

_**Description:**_ Post an embed that shows the settings about a channel (Monitoring/Filtering/Sensitivity/Bounds).
### Default value: _th!_
## Vote - `vote`
_**Command Purpose:**_ Shows links to vote for Thermostat on different bot listing sites. Thank you for your support!  
_**Switches**_:  
* None.

_**Description:**_ Post an embed that contains links to bot listing sites where you can find Thermostat on.
## Invite - `invite`
_**Command Purpose:**_ Gets an invite link for Thermostat.  
_**Switches**_:  
* None.

_**Description:**_ Provides an invite link to Thermostat's support server. Also contains a link to directly invite the bot!