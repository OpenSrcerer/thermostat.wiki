### Thermostat is a bot created with large, active servers in mind, therefore easy to work with and easily customizable. Its' sole purpose is to manage slowmode for you. No need to worry about waves of members giving you and your administration team a headache! Just plug Thermostat in your server, set it up with one simple command - and you're good to go.
### To set up, all you have to do is use the th!monitor command (see below). It is that straightforward!

Manage how it behaves in each channel: The maximum and minimum slowmodes it can reach. Add whole categories of channels without a fuss.

_If you're an owner of a large server that wants to keep your server free of slowmode management, Thermostat is the bot for you._

***

# **Full Command Reference**:

## Monitor
`th!monitor/mn <channels/categories>`. 
Adds text channels to the slowmode monitoring database.   
## Unmonitor
`th!unmonitor/um <channels/categories>`.  
Removes text channels from the slowmode monitoring database.   
## Set Minimum
`th!setminimum/sm <channels/categories> <slowmode>`.  
Sets the lower bound for the slowmode of the channel.   
## Set Maximum
`th!setmaximum/sx <channels/categories> <slowmode>`.  
Sets the upper bound for the slowmode of the channel.   

***
_**The Set Minimum and Set Maximum commands serve as bounds for the two extremes of your slowmode.** For example, if your chat is inactive, it's going to sit on the minimum limit. This is default zero, but by changing it with the command, you can have a minimum slowmode of your choice. 
On the flipside, due to sheer activity on the text channel, the slowmode value will continue rising until it hits either the Discord hard cap of six hours, or the setmaximum limit that you have configured._
***

## Get Monitor
`th!getmonitor/gm`.  
Shows which channels are currently being monitored in your server.   
## Unmonitor All
`th!unmonitorall/ua`.  
Stops ALL your channels from being monitored.   
## Settings
`th!settings/st [channel]`.  
Shows details about the configuration of the given channel, like its' sensitivity and bounds.  
## Sensitivity
`th!sensitivity/ss [channel] <sensitivity>`.  
Sets the sensitivity level for the channel. Requires a value between -10 and 10, you may use decimal numbers. The higher the sensitivity, the easier for Thermostat to initiate slowmode. Default value: 0.  

## Chart
`th!chart/ch`.  
Shows an informational menu about charts, to visualize the activity of your channels.  
## Prefix
`th!prefix/px OR @Thermostat prefix/px`.  
Manages thermostat's prefix in the server.   
## Info
`th!info/io/help/hp`.  
Shows this command list.   
## Vote
`th!vote/vo`.  
Shows a link to vote for Thermostat on top.gg.   
## Invite
`th!invite/iv`.  
Provides an invite link to Thermostat's support server. Also contains a link to directly invite the bot!