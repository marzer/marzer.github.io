+++
description = "The desktop learns to work with nobody at it, and Harbinger gets a title screen, four forests, a gate that builds itself and a boss."
tags        = ["c++", "gamedev", "engine", "harbinger", "claude"]
+++

# gg, weeks 17 to 19: a factory, and a gate in the woods

@tableofcontents

When the last post went up, Harbinger was a jam game I'd decided to keep, with a wagon standing in for its
gate. Three weeks later it has a title screen, four forests, a gate that builds itself and a boss, and most
of this post is pictures of those.

![a title screen reading Harbinger in gothic lettering, with Play, Talents, Settings and Quit buttons beside a bearded warlock holding a glowing staff in a pine forest](title.jpg)

_The title screen. The warlock is standing in whichever forest you played last._

@youtube{atq7oXOuAwk,Harbinger: a full run on Pinewood}

_A whole run on Pinewood, if you'd sooner watch than read._

The other thing that happened is that the desktop learned to get on with the engine by itself.

## The factory

Everything up to now was built with me at the keyboard, steering
[Claude Code](https://claude.com/claude-code) through one batch of work at a time. The factory is what
happens when I'm not there. It's a supervisor running as a service on the desktop that takes an
entry off a queue and walks it through a pipeline of Claude sessions with nobody watching.

An entry can be a line from the to-do list, a note I took while playing, or the next stage of one of the
plans. One session plans the change, a second checks the design, and the first comes back to build it.
The tests gate it, and then fresh sessions read the result cold: one the code, one the prose, and one
the interface if it touched any, by opening it and using it. Whatever they find goes back to the session
that built it. Once everything passes, the factory commits the item and takes the next one.

I steer it from a dashboard, where I can reorder the queue, answer the questions that have piled up, and
set how much of the machine and of the week's usage it's allowed. It freezes the moment I start the game,
hands the tree back when I ask for it, and never pushes anything.

For the first few days most of what the factory built was the factory. After that it got on with things I
actually wanted: shaders validated on the GPU, a GPU stall that reports which part of the frame it
happened in, a good slice of Harbinger's design, and the sound search below.

## Finding a sound by describing it

Harbinger needs a lot of sounds, and I own two libraries that are far too big to audition by hand.
Imphenzia's [Universal Sound FX](https://www.imphenzia.com/universal-sound-fx) is about ten thousand
files, and one part of this year's [Sonniss GDC bundle](https://sonniss.com/gameaudiogdc) adds a few
hundred long ones.

Building a sound pack now runs every file through Meta's Perception Encoder audio models and keeps the
embeddings beside the pack. A script searches them by description or by example, and writes a page where I
can listen to the shortlist and tick the takes I want. None of it ships. A game still plays a sound
document somebody wrote, and the search only decides what goes in it.

## Menus

![a new run sheet listing four stages, two difficulty settings, three classes and two lanterns in dark framed panels, with Back and Start buttons at the bottom right](run_sheet.jpg)

_Setting up a run. The crowns beside Talents are the kingdom's pay, and they buy things between runs._

A run is set up on one sheet now: the stage, the setting, the class, a lantern and a relic. The frames are
Poneti's [Gothic UI 2](https://poneti.itch.io/gothic-ui-2), the icons are from the same artist's 6000
Fantasy Icons, and the type is [Grenze Gotisch](https://github.com/Omnibus-Type/Grenze-Gotisch) and
[Texturina](https://github.com/Omnibus-Type/Texturina) from Omnibus-Type.

On the engine's side, the flat UI now draws framed panels and icons out of a theme file that sits beside
the game, and saving that file restyles a running session.

## Four forests

![four forest clearings in a grid: green pines, red and orange birches, crimson dead trees, and tall dark firs, each with a small figure and glowing purple crystals](stages.jpg)

_Pinewood, Birchmoor, Deadwood and Frostwood, each on a quiet afternoon._

A stage is a forest about 220 m across, with five or so glades joined by trails. The ground is generated,
and each run opens a different set of glades and trails. The rest are overgrown until you wither a way
through.

Pinewood is where you learn. The other three each make the nights harder in their own way: Birchmoor is a
mire that things climb out of, Deadwood gets lightning, and Frostwood has a blizzard under a sun that
never sets.

The washed-out colour is a look, which is a new kind of asset: a document listing passes to run over the
frame and a grading table to finish with. Harbinger's is a vignette, some grain and a muted palette, a bit
after [Don't Starve](https://en.wikipedia.org/wiki/Don%27t_Starve). The lighting underneath is the
engine's, untouched.

## Withering

![a warlock seen from the side in a pine forest, purple flecks drifting off his clothes, with a dark cracked patch of ground behind him](ichor.jpg)

_Carrying 42 ichor out of a possible 42, which is why he's shedding flecks._

Last time, the one real hole was that a game couldn't harvest what a terrain scatters, because scatter
isn't made of entities, and Harbinger had to grow its vegetation by hand. That's fixed in the engine. A
game can ask what's growing near a point and take one thing away, after which it's gone from the picture,
from collision and from every query, and a replay removes it at the same tick.

So everything that grows in a stage is ordinary scatter, and all of it can be withered. You carry the
ichor on you, it shows as a dark haze that thickens as you fill up, and what you can't hold stays on the
ground where it fell.

## Building

![a translucent purple tree-shaped totem standing on a glowing runic circle in front of a warlock, with a prompt offering to build a crystal totem for 55 ichor](build.jpg)

_About to spend 55 ichor on a crystal totem._

The build guide used to be the structure's own model with a glow on it. Now it's a facsimile in swirling
ichor over a runic circle, and it fills in while you hold the button.

Both are shaders that belong to the game. An entity can be drawn through a Slang module the game supplies,
and the engine brings the vertex stage, the lighting and the sorting against everything else that's
transparent. The gate's beam further down is the same mechanism on a few plain cylinders.

## The gate

A gate only stands on a ley anchor, a ring of old stones, and each stage has three. You pick one, pay for
it, and from then on everything in the forest knows where you are. The gate builds itself over five
nights, one piece at each dawn it survives to see.

![a stone gate shown in five stages by day and by night: a round dais, one pillar, a pillar with half an arch, a full arch with a keystone, and the arch crowned with purple crystals, its runes glowing at night](gate_stages.jpg)

_The five parts, by day and by night._

No pack I own has a gate in it, and nothing on this laptop can open a `.blend`. So the gate, the standing
stones, the altars and the lanterns all come out of a Python script: low-poly meshes with a painted atlas,
some weathering, and runes that are meant to look hacked in by hand. A small software renderer draws the
proof sheets, so a model can be judged before the engine ever loads it.

![rows of weathered standing stones carved with runes that glow purple at night, above a squat stone altar on a mossy plinth whose carved lines glow gold](stones.jpg)

_Anchor stones and an altar, off the same script._

A raised gate can be seen from a long way off. A storm turns over it, far above the trees, and a
beam comes down out of the eye.

![two views of a twisting purple beam rising from a ring of standing stones: from across a glade by day, and looking straight up into a spiral storm at night](beacon.jpg)

_From across the glade, and from underneath. The storm took a few goes._

## Night

![a figure with a sword fighting a wolf-like creature in heavy rain at night, lit purple by two glowing crystals on a totem, with red-eyed shapes further off](night.jpg)

_The second of the gate's five nights. The two crystals on the left are an upgraded totem._

Nights on a gate are foul on purpose: rain, wind, and a horde that comes from every side while the big
push builds up on one. You carry a lantern on your belt, and there are two to choose from.

![the same figure from behind at night, twice: lit all round by a ball-shaped lantern, and throwing a narrow pool of light ahead from a hooded one](lanterns.jpg)

_The round lantern lights everything near you. The beam lantern lights a long way ahead and nothing
behind._

The fifth night ends on a boss, and dawn waits until it's dead.

![a horned giant three times the height of the warlock facing it in a forest clearing](boss.jpg)

_Staged by daylight so there's something to see. It's the brute's model at three times the size until it
gets one of its own._

## The laptop, again

The last ten days of this were on the laptop, where Harbinger crawled on an Intel integrated GPU. Nearly
all of the frame was the lit shader's pixels, so the fixes were about pixels: a tier that shades an opaque
surface once for every four pixels, and under it a blockout tier that draws textures under a single sun
with no shadows, fog or clouds. Blockout is for blocking out gameplay, and a game's settings menu leaves
it out.

## Odds and ends

- Every game in the tree builds in the one build directory.
- A crash writes its stack into the log.
- A shipping build compiles the GPU debugging out entirely.
- The factory picks its visual tests from a coverage map, so a change only runs the cases whose code it
  touched.

## Where it stands

Harbinger runs from a title screen to a boss, and what's left on its list is mostly art. Husks are plain
shapes, the lantern trails behind you without swinging, the gate has no portal in it, and the flying
creature is still a sphere with two flapping boxes.

I'm heading back to the desktop, where the factory and the 3070 are. The traversal slice still hasn't
started.

## Credits

Everything that isn't engine is bought or borrowed:

- The buildings, props, trees, foliage and rocks are [Quaternius](https://quaternius.com/) kits: the
    Medieval Village and Stylized Nature MegaKits, bought as the paid source versions, plus the free
    Ultimate Stylized Nature set. All of it is released CC0, and he takes Patreon support.

- The characters are Quaternius's too: the Universal Animation Library, Universal Base Characters, the
    fantasy Modular Character Outfits and the Fantasy Props MegaKit, all CC0. The monsters are his Dungeon
    Monsters bestiary, whose licence covers using them in a game and not passing them on.

- The weapons are KayKit's Fantasy Weapons Bits by [Kay Lousberg](https://kaylousberg.com/), CC0.

- The interface frames and icons are [Poneti](https://poneti.itch.io/)'s Gothic UI 2 and 6000 Fantasy
    Icons, bought on itch.io.

- The ground materials are [Poly Haven](https://polyhaven.com/) textures, CC0.

- The sound effects are Imphenzia's Universal Sound FX, under a purchased licence, and the Sonniss GDC
    bundle, under its own.

- The type is Grenze Gotisch and Texturina by Omnibus-Type, and [Inter](https://rsms.me/inter/) by Rasmus
    Andersson, all under the SIL Open Font License.
