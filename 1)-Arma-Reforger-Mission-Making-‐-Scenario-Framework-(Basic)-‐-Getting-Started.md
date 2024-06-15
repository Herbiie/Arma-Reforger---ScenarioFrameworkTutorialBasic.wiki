Hello again!

Welcome to my second Arma Reforger mission making tutorial. My first can be found [here](https://github.com/Herbiie/ArmAReforgerMissionMakingGuide/wiki/1)--ArmA-Reforger-Mission-Making-%7C-Getting-Started), however making missions using the Scenario Framework is vastly different (and easier)- but if you want to see how to make missions from scratch have a look over there. I've reused some elements in this tutorial.

This tutorial is going to show you how to make a very basic mission in which players have a spawn point, are given a task to clear a town, and then must extract back to the start point whilst being pursued by an enemy QRF. It'll take you from having just installed the game wondering what happened to Eden (and by the end you may well be missing Eden), to having your excellent mission on the workshop for all and sundry to play.

I'll add the same qualifier as last time - I genuinely don't know what half of the [documentation](https://community.bistudio.com/wiki/Arma_Reforger:Scenario_Framework) means, so there may be things here that aren't required or are wrong - but all I know is that it does end up with a functioning mission with Tasks!

I'm also going to create a more advanced tutorial where players deploy from a base and have to complete several objectives before extracting back to base.

Massive amount of thanks to **Zeal, Dave_pilot, Naizarak, Cunnah**, **SneakyAzWhat** and **Ex0** for their help in the ArmA discord, **Useless Fodder** for his twitch stream showing the initial set up, and **Damodredd** for their support! Without all their help with the first tutorial I'd never have been able to work out this one.

# Why use this over Game Master?

Game Master is excellent - however creating missions via the workbench is much more powerful. You can create your own loadouts, your own factions - you can even make an entire new island just for your mission. You can add new vehicles (or modded vehicles) - basically anything. For something like a MilSim community, I could see them making a base mod which has their FOB for their current operation, and then they can create missions from that for each operation.

So, for basic mission making Game Master is great, but for somethign extra personal this is the way forward.

# Where to Make Missions
## Downloading the Workbench and creating a project
There is no in-game mission editor for ArmA Reforger like there is for ArmA 3. There's the Game Master mode, which is similar to Zeus game play, but the actual scenario editing software is in the ArmA Reforger Tools. Whilst this will be much harder to learn, it also removes all of the barriers that the mission editor had in ArmA 3, so the possibilities are genuinely endless, even if the way to get there is much harder.

To download the ArmA Reforger tools go to your Steam library and select the tick box "Tools" in the top left drop down menu:
![image](https://user-images.githubusercontent.com/12444116/169336203-9b907a6c-46c8-4f1f-af76-f2b27d0eeae4.png)

Once its downloaded and you open it up, you have to create a new project - this is essentially creating the mission folder that the ArmA Reforger Tools will save everything. For this tutorial I've called this "ScenarioFrameworkTutorialBasic" (you may want to call it My First Mission instead) and put it in a folder linked to this GitHub (the default should be fine). If, going forward, you have Mod Dependencies, you can add them here:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/c589ea57-ff15-4096-a5f8-bce83bd99afc)

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/97ba97c9-3e3b-4d15-a6c1-a4a451db5407)

Once you click 'Create' it'll open up your new project in the Workbench. The Workbench is used to create all of the mods for Arma Reforger, so it is very complex and we areonly going to use a small part of it.

## Creating a Whole New World
The first thing we will have to do is to create a folder for our 'world' to sit in. World is Reforger's name for islands (or maps) and missions alike - missions are simply 'sub-scenes' within the island world. You can also have sub-scenes of sub-scenes, so you can create your FOB as a subscene and publish that, then you can add your missions as a further sub-scene, reducing the amount that your players are having to download each operation.

Within the Resource Browser on the left select your project folder (in my case ScenarioFrameworkTutorialBasic) and then click on 'Create' at the bottom:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/c04342f7-d410-4280-bf80-651d2257eeca)

Select 'New Folder':

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/6bd736eb-55a7-4278-ac1e-9b7e9c14e249)

And call it 'Worlds':

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/6a915f00-aae3-4282-af00-27a257f507f6)

This is where we will save our mission.

Now on the Workbench click on 'World Editor' - this is our Eden-style mission editor, although its significantly less user friendly (still better than the bad old days of the 2D editor in my opinion):

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/776d905e-7edd-47ed-8f3e-c5521de8cb6e)

Once the editor is loaded up you will be presented the grey void as nothing is loaded. Click on the open icon in the top left to open up your island (I'm doing to be using Eden):

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/397085a9-b34d-420d-bc3d-1280cbf16ece)

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/f16c6000-a1f8-46ad-94fe-b4bd55ccfd9e)

If you just get an ocean don't worry - as Everon is an Island you've probably been dumped in the bottom left corner of the map, which is the ocean. You can move the camera using WASD and using scroll to adjust speed, or you can zoom to objects by opening up the 'default' layer, clicking on an object and pressing F.

Now we're going to create a new sub-scene of Eden. Click on the new icon in the top right corner of the screen:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/79e2a251-8a96-4031-85d0-bd6b83f159c1)

Then under world type, select 'Sub-scene (of current world)':

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/7b27ca1a-afb8-4dc0-87bd-f13dd5fc6980)

This is creating our mission sub-scene, where we will build all of our shenanigans. Save it by clicking on File>Save World As:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/eb0c6111-0328-4d7e-a239-35610af91e5c)

Give it a suitable name and save it in your Worlds folder:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/9c283388-1e5c-4cbc-bcad-69145c121dd2)

So far so good - and we're pretty much the same as the first tutorial.
