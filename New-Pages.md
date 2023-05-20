
You can create new pages on the navigation bar to implement new systems. This process includes several steps:
1. Add description file to the GameConstants directory (see Training.ts or CultivationManuals.ts for reference)
2. Add it to the GameContext/GameContent.ts
```
export type GameContent = {
  trainings: Activity[]; // List of available activities for training tab
  mining: Activity[]; // List of available activities for mining tab
  crafting: Activity[]; // List of available activities for crafting tab
  gathering: Activity[]; // List of activities for gathering tab
  cultivationRealms: CultivationRealm[]; // Player cultivation realms with all tribulations passed and stat modifiers
};

export const gameContent: GameContent = {
  trainings: Trainings,
  mining: Mining,
  crafting: Crafting,
  gathering: Gathering,
  cultivationRealms: CultivationRealms,
};
```
3. If you want the new page to be displayed on the navigation bar, add page name to the NavigationBarPages array in the GameConstants/GameContent.ts
```
export const NavigationBarPages = [
  "Training",
  "Manuals",
  "Breakthrough",
  "Mining",
  "Crafting",
  "Gathering",
];
```
4. Add actual page content in the Components/MainNavigationBar.tsx There is a generic version, called ActionsPage, that renders an array of activity cards (see Activities page in the wiki).
```
  {page === "Manuals" ? <ManualsPage /> : ""}
  {page === "Breakthrough" ? <RealmBreakthroughPage /> : ""}
  {page === "Mining" ? (
        <ActionsPage source={"mining"} Card={GatheringActivityCard} />
      ) : (
        ""
   )}
```
**You can use generic actions page, or write your own custom pages**


![image](https://github.com/SoulDancer27/cultivation-simulator/assets/34806883/be0e5781-fb8e-4881-825f-0a6dc4d93569)
