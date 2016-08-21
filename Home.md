Welcome to the forum-mafia-utilities wiki!

For information about this project, please see the readme.

# Usage guide

After installing the script, go to any game thread and scroll down to below the Quick Reply section.
You should find a button labeled `Turn on Forum Mafia Utilities for this thread`.

Clicking this button will initialise the script and bring up the main interface.

The first thing you should do is to fill out some basic information so that the script can function. Click on the button labeled "Show game configuration", which will open up the options for configuring a game. For now, you'll want to enter the GM name (as many as you want) and enter the list of players. You can add players one by one via the `+` button, or you can paste in a list using the `Paste...` button. Clicking `Reset` will reset the player list, in case you screw up. Oh, and night time does nothing yet.

## Vote tallies

The most basic requirement for getting tallies is the GM name - you must enter a GM name before doing anything else. Also, if you visit the first page of a thread while the script is enabled, the GM name should be automatically filled out. Once you have entered the GM name, you can begin collecting data for tallies. In order to have an accurate tally, you need to visit every page at least once while the script is enabled. There is a menu near the top of the interface showing you a list of all the pages. Pages that you have fully gathered data from will be coloured pink while pages that you do not have data for will be grey; pages that you have partial data for (meaning that there might have been new posts since you last visited that page) will be a light pink.

You may have noticed the day tab, which lets you access multiple tallies more easily. Use the `+` and `-` buttons on the sides to adjust the number of days that there have been. Now for each day, you should specify the start and end. Currently you can only do this via post numbers, by clicking the `Post #?` button.

After you have done this, you should now be able to click `Update tally` and see a tally.

## Player detection

FMU detects players by comparing strings against the player list that you provide (which is case sensitive) and finding the most similar name. As of right now, the only way to add nicknames for players is via the alias functionality. To use that, click the `+Alias` next to a player's name to add another name for them. This can also be used for (it's supposed to be used this way, actually) adding subs and recognising them as the same player.

# Fields



# Planned features

- Be able to mark players as dead on nights and days instead of just nights only
- Script-wide settings and data management options
- More customisation options for tallies as well as bbcode/voting log representations of tallies
- Specify starting and ending points for days by time instead of just by post number
- Automatically detect night posts/day start and end
- Set global nicknames for players
- Improve user interface design
- Customise colour scheme
- Add tooltips and possibly a tutorial
- Notify user of updates at regular intervals
- Customise unvote/vote keywords for tallies
- Sort/rearrange player list
- Take notes about players