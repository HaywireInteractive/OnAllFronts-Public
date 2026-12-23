# On All Fronts release notes

What changed in each Steam build of On All Fronts, newest first. The game shows the same notes under What's new on its main menu.

## Build 27637027 (2026-12-23)

Big update: every role now uses the new soldier character, AI fights with more suppression, cover use and corner-leaning, and engineers can work bridges. There's also an offline shooting range, passengers can direct AI drivers, and a Mac beta is now on Steam's mac-beta branch.

### Game Modes & Platforms

- Added an offline shooting range
- Added a Mac beta on the mac-beta Steam branch, updated nightly
- AI combat now starts after a one-minute map countdown
- Added an attack across the ZdvyzhWest JAB crossing from A23 on MakarivRelease

### Soldiers & Weapons

- All roles now use the new soldier character
- The new character has the RPG-7 and Light Anti-Tank role
- The new character has the tourniquet, engineer tools and Engineer role
- Ported the AKMS and USP to the new character
- Added breathing aim sway and a limited hold-breath
- Added jump sounds
- Vaulting now lets you climb out of trenches and through windows
- Widened the lean so corners hide you while upright
- Soldiers' aim and hitboxes now tilt as they lean
- Player shots at moving soldiers are now lag-compensated
- Lined up the AKMS iron sights and set rifles to a 100 m zero
- The AKMS now aims through its red-dot sight
- Supply crates and trucks now stock RPG-7 rockets

### AI

- Overhauled AI battles with suppression, breaking, cover use and accuracy changes
- Soldiers now have reaction times
- AI soldiers can lean out to fire from corners
- AI leaves corners that are exposed to its current enemy
- AI stops more precisely at cover and corner positions
- AI engineers now work bridges, and retreating forces blow the bridge behind them
- Posted squads hold their positions during cover searches and when targets hide
- Posted defenders stay put when they hear unseen gunfire
- Soldiers keep their cover claim when switching to an enemy that cover hides
- Idle soldiers walk back after being pushed out of place
- Dense groups now settle instead of repeatedly stepping aside
- Soldiers reroute around obstructed open fence gates
- Attacking APCs stay with their dismounted squads
- Makariv's attacking APC companies now spread across all three routes

### Vehicles

- Passengers can direct the AI driver from their seat or the map
- Press a seat key twice to take an AI soldier's vehicle seat
- One press of F now gets you in or out of a vehicle once
- The tank gunner's sight now holds when you order a Move from that view
- AI drivers can replan road routes when an enemy is seen nearby
- AI trucks now avoid tight ground
- AI vehicles stopped on blocked cells can now route out
- AI vehicles can move out of a neighbor's way to reachable ground
- Lead transports keep moving through reachable waypoints
- Tanks can knock down generated utility poles
- Added collision to the JAB's carried bridge and rested its arm on the hull
- The M923's steering wheel now turns correctly with the vehicle

### Combat & Effects

- Airstrikes now have side-specific aircraft, bombs and flyby audio
- Soldiers thrown in groups now ragdoll, including distant ones
- Seated riders now show blood effects behind truck cover

### UI & Controls

- Added tank look and tank aim sensitivity sliders
- The game over screen now offers Main Menu, Change Map and Quit Game
- Steam release notes now appear in the game
- The multiplayer page shows live official server details
- Made joining the playtest server clearer
- Slow server joins now get an explanation instead of a timeout message
- Added on-screen timing for incoming fire support shells and bombs
- Your death is now announced in the middle of the screen
- Friendly infantry markers now group by proximity and map zoom
- The artillery range now appears as a translucent tint on the map
- Replaced icon art with project-made icons and removed non-Steam credit links
- Truck inventory keys are now labeled Load and Unload in the controls help

### World & Visuals

- Improved generated neighborhoods and grounded their driveways
- Connected driveway wear, weather and crop patterns
- Restored soil detail and softened crop field edges
- Distant forests now match the level's trees more closely
- Restored Stryker textures

### Bug Fixes

- Soldiers no longer lean through walls
- AI weapons are now raised along the body instead of toward the last target
- Fixed Stryker and BTR-82 barrel animation to match gunner aim
- AI riders left outside the playable area are now killed and can't be possessed
- Direct splash hits now create a single explosion
- Small drone boost now follows your Sprint Mode setting
- Dragged sightings now stay where you drop them until confirmed
- Move orders now work for formations reduced to platoon strength
- Missing friendlies now appear on the full map
- Nearby vehicles stay visible after closing the standalone map
- The commander's map menu stays available when the drone is far from your soldier
- HUD messages and battlefield-exit warnings now show above vehicle optics
- Fixed flickering doorway thresholds and casings in generated buildings

### Performance

- Improved navigation performance for large groups moving on big maps
- Moved loading of saved navigation data off the main game thread
- Reduced ground checks for standing soldiers
- Limited tank wreck lighting to the area around each fire
- Removed redundant tank track updates in the drone view
