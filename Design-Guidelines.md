Note that this is subject to constant change, it is very hard to state why something works or why something doesn't work, so some things in here may be not fully completed. If you disagree with something or want to bring it up to further discussion, feel free to bring it up on discord. Every PR will be looked at on a case-by-case basis and **these are not rules or requirements, simply guidelines**.

Proposed changes may be provided for some options, however alternatives are available and discussion about them is always open in either discord for ideation and github discussions for full-scale design documents. Changes that are close to the proposed changes are likely to be accepted and prioritised as PRs.

# What is the game?

SS13 is not a typical game where players are given a goal to complete and must work towards it, the only objective specified is to survive with players making their own goals throughout a round.
SS13 functions more like a story engine rather than a game, making interesting events through the interactions between players and mechanics.

There should be a main storyline, the actions and decisions of players should influence this story and the storyline should influence the players.

# Project Overview

As a whole, feature design should encourage roleplay and create interesting stories as oppossed to a competetively viable environment where skill is more important than character.

1. Job roles should never encourage staying in a single room for extended periods of time. Any job should have the need to leave their department every once in a while.
	- In order to create engaging and meaningful interactions a few things generally help:
		- Variety (Requiring the same thing constantly can become tedious)
		- A reasonable level of demand (Botany unstable mutagen was so high that chemists would have to be making it constantly)
		- Taking a long time to get something you need often promotes people to just do it themselves, anything that takes a long time may work better as an upgrade/higher level with a basic resource allowing functionality but at a less effective rate.

2. Threats and antagonists should take a significant amount of time and effort to deal with. On the flip side, threats and antagonists should have a hard time dealing with the people trying to stop them. Anything that results in instant wins in combat should be heavilly discouraged, escaping should be an effective strategy in most situations. Both antagonists and security should have a hard time dealing with each other and one side should not be significantly more powerful than the other (Maintain the balance).

*One potential idea for this is having shooting/combat apply a slow down to the player performing it. This allows people to escape from disabler beams or be more able to exit combat if they are wounded. The main problems with this right now are the powerful weapons on each side, security's stun weapons are extremely powerful, disablers and stun batons can apprehend a target almost immediately and once they are apprehended, the game is basically over for them. The player's solution to this is to either use meta strategies to take out all of security (which is often unfun) or be more stealthy resulting in the station being unaware that threats are present.*

3. The station should be aware that a threat exists, but should have to work in order to uncover what/who that threat is related to.

4. The goals of the players should always be one that encourages the things stated above and below. Player goals should never be narrow and have a single path to completion, resulting in meta strategies. Instead they should be obscure or subject to change as things happen.

*The current traitor kill objectives are very bad. They give no room for roleplay and have a super strict success condition. Make sure the person is dead at the end of the round. This encourages meta strategies which are often more boring for both players, as well as limiting the amount of roleplay that can be done since it is impossible to talk your way out of someone killing you.*

5. Features that are strictly references to other games are disliked. Taking inspiration from other sources is fine, but there should be some work to make it fit within the SS13 universe and gameplay style.

# Content Things

6. Content that may widely be considered offensive to a reasonable person is not allowed.

7. Any content added to the repository must follow the discord and game-server rules. The rules should be applied more strictly to the repo, and anything that could be considered to be in a 'grey area' should not be allowed (Names that would be fine if someone called themselves it, but are likely to cause accidental rule violations in certain circumstances should not be default names).

# Accessability

8. Controls should be well communicated and easy for new players to understand.

9. Game mechanics should be able to be figured out in game, either through experimentation or communication (Using the wiki books doesn't count). You should be able to figure out the basics of a job/mechanic in game, and be able to figure out any advanced concepts/interactions via experimentaion.

# Theme Related Stuff

- Occult related features should tie in with the current state of magic/cult and not introduce an entirely new and opposing lore elements.
- Advanced AI are still an experimental technology and are difficult to control.
- Long range teleportation is still an experimental technology that Nanotrasen is trying to focus on
- Shuttles/Ships can move between galaxies at a relatively high speed, but long-distance travel is still quite slow (leading to the reason why the sector SS13 is located in is so isolated)
- Nanotrasen should primarily utilise energy weapons.
- Syndicate factions should only use ballistic weapons and doesn't manufactor energy weapons.

Players should be encouraged to build up stories for their characters, or be provided with some context about their situation in order to allow for roleplaying that situation (Traitors could be provided with a reason for their employment with the syndicate for example).

# Mechanics

## Combat

- Character should be important, player skill should not result in huge power inbalances that can turn the tide of some combat. (An unarmed, high skilled assistant should have trouble defeating a more heavilly armed antagonist played by a lower skilled player).

*Previously, we have attempted to make combat strictly deterministic, removing all random elements from it. This worked since the previous random mechanics didn't reduce the inbalance of player skill, but the inbalance of character weaponry.
Take old disarming for example. Previously, this mechanic could allow anyone to get lucky and randomly steal the weapon of an opponent. This allowed unarmed players to have a fighting chance against significantly stronger opponents in game. This mechanic did reduce the dependance on player skill, but also reduced the dependence on character skill resulting in combat being almost entirely on luck rather than character.
An example of mechanics that could be effective would be randomised damage ranges for components influenced by a character's skill value. A system like this would put emphasis on character skill as well as the strength of items the character is holding while slightly reducing the overall impact of pure player skill.
There are other ways to approach this problem, having higher combat skills could make attacking easier (directional based attacks) meaning that as your character becomes more skilled, player skill is less necessary and combat is easier.*

- Interesting story-building events / roleplay mechanics should be encouraged over raw combat. Tactics involving talking, blackmailing or building interesting characters and events should be more effective than tackling a problem with pure firepower.

*Tactics involving talking and creating interesting events should be more effective than murderboning (Going on a killing spree against security or anyone who opposses you).
Security should never be fully defeated in a round based on covert antagonists. In a traitor or changeling gamemode, killing every single member of security should be basically impossible.
On the flip side of this, civillians should be weak against antagonists and be able to be caught in situations where fighting back is futile.*

# Department Overview

- Job roles should have a combination of basic and advanced mechanics. These basic mechanics should be the core of the job, with the more advanced mechanics existing as an optional addition for players who already know the job well and wish to experiment. Basic parts of the job should be self-explanatory and able to be figured out entirely using in-game means, whereas advanced mechanics should focus more on experimentation and discovery.

## Command

Command should be effective at giving out direct orders and managing their subordinates. Their gameplay should focus on managing the people under them rather than doing tasks themselves.
If subordinates are not working / ignoring orders, then they should have the capability to fire them from the department.

We should move away from the idea that command jobs are just a regular person at that job, but more effective.

## Science

Responsible for researching the unknown and unlocking better technology for the station. They unlock the upgrades that push the station into the late-game.

Currently science is a set of non-interconnected mechanics which mostly require a single person working on them for a long time with no outside interaction. Many of these features are detrimental to the game (Toxin bombs, xenobiology powergaming). 

**Proposed Changes:**
A large scale rework is required in my opinion, see [[Anomaly Science Design Document]] for the current proposed rework.

### Exploration

See [Off-Station to Station relationship](https://github.com/BeeStation/BeeStation-Hornet/wiki/Design-Guidelines#off-station-to-station-relationship)

## Engineering

Responsible for providing power to the station, managing that power network's supply/demand and fixing any damage to the station.

- Should focus on facilitating the better technology for the station.
- Power should be a resource that the station has to manage. Higher tier machines should use more power and require genuine reasons to upgrade the power grid.

## Service

**Note that I'm not really sure what position service should be in, as they exist mostly as flavour roles.**

Server are basically the roleplay department, which makes it incredibly hard to mechanically encourage roleplay and interaction.

### Botany

As mentioned before, the reliance on chemists for a constant high supply of unstable mutagen created a weak and frustrating interaction rather than one that required meaningful interaction. A better solution would be to have botanists require a variety of chemicals in order to mutate plants, with the chemicals getting more complex for higher tier/better mutations. Some of these chemicals could require chemicals only obtainable from botany, which could also be used for better medicine and general purpose chems, creating a mutually beneficial relationship.

## Cargo

Responsible for managing the station's internal resource network, importing materials into that network and exporting products out from it.

- Other departments should be interacting with cargo for supplies in some capacity.
- There should be thought behind ordering supplies from cargo, rather than having a task that needs to be completed at the start of the round (get mats becoming choose between which weapons you wish to order for the armoury as an example)
- Materials should feel valuable and the player should feel like they are consuming materials. (Right now materials go into the ore silo and get converted into some magic state where anyone can use it without feeling like they are consuming any materials)

### Mining

See [Off-Station to Station relationship](https://github.com/BeeStation/BeeStation-Hornet/wiki/Design-Guidelines#off-station-to-station-relationship)

### Economy

- Regular player's money should be able to purchase items reasonably.
- Department money should also be able to purchase items reasonably.

**Proposed Changes**: 
- 2 currency system, 1 for departmental budgets and 1 for players
- Cargo allows for the purchase of department resources.
- A merchant system allows players to purchase things (Shuttles, personal items, unique gear/equipment etc.) with their obtained credits.

## Medical

Responsible for healing injured players as well as research into biological based enhancements and technologies.

- Players should be encouraged/forced to seek medical treatment rather than do everything themselves for many situations.
- Combat should be punishing for players, but not outright impossible for players that should engage in combat.

## Security

### Security Personnel

- Security should never be fully wiped out by antagonists entirely
- Security should never be able to fully defeat the antagonists in their entirity

Security vs Antagonist dynamic should be a long term, difficult battle where both teams struggly to properly fight the other side.

- At the same time, security should be relatively effective enough to be able to overcome basic/unarmed opponents.

### Detective

(Security, detective and antagonists exist in a triad, and should be considered as one)

- The detective should be able to work to uncover information but should never be given the information to instantly solve a case in one go.
- Continued work should narrow down the space of possible targets.
- The ability to tamper with evidence should be known to antagonists who may cover their tracks or create distractions.
- Antagonists should have a hard time/be unable to fully remove all evidence from a crime scene. There should always be a way to eventually get to them with enough effort/work. (Slow down the innevitable)

**Proposed Changes**
- Remove fingerprints being accessible on the security console by default. Require a fingerprint sample to be collected from suspects.
- Other ways to gather non-conclusive evidence (Airlock access logs, other machines having logs which can paint a picture of what might have happened (Potentially: Hacking could be easy, but covering your traces from hacking is difficult)).

## Antagonists

(Security, detective and antagonists exist in a triad, and should be considered as one)

- Antagonists exist to drive interactions and create interesting stories within a round. Antagonists should be given objectives that promote this as oppossed to objectives which encourage isolation.
- Antagonists should typically be a persistent threat and be difficult to quickly defeat and deal with.

# Off-Station to Station Relationship

Todo

# Specific Features

## Species

Additional species that are human/animal hybrids will be rejected.
Additional species should offer a unique enough gameplay experience when compared to a human character.
Species changes may be rejected for any reason, especially when they apply to moth/felinid.
Due to the nature of species changes, they must be approved by a maintainer (It is very difficult to remove a species that may be negative for the game once there are existing characters revolving around that species).

## Greentext

It is important to understand that removing greentext will not remove goal-hunting behaviour from players. Even without a reward for completing their objectives, win-driven players are given a goal then they will work towards it and attempt to complete it. The ideal solution to goalhunting would be to make the player goals align with the goals that we want them to have. This intrinsicly requires rethinking how objectives work in order to be more open in order to allow for engaging RP methods to be effective at completing them.
Removing greentext may be a part of some reworks (See objectiveless [[Changelings]] proposal), however will not alone solve any problems.