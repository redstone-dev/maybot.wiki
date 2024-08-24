To get maybot working properly, you will need to configure some things after running the setup script. They're not hard, don't worry.

## `.env`
You'll need to create a new application in the Discord developer portal, then put the bot token in the blank next to `BOT_TOKEN=`.This is *absolutely critical* for maybot. It literally will not run without it.

## `bot_settings.json`
`bot_settings.json` contains some settings related to maybot commands. 

First, you'll need to go to Advanced in your Discord client settings, then turn on Developer Mode. This will let you get the IDs of some channels maybot will use.

Then, right-click on the channel you want to use for the Hall of Infamy. Click on "Copy ID". In `bot_settings.json`, under `hoi`, next to `channel_id`, paste in that ID, replacing the 0 that's already there.

Finally, do the same thing again, but for `starboard`.

Other settings in `bot_settings.json` include the prefix for the `sync-tree` command (which is owner-only and should be run whenever you make a change to an application command), and setting the emojis that maybot will look for when adding to the starboard. (That value is a string because emoijs are just one character anyways.)
