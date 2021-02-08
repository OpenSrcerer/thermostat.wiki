# Switches marked in [] are mandatory!
![](https://raw.githubusercontent.com/OpenSrcerer/thermostat/master/img/monitoring.png)

## Caching Size - `csize`
_**Command Purpose:**_ Sets the Caching Size for your Guild.  
_**Switches**_:  
* `[-s] <size>` → New value of Caching Size to set.
* `-c <channel1/category1> <channel2/category2> ...` → Specify the channels or categories to modify.

_**Description:**_ _Caching Size_ represents the number of messages that need to be sent before Thermostat adjusts the slowmode of a channel. The default caching size is 10, meaning that Thermostat will change the slowmode every 10 messages. Using this command, you can change the caching size to a number sitting inclusively between 5 and 100.  
**Default value: _10_**
## Monitor - `monitor`
_**Command Purpose:**_ Monitor or unmonitor channels in your Guild.
_**Switches**_:  
* `--on` → Enable monitoring.
* `--off` → Disable monitoring.
* `-c [channel1/category1] [channel2/category2] ...` → Specify the channels or categories to monitor.
* `--all` → Perform this action to ALL the channels in your Guild.  

_**Description:**_ Monitoring is the primary feature of Thermostat. When you monitor a channel, Thermostat will change the slowmode of the channel if the messages in a channel are being sent at a high rate.
## Sensitivity - `sensitivity`
_**Command Purpose:**_ Sets the sensitivity level for the channel. Requires a value that is larger than 0, you may use decimal numbers.  
_**Switches**_:  
* `[-s] <sensitivity>` → New value of sensitivity to set.
* `-c <channel1/category1> <channel2/category2> ...` → Specify the channels or categories to modify.

_**Description:**_ The sensitivity for a channel is a specific value that shows how easily Thermostat responds to many messages coming in. The higher the sensitivity, the easier for Thermostat to increase slowmode. Setting the value to a number larger than one will expand the limits of increasing slowmode by a factor of that number. If the sensitivity is 4, slowmode will kick in 4 times as fast as the default. However, if the sensitivity is 0.5, it will kick in half as fast as the default, quarter as fast if the sensitivity is 0.25, etc.  
**Default value: _1_**
## Set Bounds - `setbounds`
_**Command Purpose:**_ Sets the upper and lower bounds for the slowmode of the channel.  
_**Switches**_:  
* `[-m] <minimum>` → Set the minimum slowmode bound.
* `[-M] <maximum>` → Set the maximum slowmode bound.
* `-c <channel1/category1> <channel2/category2> ...` → Specify the channels to apply this action to.

_**Description:**_ When you set slowmode bounds, the automatic slowmode Thermostat will apply will stay within the bounds you have set.

![](https://raw.githubusercontent.com/OpenSrcerer/thermostat/master/img/utility.png)
## Filter - `filter`
**[EXPERIMENTAL]** Enables/Disables curse-word filtering for a channel.

![](https://raw.githubusercontent.com/OpenSrcerer/thermostat/master/img/informational.png)
## Chart - `chart`
Shows an informational menu about charts, to visualize the activity of your channels. Thermostat currently supports one chart, Slowmode Frequency (slowfreq).
## Get Monitor - `getmonitor`
Shows which channels are currently being monitored or filtered in your server.   
## Info - `info`
Shows this command list. 
## Settings - `settings`
Shows details about the configuration of the given channel, such as if it's currently being monitored or filtered, the bounds you have provided, etc. 

![](https://raw.githubusercontent.com/OpenSrcerer/thermostat/master/img/other.png) 

## Prefix - `prefix`
Manages Thermostat's prefix in the server.     
## Vote - `vote`
Shows links to vote for Thermostat on different bot listing sites. Thank you for your support! 
## Invite - `invite`
Provides an invite link to Thermostat's support server. Also contains a link to directly invite the bot!