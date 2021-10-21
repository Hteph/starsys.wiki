# Welcome to the starsys wiki!

Here there will be information about the Star system creator that I develop on my (limited) free time.
The goal is to produce a web page that produces a complete (fictional) star's celestial system with added info about as possible (inhabitants, politics, factions, various social metrics) to be used as a source of inspiration for rpg players or authors. 

**But** it is mainly a tool for me to test things while I learning new stuff, so the codebase is fluid and nothing to neither learn from or expect any coherence in.

So it is mainly created for my own amusement and as a learning opportunity, so warning for strange behaviour, sometimes incomplete implementations and frequent changes.

I infrequently upload new versions to here: [AWS based page](http://star.schedim.com/system)

## Development log
Here is the notes about the different versions (in brief)

### Current Development goal
The celestial stuff is mostly finished on the single star system level
Create Biosphere, this part will see a lot of changes, but it is a huge undertaking so it will take a while …

### Known bugs
* Random name generator has (again) switched to default naming instead of Roman sounding names <- Comes and goes
* Magnetic fields for Jovians do not add their magnetic field to their moons
* Sometimes tidelocked planets gets strange rotation periods and the temperature details 

### Todo (2021-10-21) (in no particular order)
* Change the tabs to a better version so it looks a bit snazzier - in local test
* Add accordion to moons as they are a chore to scroll through - in local test
* Add some example asteroids (similar to moons)
* Create multiple stars system
* Better handling of response to different screen sizes
* Creating a simple start web page with a form-sumbit thing and a change of the API to handle that, for future more advanced inputs. - in local test
* Surface temp table for tidelocked planets
