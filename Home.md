#MultiWorld WIKI
[![Poggit-CI](https://poggit.pmmp.io/ci.badge/CzechPMDevs/MultiWorld/MultiWorld)](https://poggit.pmmp.io/ci/CzechPMDevs/MultiWorld/MultiWorld)

_- MultiWorld plugin is inspired by MultiWorld plugin for Bukkit by @ferrybig_

## Commands
---
### Default Commands:

| Command | Description | Usage | Permission | Aliases |
| ------- | ----------- | ------| ---------- | ------- |
| /mw help | Displays list of commands | /mw help (1 - 4) | mw.cmd.help | ? |
| /mw new | Create new world | /mw new [name] [generator] [seed] | mw.cmd.new | add, create |
| /mw delete | Delete level | /mw delete [name] | mw.cmd.delete | remove, rm, del |
| /mw rename | Rename level | /mw rename [oldname] [newname] | mw.cmd.rename | rnm |
| /mw load | Load world | /mw load [level] | mw.cmd.load | ld |
| /mw unload | Unload world | /mw unload [level] | mw.cmd.unload | unld |
| /mw tp | Teleport to world | /mw tp [level] | mw.cmd.tp | teleport |
| /mw list | Displays list of worlds | /wm list [all / loaded] | mw.cmd.list | ls |


### Advanced Commands:

| Command | Description | Usage | Permission | Aliases |
| ------- | ----------- | ------| ---------- | ------- |
| /mw setdefault | Set default level | /mw setdefault | mw.cmd.setdefault | - |
| /mw setspawn | Set world spawn | /mw setspawn | mw.cmd.setspawn | setworldspawn |
| /mw sethub | Set server lobby | /mw sethb | mw.cmd.sethub | setlobby |
| /mw addguard | Guard level | /mw [level] | mw.cmd.addguard | - |
| /mw addcrea | Add level to creative level list | /mw addcrea [level] | mw.cmd.addcrea | - |
| /mw info | Info about level | /mw info (level) | mw.cmd.info | - |
| /mw genlist | Displays generator list | /mw genlist | mw.cmd.genlist | generatorlist |


---

## For developers

---

_Get Manager file:_

    $manager = MultiWorld::getManager();


__Manager functions:__

---

_1) Creating level:_

    $manager->create(Player $player, string $name, string $generator, int $seed);

_2) Load and unload level:_

_load:_

    $manager->load(string $name);

_unload:_

	$manager->unload(string $name);

_3) Removing level:_

    $manager->delete(Level $level, Player $player);

_And more..._