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


