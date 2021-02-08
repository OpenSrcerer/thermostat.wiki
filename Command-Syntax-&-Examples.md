![](https://raw.githubusercontent.com/OpenSrcerer/thermostat/master/img/monitoring.png)

## Caching Size - `csize`
_**Command Purpose:**_ Sets the Caching Size for your guild.  
_**Switches**_:  
* 
*   
_**Description:**_ _Caching Size_ represents the number of messages that need to be sent before Thermostat adjusts the slowmode of a channel. **The default caching size is 10**, meaning that Thermostat will change the slowmode every 10 messages. Using this command, you can change the caching size to a number sitting inclusively between 5 and 100.
## Monitor - `monitor`
Monitor one or more channels. Monitoring channels is Thermostat's primary feature.
## Sensitivity - `sensitivity`
Sets the sensitivity level for the channel. Requires a value between -10 and 10, you may use decimal numbers. The higher the sensitivity, the easier for Thermostat to initiate slowmode. Default value: 0.  
## Set Bounds - `setbounds`
Sets the upper and lower bounds for the slowmode of the channel. This means that when Thermostat adjusts this channel's slowmode, the slowmode will sit within the minimum/maximum limits you have provided.  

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