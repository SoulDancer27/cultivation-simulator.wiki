# Player Skills and Stats
Character can have an unlimited amount of stats and skills, that have influence on the game.

## Adding new skills and stats
1. Add skill or stats to the player object GameConstants/Player.ts

```
export type PlayerBaseStats = {
  health: number;
  attack: number;
  healthRegen: number;
  defence: number;
  insight: number; // multiplier for cultivation manuals experience gain
};

export type PlayerSkills = {
  training: number;
  mining: number;
  crafting: number;
};

export const baseStats: PlayerBaseStats = {
  attack: 1,
  health: 10,
  healthRegen: 0.5,
  defence: 0,
  insight: 1,
};

export const playerSkills: PlayerSkills = {
  training: 0,
  mining: 0,
  crafting: 0,
};
```

2. Optional. If you want to have custom name displayed for your skill, you can also add it in the GameEngine/Player/PlayerStatsDictionary.ts But that is unnecessary, the default value is variable name

3. Optional. If you want the skill to be displayed on the top left panel, you need to add it in Components/LeftSideBar.tsx. The stat/skill is automatically displayed on the Stats/Skills panels of the player stats.

![image](https://github.com/SoulDancer27/cultivation-simulator/assets/34806883/11acb0a2-d4d9-429a-8227-c8789d974202)

**Now you can use the new stat, skill in creating activities, crafting items, cultivation manuals and all of the existing game mechanics.**

For examples see corresponding pages.
