This is a list of all the breaking changes for which you might encounter issues when porting from /TG/ to bee. Whenever doing a port, you should check through this list as a checklist.
Please ping the Head Developer or a maintainer on discord when making changes that may create breaking changes for ports.

**This list does not include changes that should be obvious, such as signals being split across multiple files. This is a list of things that will compile and might work but are wrong.**

## Atoms

- We do not perform z checks by comparing z values of atoms, instead we use get_virtual_z_level(). Virtual z-levels return numbers outside of what byond z-levels can exist in, so be careful not to set the actual z value of the atom to a virtual z. These are strictly for comparisons.

## Shuttles

- Shuttles have dynamic_id which when set to true will mean multiple of the same shuttle can be loaded at once.
- Shuttle console has been entirely replaced with supercruise mechanics. Anything involving shuttles should be throughouly tested by flying to an orbital location, checking generation, checking custom docking, checking manual docking ports (we should really unit test this!).
