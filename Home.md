# Welcome to the starsys wiki!

Here there will be information about the Star system creator that I develop on my (limited) free time.
The goal is to produce a web page that produces a complete (fictional) star's celestial system with added info about as possible (inhabitants, politics, factions, various social metrics) to be used as a source of inspiration for rpg players or authors. 

**But** it is mainly a tool for me to test things while I learning new stuff, so the codebase is fluid and nothing to neither learn from or expect any coherence in.

So it is mainly created for my own amusement and as a learning opportunity, so warning for strange behaviour, sometimes incomplete implementations and frequent changes.

I infrequently upload new versions to here: [AWS based page](http://star.schedim.com/)

## Development log
Here is the notes about what's happening (warning: can be outdated). 

Right now I tries to decide upon a design of the layout, and I'm a 
complete klutz at such things so be prepared for weird looks for a while. I leaning towards LCARS right now, but not sure if it is right.

After staring at the UI for a while and done some reading and thinking, I think, while looking cool, it ties the app to much to the Star Trek franchise… and I want a more generic feel.

### Current Development goal
The celestial stuff is mostly finished on the single star system level
Create Biosphere, this part will see a lot of changes, but it is a huge undertaking so it will take a while …

### Known bugs
* Random name generator has (again) switched to default naming instead of Roman sounding names <- Comes and goes - only happens on server ... I have to rewrite that section anyway when I upgrade to Java 17
* Magnetic fields for Jovians do not add their magnetic field to their moons
* Sometimes tidelocked planets gets strange rotation periods and the temperature details 
* Magnetic field is doubled on Jovians (frontend)

### Todo (2021-10-21) (in no particular order)
* Upgrade to Java 17
* Change the tabs to a better version so it looks a bit snazzier - on server for evaluation together with a new theme
* Add some example asteroids (similar to moons)
* Create multiple stars system
* Better handling of response to different screen sizes
* Surface temp table for tidelocked planets
