Hello again!

Welcome to my second Arma Reforger mission making tutorial. My first can be found [here](https://github.com/Herbiie/ArmAReforgerMissionMakingGuide/wiki), however making missions using the Scenario Framework is vastly different (and easier)- but if you want to see how to make missions from scratch have a look over there. I've reused some elements in this tutorial.

This tutorial is going to show you how to make a very basic mission in which players have a spawn point, are given a task to clear a town, and then must extract back to the start point whilst being pursued by an enemy QRF. It'll take you from having just installed the game wondering what happened to Eden (and by the end you may well be missing Eden), to having your excellent mission on the workshop for all and sundry to play.

I'll add the same qualifier as last time - I genuinely don't know what half of the [documentation](https://community.bistudio.com/wiki/Arma_Reforger:Scenario_Framework) means, so there may be things here that aren't required or are wrong - but all I know is that it does end up with a functioning mission with Tasks!

I'm also going to create a more advanced tutorial where players deploy from a base and have to complete several objectives before extracting back to base.

Massive amount of thanks to **Zeal, Biscuits, Dave_pilot, Naizarak, Cunnah**, **SneakyAzWhat** and **Ex0** for their help in the ArmA discord, **Useless Fodder** for his twitch stream showing the initial set up, and **Damodredd** for their support! Without all their help with the first tutorial I'd never have been able to work out this one.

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

# Game Mode Setup
This is where we diverge from the previous tutorial, and start using some of the handy stuff the scenario framework has brought in.

## Game Mode Setup Wizard
The first is the Game Mode Setup plugin - whereas before we were having to find all of the game mode entities and drag them in ourselves, there's now a handy wizard that does it for us.

Click on Plugins>Game Mode Setup:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/1b234ced-09bf-4a63-8222-b20cdea392b8)

Which will open up this wizard, that should look like this:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/543f124c-b008-429b-b665-deeeea03cc10)

However, the template is Game Master, which we don't want - we want Scenario Framework. Click on the two dots on the template line:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/84c0ecd9-d57f-42a6-84d4-e8b077d25eeb)

Then select ScenarioFramework.conf:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/85496431-c34b-49b0-83b1-2feec0cfc8b7)

And click OK. This will take you back to the wizard, but the template is now ScenarioFramework.conf - so click next:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/855dd627-73bb-41f8-b316-e007412cf3d9)

The next thing the game setup will do is a 'World Scan' - it will basically see if any game mode elements have been created yet. You can skip this by pressing 'Skip' - but if you're using different islands or making a sub-scene of a sub-scene, you can use this to make sure you're not breaking anything by adding two game modes.

For now, click skip:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/9d8db049-94da-4f2f-a42a-1ef626acb98c)

The next step is 'World Configuartion' - this is where the wizard will add all the required entities to make the scenario framework work correctly.

Click on 'Create Entitites':

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/94b96afa-6449-4280-acb3-5a0677ecbc0d)

And it will make a bunch of stuff. Now, the window will have some scary red exclamation marks as if there are errors. However, for this tutorial we only need to look at one - the Configure navigation mesh. The others are just telling you that you are getting default factions (US and USSR), default loadouts and a default task manager - but for this tutorial ignore all that stuff.

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/60d9c412-28b9-4551-b4fb-8b8ffc8d9c7c)

Keep this in mind but click next, and it will move you on to the Mission Header. The mission header is the document that will tell Reforger that this is a mission, and will have things like the mission name, description, authors, preview iamge etc. in - just click create header, and we will come to this later. This should bring up 'Script Authorization Required' - just clcik Yes to All:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/c1cf6cc4-840d-4237-b773-ef76d461e64c)

Click next on the next screen:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/98baf763-de96-44c4-a474-d94ab414bf8d)


And then close:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/4560e45b-d577-44f1-82af-e94517fd327e)

Your game mode has now been set up!

## Navmesh
Now, remember a few moment ago when it said you needed to do something about a navigation mesh? A navigation mesh, or nav mesh, is basically a piece of programming that tells the AI where it can and cannot go. Without it the AI will be confused by such complex elements as trees or walls, and will run into them and get stuck.

To add a navmesh, find SCR_AiWorld in the Hierarchy on the left hand side:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/5bf2e446-872a-464f-8b11-83f087c93e1a)

Click on it, and on the right you will have an 'Object Properties' window pop up. From the top you will have the name of the object and a list of 'Components' - these are basically scripts or groups of scripts attached to that object. You should have three NavmeshWorldComponents, two with green Gs next to them and one greyed out.

Now when I made this tutorial before there was only one green NavmeshWorldComponent, so I'm not sure why there's three. Either way, as AI can't drive or fly yet we're going to change both of the green ones to be an infantry navmesh (I've found that only doing one breaks it).

Click on the top NavmeshWorldComponent:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/c722a0e0-622a-439b-b295-cad5b46b7828)

Then at the bottom find where it says Navmesh Files Config and click 'set class':

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/0bfda905-e17d-4b7e-86e3-b3b52947dc58)

This will open up a couple of new lines, one called 'Navmesh file' - click on the two dots button on this row:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/c9ef8a6d-759f-4d31-844d-166999e6d979)

Now we need to find an appropriate Navmesh - I also go to ArmaReforger>Worlds>MP>Navmeshes>CTI_Campaign_Eden:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/53c1315b-6661-4479-9b6a-f2ff50084988)

Then click OK. This always freezes my workbench for a while, but maybe your computer is better than mine.

Now we need to do the same for the other NavmeshWorldComponent - no idea why there's two, I'm sure someone smarter than I can tell everyone. Click on the second NavmeshWorldComponent in green:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/583127d0-6213-49d0-8346-b9d5112ccf21)

This one will already have the config loaded, so we just need to click on the two dots again and add the same navmesh as before:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/c9ef8a6d-759f-4d31-844d-166999e6d979)

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/53c1315b-6661-4479-9b6a-f2ff50084988)

Now our AI will know where they can and can't walk, which is always helpful.

## Change Respawn Type
The default Game Mode has an auto-respawn type, where it will select a random faction, loadout and spawn point and spawn us there. We don't want this (unless you do), and so we're going to change it to the map spawn screen.

To do thsi find GameModeSF in the hierarchy on the left:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/d69b8c5c-7628-4bb8-a321-a0d026f81023)

Click on this then go over to the Object Properties - you'll notice that this bad boy has way more components than the mere AIWorld!

Under Object Properties find SCR_RespawnSystemComponent:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/59703655-28ab-4a5b-9108-7139b0683e0b)

Underneath this again you will have a line called Spawn Logic, that has a default in there of SCR_AutoSpawnLogic:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/d86583b7-8253-4207-af1c-9b8ee90e0666)

We want to change this, so right click on the line and select Change Class:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/b7385d7b-b45f-4c40-855b-fe3441c7dfb5)

In this new menu we want to click on SCR_MenuSpawnLogic:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/82a0139c-4cc1-4aee-961f-0fd42e91c0c2)

This will change our spawn system to the default Menu system, where you can select your faction, loadout and spawn point.

## Change Playbale Factions
The default Faction Manager creates two factions - the US and the USSR - and makes them both playable. For this tutorial, we only want the US team to be playable.

Find in the Hierarchy FactionManager_USxUSSR - the column may not be wide enough to display the full name but it will be the only one with the SCR_FactionManger class:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/658f0e03-0bd3-42c3-a66a-13fa5de9f178)

Make sure the SCR_FactionManager component is selected and scroll down. Under Unsorted you will have two factions - US and USSR, each with colurs, flags etc.:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/27821619-bbf2-446f-9570-dacf13e81421)

Scroll down again until you find the USSR faction, and untick the box next to 'Is Playable':

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/55c181c4-cbb9-4de3-8493-3d2c44924614)

Now all of our prep is done and we're ready to make a mission!