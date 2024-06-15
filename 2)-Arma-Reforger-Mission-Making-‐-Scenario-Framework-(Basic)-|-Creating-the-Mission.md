# Picking a location
Use the WASD keys to move the camera around and find a suitable place for your mission. I'm going to have players start at the nearby Industrial unit and clear the small hamlet by Periwinkle Pond:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/f630d620-4f63-405d-9bd3-012f70ca0825)

# Create a Start Position
Now we're going to decide where our players will spawn in. As we will be extracting here, we need to make it fairly obvious, so I am going to placed once of the pre-made compositions for conflict there - using these premade ones is easy, although they retain actions for conflict that will just do nothing (so you may have an option to request vehicle, for example, but nothing will happen if you use it).

## Create new Layer
First we need to keep things tidy so will be creating a new layer in the hierarchy by right clicking our world and select 'CreateLayer':

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/b896aaad-e493-4dd4-8111-fdc2b5a944e7)

I'm just going to call this layer 'start':

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/054f212e-1b68-4d0c-b472-93ddccb54d6d)

We now need to make this layer our 'active' layer whilst we working in it, so right click the new layer and select 'Set as Active':

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/8591e853-56c6-4072-bcc6-8399a8b04104)

## Make the Start Location
You still have the terrain 'slots' on the camera like in game master, so I'm going to use the small one by the industrial unit to create my start point.

At the bottom of the screen you have the 'Resource Browser' - this is where we find any prefabricated resoruces (or prefabs) to drag into the game:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/9dbcbf65-2bc7-424e-b3a3-21ca38abb73d)

In this case I'm going to go to ArmaReforger>Prefabs>Compositions>Slotted>SlotFlatSmall and select Antenna_S_US_01.et:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/da561f30-7a11-4220-b4de-22a196c78ddd)

Which I will drag onto the map on my small flat slot:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/094884cb-5c00-4e26-9855-059f6976878b)

This has now created a little tent with an antennae, for our start location (so players can find it more easily when they'r extracting to it):

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/5346cff8-04d7-4464-a44a-34f3f7f4d004)

We also need to add a spawn point, so our players can spawn in. Again in the Resource Browser go to ArmaReforger>Prefabs>MP>Spawning and find SpawnPoint_US.et:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/5bb7a572-9884-41c3-a76c-99619b6c7c07)

Drag this onto the map where you'd like your spawn point to be, in my case in the entrance to the tent:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/f5c3c100-f8d6-4110-9178-be3c8b2150f0)

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/6641520f-2207-43fe-9576-d57de88ae136)

Now if you were to click the preview icon (the green play button at the top) you'd be able to spawn in at our little base!

# The Scenario Framework
Now we're ready to make our first objective - but first I'll talk through the basic concept of the scenario framework.

There is a basic hierarchy of three components in the scenario framework - areas, layers, and slots.

## Areas
The best way I can describe areas is having them be a particular objective - in my example, the small hamlet. They're quite broad and can be activated/deactivated dynamically, so you could have a world filled with different areas each with tasks to be completed in them.

## Layers
Layers sit underneath Areas, and are best thought of as the tasks within an objective. So, in my example the area will be the small hamlet, and within that objective there will be a task to clear the hamlet, and another task to extract back to the start location. Each of thes tasks will be layers.

## Slots
Within layers are Slots - these actually spawn things like triggers, or AI, or markers.

There are a number of other things, such as logics, but for this tutorial we'll be making do with the basics of Area, Layer and Slot.

# Creating the Objective
So as I've said a couple of times my mission is going to be to clear the hamlet and then extract back to the start point. For this I'm going to need an area and two layers, with quite a few slots.

The first thing I'm going to do is create a new layer called 'Mission', just to keep things tidy:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/46a7b095-09ff-4368-8cd8-5252d59b4128)

And I'll set it as active.

## Create the Area
Within this layer I'm going to drop an area. These canbe found in the Resource Browser under ArmaReforger>Prefabs>ScenarioFramework>Components and are called Area.et:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/cb52b171-a542-4dcc-8b7e-6493f64af3bc)

Click and drag this anywhere on the map - although for sanity's sake I've put it near the objective:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/72610cc6-55c2-4004-81d6-4b5ae21f6fb0)

This is our area! You can do an awful lot with these, but for now I'll only mention the Activation Type. Under Object Properties click on SCR_ScenarioFrameworkArea:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/f8c8a3d0-1ac2-4664-ae12-43b2e1136c2b)

Now scroll down and find the Activation menu, and under that the Activation Type line:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/1938e9a7-dab9-4598-8e94-2e754d96f280)

The default is set to 'ON_INIT,' which means as soon as the mission starts the area is created. We're going to be using two different activation types, ON_INIT and ON_TRIGGER_ACTIVATION, which means that the area/layer/slot won't be activated until it is spawned in by a trigger.

For such a simple mission, we're not going to be messing around with the area, so just leave everything as the default setting, except for 'Faction Key' which will need setting to 'US':

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/1873fa8c-afd4-451b-83ee-8398909593f8)

## Create Clear Area Task
Now we need to create our first layer - we can do an empty layer or, we can add some present LayerTasks. In this case, we want LayerTaskClearArea.et, found in the same place as Area.et:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/2d280ad5-db87-41c4-bef5-bcb9e9ddfbba)

Click and drag this anywhere on the map, but again for sanity's sake near the hamlet. Once its been created, we need to make it a 'child' of Area1 in the Hierarchy. Do this by clicking and dragging the entitiy in the hierarchy screen onto Area1:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/4bd7db62-3f75-41b9-a9bd-c99be094a1f9)

So it looks like this:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/8de04015-a5ff-4175-bfcb-8db3e5bf470d)

Now we need to add our clear area task - and again there is a nice prefab to do this. In the resource browser go to ArmaReforger>Prefabs>ScenarioFramework>Compositions>LayerTasks and find TaskClearArea.et:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/f82a3bdb-fc94-46f0-af69-fe4a1b55d0c2)

Click and drag this onto the hamlet, and you will get a big purple sphere! This is the area that need to be cleared:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/f430b6a6-978e-43aa-81da-7dfc2365c1d1)

In the hierarchy, you'll see it has created two entities, TaskClearArea1 and SlotClearArea1 - TaskClearArea1 creates the task in the map screen, and SlotClearArea1 creates the trigger that checks to see if the area is clear. Drag TaskClearArea1 to make it a child of LayerTaskClearArea1:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/a0f88c9a-4e41-47ff-aae4-aaeddcb5aa1f)

First, we're going to set the task name and description. Click on TaskClearArea1 in the hierarchy:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/8ccd4887-5d7b-4cb5-8ee8-c9d0424576f1)

Then in Object Properties click on SCR_ScenarioFrameworkLayerTaskClearArea:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/0bce485a-099e-4f5c-9bce-5254e2b2ba77)

Scroll down until you find the Task menu, and fill out the Task Title and Task Description:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/d1acfe72-538a-4f97-9b74-229e6a0b54fa)

We can also change the size of the trigger area, by clicking on SlotClearArea1 in the hierarchy:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/271ba885-466a-4198-9fb9-25a952344b91)

Then under Object Properties SCR_ScenarioFrameworkSlotClearArea:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/b678d8ea-e183-48e5-a3af-e4f521147769)

Scrolling down to plug ins and changing the Area Radius under SCR_ScenarioFrameworkPluginTrigger:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/93d4e4de-5227-49a0-867d-f36f05487b29)

I'll also point out the Debug menu here, which has two option, 'Show Debug Shapes During Runtime' and 'Show Debug Shapes in Workbench':

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/4e2c1d47-63d2-4d5c-b002-f6003ea11108)

If show shapes during runtime is ticked, players will be able to see the big purple sphere when they're playing. If show shaped in workbench is ticked, then you will be able to see the big purple sphere in the workbench whilst editting the mission, but it won't be there when players are actually playing.

So, now we have a trigger that will activate when the player is in the hamlet and there are no USSR troops there either.

## Creating AI
We need someone to fight!

There is a type of slot called SlotAI that spawns an AI group. Go to the resource browser, ArmaFreorger>Prefabs>ScenarioFramework>Components and find SlotAI.et:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/dd88ea91-6bba-41c1-aa42-3d1d5021830c)

Click and drag this entity onto the map where you want your AI to spawn:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/7e64ab2b-4d9b-4529-be60-fb8fb12f322f)

And again make this a child of LayerTaskClearArea1 by dragging it on the hierarchy tab:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/3acd8d13-2cde-4e57-a504-adb139456913)

Once its selected, go to Object Properties and click on SCR_ScenarioFrameworkSlotAI:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/8a6e4a17-645e-4f59-b771-a24c25f5b7a4)

And scroll down to the asset menu, where we will tell Reforger what AI group we want to spawn. Click on the two dots next to Object to Spawn:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/c7474319-38b4-4065-9ba0-272315514a69)

In the menu that pops up, navigate to ArmaReforger>Prefabs>Groups>OPFOR and select Group_USSR_RifleSquad.et:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/084288ef-c1cb-40cd-9420-e0ed972764f2)

Click OK, and this slot will now spawn a USSR Rifle Squad! But what if I'm playing on my own? Or with lots of people? What can I do?

Have no fear! The Scenario Framework has a nifty built in balance system. Still on SlotAI1, scroll down until you find the Balance menu:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/c845319b-411f-49eb-88d2-c89b05e9800e)

If you check the Balance on Players Count box, the Scenario Framework will see how many players are connected when the slot is initialised, and scale the number of AI it spawns accordingly. You can also set a mininum number of AI to spawn by Min Units in Group.

This comes into play when the slot is initialised - so, for this mission it spawns the AI as soon as the game starts, and therefore if one player joined and spawned, then ten more joined, it would have spawned the AI believing that there is only one player to balance against. The simplest way to get around this is to have a 'Move to area' task at the start that then spawns the actual task, so the AI will spawn once you reach the general area of the mission. I'll be going into how to make tasks when spawn another is completed when I go through the exfil task.

For now, though, this is a basic tutorial and so I've ticked the Balance on Players Count box and set the minimum units to 2:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/febc2f1e-4de6-4896-9416-004b61164087)

This AI will automatically spawn a Defend waypoint on itself, but to give us a bit more control we're going to create our own Defend waypoint and assign the squad to it.

In the Resource Browser, go to ArmaReforger>Prefabs>ScenarioFrameworks>Components again and find SlotWaypoint.et:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/4fd44071-e6f9-412b-b1dd-9d6e39e2c748)

Drag this onto the map where you want the AI to defend, and make it a child of LayerTaskClearArea1 again:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/1f3b3035-8979-44b0-acbd-4f91865af6a3)

Under Object Properties select SCR_ScenarioFrameworkSlotWaypoint:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/14aede63-7999-4698-b5d5-9e45c2cd8850)

Scroll down again and you'll have a Waypoint Menu which just has one line saying Waypoint and a button that says set class. Click on set class:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/49b3dd62-bcf6-4d80-b0db-e904959cbcb5)

From the list select SCR_ScenarioFrameworkWaypointDefend:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/2925b30c-fff6-4762-9105-cc0969dde68b)

This will change the entity on the map to a Defend Waypoint and will give you a blue circle to show the completion radius - which for a defend waypoint is the area to be defended. You can change this radius by changing the value next to 'Completion Radius' in the Waypoint menu:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/98c61279-0e23-4139-8ff4-d58c2e929863)

Now we need to tell our AI to use that waypoint. Click back on SlotAI1 on the hierarchy:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/2b8e399a-9aed-49e6-94de-c947f7e5e854)

And under Object Properties select SCR_ScenarioFrameworkSlotAI:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/632bee2b-17c4-44a6-8c6f-9bc7712ace7f)

Scroll down and find that Waypoints menu, then click where it says set class next to Waypoint set:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/5bc0a05b-76c7-4995-9851-737244afae93)

This will add a new line called Layer Name. This is a bit confusing, as we need to put the name of the slot in here - not the name of the layer!

Click on the little + icon next to Layer Name:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/9c2e807d-530a-4bdf-9588-13ec47e83688)

Then in the new line, type in the name of the waypoint slot - in this case, SlotWaypoint1:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/3f5b48ff-2e7b-4780-8439-7c39ef090fe2)

We now have an AI squad defending the hamlet!
