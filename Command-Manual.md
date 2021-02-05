***
## **<>** = Mandatory Arguments
## **[ ]** = Optional Arguments

## Monitor
`th!monitor/mn <true/false> [channels/categories]`.  
Use **th!monitor false all** to remove all channels from monitoring. Adds text channels to the slowmode monitoring database.    
## Set Bounds  
`th!setbounds/sb <min/max> <slowmode> [channels/categories]`.  
Sets the upper and lower bounds for the slowmode of the channel. This means that when Thermostat adjusts this channel's slowmode, the slowmode will be kept within the minimum/maximum limits you have provided.  
## Filter
`th!filter/ft <true/false> [channels/categories]`.  
**[EXPERIMENTAL]** Enables/Disables curse-word filtering for a channel.

***
_**The purpose of the SetBounds command, is to manage the two extremes of your slowmode.** For example, if your chat is inactive, it's going to sit on the minimum limit. This is default zero, but by changing it with the command, you can have a minimum slowmode of your choice. 
On the flipside, due to sheer activity on the text channel, the slowmode value will continue rising until it hits either the Discord hard cap of six hours, or the maximum limit that you have configured._
***

## Get Monitor
`th!getmonitor/gm`.  
Shows which channels are currently being monitored or filtered in your server.   
## Settings
`th!settings/st [channel]`.  
Shows details about the configuration of the given channel, such as if it's currently being monitored or filtered, the bounds you have provided, etc.  
## Sensitivity
`tb!sensitivity <sensitivity> [channels/categories]`.  
Sets the sensitivity level for the channel. Requires a value between -10 and 10, you may use decimal numbers. The higher the sensitivity, the easier for Thermostat to initiate slowmode. Default value: 0.  

## Chart
`th!chart/ch <charttype>`.  
Shows an informational menu about charts, to visualize the activity of your channels. Thermostat currently supports one chart, Slowmode Frequency (slowfreq).
## Prefix
`th!prefix/px OR @Thermostat prefix/px`.  
Manages Thermostat's prefix in the server.   
## Info
`th!info/io/help/hp [command]`.  
Shows this command list.   
## Vote
`th!vote/vo`.  
Shows a link to vote for Thermostat on top.gg.   
## Invite
`th!invite/iv`.  
Provides an invite link to Thermostat's support server. Also contains a link to directly invite the bot!