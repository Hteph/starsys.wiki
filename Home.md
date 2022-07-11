# Welcome to the starsys wiki!

Here there will be information about the Star system creator that I develop on my (limited) free time.
The goal is to produce a web page that produces a complete (fictional) star's celestial system with added info about as possible (inhabitants, politics, factions, various social metrics) to be used as a source of inspiration for rpg players or authors. 

**But** it is mainly a tool for me to test things while I learning new stuff, so the codebase is fluid and nothing to neither learn from or expect any coherence in.

So it is mainly created for my own amusement and as a learning opportunity, so warning for strange behaviour, sometimes incomplete implementations and frequent changes.

I infrequently upload new versions to here: [AWS based page](http://star.schedim.com/)(Currently down, AWS killed it and then life happended to me, as of 11/7-22 I'm working on it).

## Development log
Here is the notes about what's happening (warning: can be outdated). 

New UI that actually are presenting things in an orded way finished, and you can now save the generated system with a click of a button (that was a hairy one).

Sadly the fixes to the random name generator demanded Java 17, and after upgrading and rewriting that I discovered that AWS don't support Java 17 yet. I'm investigation if I should back down the generator or if AWS will support 17 anytime soon.

Also I probably will change the color palette, I’m getting closer but are not satisfied yet.

### Current Development goal
* The celestial stuff is mostly finished on the single star system level
* Create Biosphere, this part will see a lot of changes, but it is a huge undertaking so it will take a while …
* Temperature: graphic presentation of Day/Night cycle

### Known bugs
* Magnetic fields for Jovians do not add their magnetic field to their moons
* Presentation of tide-locked planets rotation periods.

### Todo (2021-11-25) (in no particular order)
* Add some example asteroids (similar to moons)
* Create multiple stars system
* Better handling of response to different screen sizes (continuous fight)
* Surface temp table for tide-locked planets
* More work on the fact presentation
* Change colour schema for the homepage
* Temperature: i'm not entirely in love with the current model, it is lacking in regarding moderating factors and ground-air dynamics. 
