### Commands
- **/jobs help** - View help page
- **/jobs done** - Done work and leave workspace
- **/jobs addtool <job>** - Get adding tool for specified job
- **/jobs join <job>** - Join to job
- **/jobs join <job> <player>** - Get a player to job
- **/jobs info <job>** - Get info about job
- **/jobs info <job> <player>** - Get player's info about job
- **/jobs leave <job>** - Leave from job
- **/jobs leave <job> <player>** - Dismiss player from job
- **/jobs list** - View jobs list with workers count
- **/jobs start <job>** - Move to workspace and start work
- **/jobs reload** - Reload plugin configuration (without database)
- **/jobs remtool <job>** - Get removing tool for specified job
***
### Permissions
- jobs.help - Allows use _/jobs help_ [default: all]
- jobs.done - Allows use _/jobs done_ [default: all]
- jobs.addtool - Allows use _/jobs addtool_ [default: operators]
- jobs.join - Allows use _/jobs join_ [default: all]
- jobs.join.other - Allows use _/jobs join_ with player arg [default: operators]
- jobs.info - Allows use _/jobs info_ [default: all]
- jobs.info.other - Allows use _/jobs info_ with player arg [default: operators]
- jobs.leave - Allows use _/jobs leave_ [default: all]
- jobs.leave.other - Allows use _/jobs leave_ with player arg [default: operators]
- jobs.list - Allows use _/jobs list_ [default: all]
- jobs.reload - Allows use _/jobs reload_ [default: operators]
- jobs.remtool - Allows use _/jobs remtool_ [default: operators]
- jobs.start - Allows use _/jobs start_ [default: all]
- jobs.usetools - Allows use admin tools for blocks selection. Without this permission player, which will try use selection tools will be ignored. [default: operators]