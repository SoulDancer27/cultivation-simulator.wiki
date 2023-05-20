# Activities
Activity is an abstract object, that can represent a lot of actions, player can do in game. You can see type definition in GameConstants/Activity.d.ts.
The main concept that determines activity is this:
* requires active focus, character can only do 1 activity at a time
* takes time to complete
* might reward player stats, skills and items
* might cost player stats, skills and items

## Basic cards
The Components folder provides basic cards of several types to display activities
1. Generic activity card
Provides basic information necessary. Can be used for any activity. Provides activity name, followed by stat reward, skill reward and items reward. The price is displayed on the right (if any). Also shows times completed counter and the progress bar at the bottom.

![image](https://github.com/SoulDancer27/cultivation-simulator/assets/34806883/80471f77-de45-473d-9e71-3db8d79e3ef5)
![image](https://github.com/SoulDancer27/cultivation-simulator/assets/34806883/d5dced48-eec1-49f8-b09a-c1f4d52605f4)

2. Mining/Gathering type activity card.
Can be used for activities that yield items or materials. Displays item image in the top right corner.

![image](https://github.com/SoulDancer27/cultivation-simulator/assets/34806883/828120f3-ba4a-493c-b71c-08347ceaf802)

3. Crafting type activity card.
Can be used for activities that take one or more items and produce one or more items as a result. For activities like crafting, alchemy and so on.

![image](https://github.com/SoulDancer27/cultivation-simulator/assets/34806883/0612f661-a4cf-44e3-bcdf-339f040841cf)

