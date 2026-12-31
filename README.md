# R.U.S.E. Flood

A fan-made mod for the Steam version of R.U.S.E. It adds game modes where the Flood rises
between the players and swarms everyone, two new nations and a map:

- **Flood PvE:** every player and AI is on one team against the Flood. Kill the final boss and
  everything it leaves behind to win. There is no time limit.
- **Flood PvP:** you fight each other as usual while the Flood attacks everyone.
- **Frontier** and **Vesper:** two new nations in the nation list, for every war mode.
- **Flood Zone:** a map for up to 4 players.

## Install

1. Download `RuseFlood-Launcher.exe` from the [latest release](https://github.com/ponmixx/RuseFlood/releases/latest).
2. Close R.U.S.E. and open the launcher. It finds the game and installs the mod.
3. Click **Play**, then set **War mode** to **Flood PvE** or **Flood PvP** in Battles or a private match.

The launcher updates itself and the game when you open it, and **Play** stays locked until that is done (from 0.9.0 on; older
launchers show an **Update now** button). Start the game from the launcher, because Steam starts whatever version is
installed. Everyone in an online match needs the same version. **Uninstall** restores the original game files.

The Halo paint is optional: untick it in the launcher and click **Apply**. Nations, units and buildings always keep
their normal R.U.S.E. names.

## The Flood

It rises from one supply depot per player (AI included), picked so everyone is about the same distance
away, and every player gets the same number of squads. It starts with small, weak forms and adds new ones
as the match goes on:

| Time | New form |
| --- | --- |
| 6:00 | Infection Forms: small, fast and weak |
| 8:00 | Runners: very fast, but die easily. From here on the Flood can infect towns |
| 10:00 | Carrier Forms burst into more Flood, Tank Forms soak up fire |
| 12:00 | Vehicle Infectors: crawl up to a tank or gun and take it over |
| 13:00 | Spitters: hang back and shoot |
| 15:00 | Air Infectors: take planes that fly past them |
| 16:00 | Bursters: blow up on contact or when shot, and infect everyone nearby |
| 18:00 | Hatchers: keep making small Flood until you kill them |
| 20:00 | Juggernauts: one per player, then another every 3 minutes |
| 60:00 | The Hive Titan, the final boss. It gets back up until you have brought it down 12 times. The cloud around it turns your units into Flood; a red circle shows how far it reaches. Every third time it digs itself in and comes up somewhere else 20 seconds later |

Ground units that get infected rise again on the Flood's side. Tanks come back as themselves, guns included.

It also has a few ways to surprise you:

- **Towns:** it takes the Mayor's House of a town, overgrows the streets and houses, and makes squads there. Take the
  house back with infantry and you get $2,000, and the fire goes through the streets until the town is clean.
- **Hives:** a hive takes root on every building the Flood captures. It spreads after 15 seconds, is fully grown after
  45, and slams the ground around it. One slam in ten is a toxic cloud with spore pods instead. Take the building back
  with infantry and your soldiers burn the hive off.
- **Breakouts:** from 11:30 on it goes quiet every few minutes, then rushes your weakest side. Guess where.
- **Nests:** from 13:30 on they open at supply depots outside your lines and make more Flood until you destroy them.
- **Berserk:** from 10:00 on hundreds of squads can pour out of the ground, at most once every 10 minutes. When, where
  and how many is random every match. After 40:00 there is a 50% chance of it every 5 minutes.
- **Vines:** the Flood infects the map. Vines creep after the swarm and end where its squads died. They are only looks
  and don't hurt or block anything.

The Flood grows stronger every 10 minutes, five times until the Hive Titan rises: more squads, and tougher ones. With more
players the swarm is also a little faster and tougher between 10:00 and 20:00.

**The end:** when the Hive Titan is dead the swarm falls, but the Flood is not beaten. What is left of it hides at supply depots far from
your units. Bring a unit within 1,800 metres of one, or a plane within 3,000, and it shows itself, with an orange ring on the
map. Every hideout still standing after 5 minutes turns into a nest, and the Flood goes berserk there. The Flood is dead when all
of them are gone.

**Your trenches:** every turret you build is linked to the ones next to it by a trench, up to about 2 kilometres away. A row of
turrets gets one long trench line, and a turret in the middle of others is a hub with up to six trenches. It is dug slowly, from both
ends to the middle. Between turrets that stand close together the trench runs in a curve in front of them, because there is no room
for troops in between. A turret built on a trench becomes a part of it. When it is done, infantry that stops next to it climbs in and
fires over the sandbags, one squad for every 100 metres. In there it takes less than half the damage, and the Flood needs twice as
long to infect it. Give a squad an order and it leaves, and stays out until it has been farther away and comes back. Squads hidden in
a forest stay hidden and don't climb in. Trenches don't go through your bases or cross each other.

**Turrets don't stop the Flood.** Squads on foot run past them to your troops and buildings. If enough of them get stuck between turrets that
stand close together, one turret falls. So do your last turrets when you have nothing else left. Turrets thin the Flood out, but only
troops hold the line.

**Your headquarters:** breakouts and berserk crowds can't claim anything around your main headquarters, as far as the
second closest supply depot, and no nest opens at the three closest ones. Normal squads that walk there still can claim
buildings, so guard it.

**Your bombers:** bombers and fighter-bombers that circle attack Flood crowds they can see near them on their own. Send
them up once; your own orders always come first.

The infected bodies show when Italy, Germany or the USA is in the match.

## Fortified cities

Take the Mayor's House of a town, keep at least one squad or vehicle in the town, and your troops fortify it:

| Held for | What stands | Damage your troops take inside |
| --- | --- | --- |
| 1 minute | Barricades and low walls | 85% |
| 3 minutes | High stone walls with gates | 70% |
| 6 minutes | Half of the towers | 60% |
| 10 minutes | All towers | 50% |

On Strategists, the map for 8 players, the wall goes around the whole town and follows its outer houses, with a gate where a road goes
through. A bigger town gets a longer wall and more towers, 12 to 16. On other maps it is a ring with 8 towers around the middle of the town.

The Flood also infects troops inside the walls more slowly, needs a few seconds to get over them, and has to hold the town longer
before it is infected. The towers fire at Flood within 600 metres, and at your rivals in PvP, as long as there are troops in the
town. Without troops the walls stay, but nobody mans the towers. When the Flood takes the town, everything is wrecked and
overgrown. Take it back, stay there, and it goes up again twice as fast. Your own troops can walk through the walls.

## Towns and money

- **Mayor's Houses:** every town with a name has one, and at first it belongs to nobody. Infantry that stays
  near it for 5 seconds takes it, as long as no Flood and no enemy infantry is there. It pays you $7 a minute
  for as long as you hold it, and nothing can destroy it.
- **Administration buildings** pay their owner in full in team games. The pay stays the same for the whole match.

## If somebody crashes online

The game lets nobody back into a running match, but you can carry on with a new one. Somebody who was still in the match
leaves it but keeps the game open, and then the same people start the same map, war mode and time limit again. Everybody
gets the worth of their army and buildings back in money, has 8 calm minutes to build, and then the clock jumps to where it
was. Units, positions and research don't come back.

## If your screens show different matches

Online, every PC works out the whole match by itself, so a match can split: you see the Flood in one place and your friend
sees it somewhere else. From 0.9.6 on the PCs compare their match every 15 seconds and tell you on the screen with whom you
are out of sync, since when, and what is different. To carry on, everybody leaves the match (the game calls it
surrendering), keeps the game open and starts the same map, war mode and time limit with the same players again. That works
from 10:00 on. A picture of the message helps to find the reason.

## Frontier and Vesper

Two separate nations, each with its own headquarters, buildings, defenses, vehicles, planes and infantry.

- **Frontier** is the armored, military side: wheels, tracks and concrete.
- **Vesper** is the alien side: hovering hulls, legs and horns. It fires plasma.

Both have every kind of building the other nations have, prototype and forward bases included, and about as many units
in each. They have no paratroopers and no towed guns. Clicking a building opens its build tab, and every unit and
building has its own picture there.

Pick them in the lobby like any other nation, for yourself or for a computer player, in every war mode. If you join
somebody else's lobby, pick them again each time. Ranked and quick matches don't have them.

Their units are as strong as the normal units they were built from. Only Frontier's Rail Gun is a weapon no
other nation has: it outranges every tank gun and goes through all armor, but fires only every 9 seconds.

## VR mode

Pick **VR mode** in the launcher to stand at the war-room table with your headset and controllers. It works in
the Flood modes and the rest of the game.

1. Close the game and pick **VR mode**.
2. Connect the headset and start SteamVR.
3. Click **Play in VR**. **VR controls** lists every button.

**Use Flat mode for online matches.** VR mode changes the game while it runs, and Steam lists R.U.S.E. with Valve
Anti-Cheat. Playing online in VR is untested, and nobody can promise it won't get an account banned. Flat mode takes
the VR file out of the game folder completely.

- The picture is as sharp as the game's own resolution, so set it to your monitor's highest one.
- The build menu on your hand needs a 16:9 resolution (1920x1080, 2560x1440, 3840x2160). Otherwise use the same
  menu on the big panel.
- VR mode is new and has had little play in real headsets so far. It uses OpenVR by Valve; the licence is installed with it.

## Good to know

- Players start with $2000 in Flood matches and in matches with Frontier or Vesper.
- The lobby's score limit does not count in PvE: the match ends when the Flood is dead, or all of you are.
- **No Limit** as the time limit gives the full match: the Flood arrives at 6:00, flows steadily by 15:00,
  overwhelms at 20:00, and the Hive Titan rises at 60:00. With a limit it rises after three quarters of it: at 45:00 with
  60 minutes, at 30:00 with 40. In PvE that is all the limit does: no clock ends the match.
- Much of this is new. Version 0.9.6 has only been played in practice matches so far, not online. In 0.9.5 some
  online matches split, and we don't know yet why. Carrying on after a crash
  with several real PCs and loading a saved game after restarting R.U.S.E. are untested too (loading during a match works).
- Installing needs about 4 GB of free memory for a few seconds.
- Uninstall before playing online with people who don't have the mod.

This is an unofficial fan project. It is not connected to or endorsed by the makers of R.U.S.E. or Halo.
