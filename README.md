<img src="images/hero.png" alt="Home dashboards: a 3D cutaway of our home, shown on a tablet on the wall." width="100%">

# Our home dashboards

My wife and I run our home from two screens, built with AI help to my taste: one on our phones and one on a tablet on the hallway wall. Both sit on top of Home Assistant.

These are the real screens running on made-up data, with stand-in pictures. The code stays private.

## The house, in 3D

I'm really proud of this one. Each floor is modelled and rendered, and it lights up with the real lamps. Turn one on and its light falls across that room. Tap it on the picture to switch it.

<img src="images/top-floor.png" alt="The wall panel showing the top floor in 3D at night, with some lamps lit and a switch board for every room." width="100%">

<img src="images/bottom-floor.png" alt="The wall panel showing the bottom floor in 3D by day, with a switch board for every room." width="100%">

## In a pocket

<img src="images/phone.png" alt="Two phone screens: weather and temperature, then lights and floors." width="100%">

The phone keeps its own warm look: one thumb-friendly column with a dock at the bottom.

## What it does for us

- **See the whole floor at once**, with what's on easy to spot.
- **Every room's switches on one page.** No digging.
- **A temperature dial** you drag.
- **Weather, calendar, shopping list and bin day** where we walk past them.
- **Jimmy**, our dog, turns up in the corners. He has earned it.
- **Costumes** for festivals, and story looks from Harry Potter and Middle-earth.

## How it fits together

<p align="center"><img src="images/how-it-fits.png" alt="Home Assistant feeds a phone dashboard and a hallway panel. A change is built and reviewed, tried on a copy, then released." width="600"></p>

## The toolbox

| Tool | Why it's here |
|---|---|
| Home Assistant | Knows the state of the house |
| Blender | Builds and renders the 3D floors |
| Plain JavaScript | The wall panel's files are readable as they are |
| esbuild | Packs the phone version into small files |
| A budget Fire tablet | Cheap enough to live on a wall |
| GitHub | Every change has a history and a way back |
| Claude and Gemini | One builds, the other reviews. I approve the looks |

## What I learned

**The first 3D drawing looked nothing like our home.** Rebuilding it from floor plan sizes and photos did the trick.

**A small tablet can't do live 3D.** So the pictures are drawn ahead of time, one layer of light per lamp, and stacked only when a lamp changes.

**One dial beats four buttons.** Two pairs of plus and minus were clumsy. One arc was not.

**A tiny wobble shouldn't change the temperature.** It once did. Now a handle moves only after a real drag.

**Pretty can be unreadable.** A frosted-glass look once made cards hard to read. Solid cards won.

**Saved is not live.** A change reaches the house only when I release it, with a version number and a way back.

## Next door

The computer behind all this has its own page: [Home server](https://github.com/nayaksom/home-server).

The room downstairs has one too: [Home theatre](https://github.com/nayaksom/home-theatre).
