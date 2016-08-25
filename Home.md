# Usage guide

[Getting Started](#getting-started)

<a name="getting-started" />
## Getting started

After installing the script, go to any game thread on the Forums of Loathing and scroll to the bottom of the page. You should find the main interface for the script there, right under the Quick Reply section.
To use the script for a particular thread, click the `Start game` button. You can disable the script by clicking `Delete game` at any time.

## Game set-up

To use the main features of the script, you need to enter some basic information about the game so that the script can function. To enter these, click the `Show game configuration` button to open up some game-specific options. You can click the `+` by GM names to enter a GM name. Alternatively, you can visit the first page of the thread to have the GM name automatically entered.

You should also enter the names of all players in the game. You can add players one by one via the `+` button, or you can paste in a list using the `Paste...` button. Clicking `Reset` will reset the player list, in case you screw up.

## Vote tallies

The most basic requirement for getting tallies is the name of the GM. Once the script has a GM name, it can begin collecting data for tallies. The script wants data from each page so that it can create an accurate vote tally. There is a menu near the top of the interface, showing you a list of all pages in the thread. Pages are colour-coded by whether the script has data for that page or not: deep pink represents full data, while grey represents no data. Light pink represents partial data (meaning that there may have been new posts since the script last saw that page).

Below the page menu is the day menu, which lets you edit and switch between the days in the game. Use the `+` and `-` buttons on the sides to adjust the number of days in the game. For each day, you should specify the starting and ending point of that day, either with post numbers or by a specific date.

After you have done this, you should now be able to click `Update tally` to generate a vote tally for your current selected day. You can also generate tallies in BBcode for posting to the forums or a log of all detected votes. Vote tallies are saved locally so that you can seamlessly switch between tallies for different days.

## Player detection

Forum Mafia Utilities detects players by comparing strings against the list of players that you provide (which is case sensitive) and finding the most similar name. As of right now, the only way to add nicknames for players is via the alias functionality. To use that, click the `+Alias` next to a player's name to add another name for them. This can also be used for (it's supposed to be used this way, actually) adding subs and have the script recognise them as the same player.

# Fields

## Pages

A list of all pages in the thread is shown at the top. They are coloured based on whether the script has data for that page or not. A deep pink signifies a full set of data, a light pink signifies a partial set of data (meaning that there may have been new posts since you last collected data there), and a light grey signifies no data. Visiting a page will automatically gather data; you'll want data for every page to have as accurate a voting tally as possible. Do note that no data will be collected unless you have registered a GM name.

## GM names

In order to collect game data (which is needed for vote tallies), you'll need to enter a GM name. If you visit the first page of a thread, this will be automatically entered for you. Otherwise, click the `+` button next to GM names to enter a GM name manually. You can add multiple GMs if necessary. In order to remove a GM, click on their name.

## Player names

In order to have accurate voting tallies, you need to enter the names of all players in the game. Player names are theoretically case sensitive, but the script should correct the names for you when it can.

You can enter player names individually via the `+` button or all at once via the `Paste...` button. Don't worry about extraneous whitespace or numbering as the script should automatically strip those for you. If you make a mistake, you can use the `Reset` button to delete all entered players as well as any data associated with them.

### Player status

Players have "statuses" associated with them - basically, whether they are alive or dead, and if dead, when they died. Knowing this lets the script automatically remove dead players from vote tallies. To set a player as alive or dead, click the box to the right of their name to toggle between the two. If a player is set as dead, you will get additional options to set the time of their death. Clicking "day"/"night" lets you toggle between whether they died during the day or at night and clicking the number will let you set the specific day/night.

Players who are lynched are traditionally considered to have died during the day, but you should mark them as dying during the night.

### Aliases

You can set as many aliases for players by clicking `+Alias` next to a player's name. There is no limit to how many aliases you can set, and you can remove aliases by clicking the name of the alias. This is intended to be used when a player subs in for another player, so that the script knows to treat them as the same player. You can also use this to set nicknames for players, until a proper nickname functionality is implemented.

### Removing or editing players

You can edit player names by clicking their name and entering the updated name in the prompt that pops up. Players can also be removed by clicking the `-` button to the right of their name. To remove all players, click the `Reset` button near the top of the player list.




# Roadmap / To-do

## Bugfixes

- Mark dead players as unrecognised and invalidate votes for them

## Base features

- Support resurrection
- More customisation options for tallies
- Automatically detect night posts/day start and end
- Customise unvote/vote keywords for tallies
- Script-wide settings and data management options
- Set global nicknames for players
- Add tooltips and possibly a tutorial

## Extended features

- Notify user of updates at regular intervals
- Automatically detect deaths
- Customise colour scheme
- Improve user interface design
- Sort/rearrange player list
- Save notes about players
- Support for other browsers