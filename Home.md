### Thermostat is a bot created with large, active servers in mind, therefore easy to work with and easily customizable. Its' sole purpose is to manage slowmode for you. No need to worry about waves of members giving you and your administration team a headache! Just plug Thermostat in your server, set it up with one simple command - and you're good to go.
### To set up, all you have to do is use the th!monitor command (see below). It is that straightforward!

Manage how it behaves in each channel: The maximum and minimum slowmodes it can reach. Add whole categories of channels without a fuss.

_If you're an owner of a large server that wants to keep your server free of slowmode management, Thermostat is the bot for you._

***

Full Command Reference (You must have the Manage Channels permission to use commands):

`th!monitor/mon/m <channels/categories>`. Adds text channels to the slowmode monitoring database.   
`th!unmonitor/unmon/um <channels/categories>`. Removes text channels from the slowmode monitoring database.   
`th!setminimum/setmin/smn <channels/categories> <slowmode>`. Sets the lower bound for the slowmode of the channel.   
`th!setmaximum/setmax/smx <channels/categories> <slowmode>`. Sets the upper bound for the slowmode of the channel.   
`th!getmonitor/getmon/gm`. Shows which channels are currently being monitored in your server.   
`th!unmonitorall/unmonall/uma`. Stops ALL your channels from being monitored.   
`th!settings/s [channel]`. Shows details about the configuration of the given channel.  
`th!sensitivity/sens [channel] <sensitivity>`. Sets the sensitivity level for the channel. Requires a value between -10 and 10, you may use decimal numbers. The higher the sensitivity, the easier for Thermostat to initiate slowmode. Default value: 0.  

`th!prefix OR @Thermostat prefix`. Manages thermostat's prefix in the server.   
`th!info/i/help/h`. Shows this command list.   
`th!vote/v`. Shows a link to vote for Thermostat on top.gg.   
`th!invite/server`. Provides an invite link to Thermostat's support server. Also contains a link to directly invite the bot!


***

### For the tinkerers who want to run the bot themselves (however, please don't run a public instance without permission):
Backend, Thermostat runs using a MySQL database. **The git package includes a .sql file** with the appropriate database design to run Thermostat in. Import the design to your database server, and run Thermostat. [Click here](https://stackoverflow.com/questions/17666249/how-do-i-import-an-sql-file-using-the-command-line-in-mysql) for information on how to import a SQL database.