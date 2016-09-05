1. [Getting started](#getting-started)
 1. [Game set-up](#game-set-up)
 2. [Data collection](#data-collection)
2. [Days](#days)
3. [Vote tallies](#vote-tallies)
4. [Game moderators](#gms)
5. [Players](#players)

# Usage guide

<a name="getting-started" />
## Getting started

After installing the script, go to any thread on the Forums of Loathing and scroll to the bottom of the page. You should find the main interface for the script there, right under the Quick Reply section. To activate the script for a particular thread, click the `Start game` button. You can disable the script for that thread by clicking `Delete game` at any time.

<a name="game-set-up" />
### Game set-up

To use the main features of the script, you need to enter some basic information about the game so that the script can function. To enter these, click the `Show game configuration` button to open up some game-specific options. You can click the `+` by GM names to enter a GM name. Alternatively, you can visit the first page of the thread to have the GM name automatically entered.

You should also enter the names of all players in the game. You can add players one by one via the `+` button, or you can paste in a list using the `Paste...` button. Clicking `Reset` will reset the player list, in case you screw up.

<a name="data-collection" />
### Data collection

Important features of this script, namely vote tallies, require game data to work correctly. Once you have a GM name set, the script automatically collects data from each page it sees and saves it locally. You can see how much data the script has collected by the Page bar near the top of the interface. Each page is colour-coded by whether the script has data for that page or not: deep pink represents complete data, grey represents no data, and light pink represents partial data (meaning that there may have been new posts since the script last saw that page).

<a name="days" />
### Days

Right below the page bar is the day bar, which lets you edit and switch between the days in the game. Use the `+` and `-` buttons on the sides to adjust the number of days in the game.

Each day has 2 boundary points: a start and an end. You can specify these either using post numbers or with a specific timestamp.

<a name="vote-tallies" />
## Vote tallies

If you have completed the basic game set-up and collected some game data, you can generate a voting tally by clicking the `Update` button. The generated tally will only be for the selected day and will be based on the boundary points that you specified. The tally will also be saved locally, so you can switch between days to quickly see different tallies.

### BBcode tally

After generating a voting tally, you can also get a BBcode representation of it by clicking the `Copy BBcode` button. This can be customised further in the script settings to show post numbers or include colours.

### Voting log

You can also generate a log of all detected votes for manually tallying purposes by clicking `Copy vote log`.

### Pop out display

You can choose to "pop out" the tally and have it follow your position on the page. This can be undone by clicking the `Close` button.

<a name="gms" />
## GMs (game moderators)

In order to collect game data (which is needed for vote tallies), you'll need to enter a GM name. If you visit the first page of a thread, this will be automatically entered for you. Otherwise, click the `+` button next to GM names to enter a GM name manually. You can add multiple GMs if necessary. In order to remove a GM, click on their name.

<a name="players" />
## Players

Displayed under the game configuration options is a list of players in the game. **Player names are case sensitive**.

### Management

You can add multiple players at once by clicking `Paste...` and pasting in a player list. Numbering and whitespace *should* be stripped automatically. Alternatively, you can add players one by one by clicking the `+` button and entering their name. You can also add players by clicking on the names of unrecognised players in vote tallies (highlighted in orange).

Player names can be edited by by clicking on their name and entering the new name. Players can be removed by clicking the `-` button that appears when you hover over them. You can also delete all players at once by clicking the `Reset` button.

### Dead players

When players die, they should be marked as such so that vote tallies for future days won't display them. To mark players as dead or alive, click the box next to their name that says `dead` or `alive` to toggle their state of living. You need to specify when they died as well - if they died during the night or were lynched, they died at night. Unintuitively, a player only counts as dying during the day if they were daykilled. To toggle between day/night, click the `day` or `night` box. Click on the box with a number to set the specific day/night of death.

### Groups

Players can be categorised into groups - by default there are 4 groups: unknown, innocent, mafia, and AWT. This is mostly used for creating coloured tallies. When a player's affiliation becomes known, whether through their death or some other means, you can change their group by clicking the bar to the left of their name.

You can customise the default groups by clicking on a group to remove it, clicking the coloured bar on the left to change the colour, or the `+` to add new groups.

### Aliases

You can add aliases for players by hovering over them and clicking the `+Alias` button that appears. Aliases are used by the script to associate two names together. For example, adding an alias of "peefer" to a player named "PhoenixFireRising" will detect `Vote: peefer` as `Vote: PhoenixFireRising`, and so on. You can remove an alias by clicking on it.

## Fields

### Pages

A list of all pages in the thread is shown at the top. They are coloured based on whether the script has data for that page or not. A deep pink signifies a full set of data, a light pink signifies a partial set of data (meaning that there may have been new posts since you last collected data there), and a light grey signifies no data. Visiting a page will automatically gather data; you'll want data for every page to have as accurate a voting tally as possible. Do note that no data will be collected unless you have registered a GM name.

## Options

#### Include/Exclude post numbers

Choosing to include post numbers will add a link to the relevant post next to each player's name in BBCode vote tallies.

#### Include/Exclude dead players

If dead players are excluded, votes cast by players marked as dead will be automatically removed.

#### Include/Exclude colours

This toggles whether the BBCode tally is coloured or not.

# Roadmap / To-do

## v0.6.0

- Show all GM posts in one place
- Save copy of rules for easy access 
- Better player display

## v0.7.0

- Track unvotes in vote tallies
- Global nickname system for players
- Filter player list
- Copy all tallies together

## v1.0.0

- Rearrange and sort player list
- Show player vote history
- Advanced customisation of bbcode tallies and vote logs
- Show events in vote log (e.g. when someone takes the lead in voting)
- Show raw post when hovering over name

## Beyond

- Links to player profiles
- Support for resurrection
- Better support for subs
- Automatically detect night posts and day start/end
- Automatically detect players
- Automatically detect nightfall time
- Add tooltips and possibly a tutorial
- Notify user of updates at regular intervals
- Automatically detect deaths
- Customise colour scheme
- Improve user interface design
- Save notes about players
- Support for other browsers
- Support for colosseums
- Support for day 0