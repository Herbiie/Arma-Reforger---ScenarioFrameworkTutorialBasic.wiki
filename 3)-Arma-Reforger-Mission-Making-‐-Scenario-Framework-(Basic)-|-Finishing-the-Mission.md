We're almost done - there's just a couple of last little bits before we can add this to the workshop!

# Creating a Briefing
A scenario wouldn't be complete without a briefing!

## Create a Custom Journal
In Arma Reforger, the briefings are known as 'Journals.' Find the default journal by going to the resource browser and going to ArmaReforger>Configs>Journal and selecting JournalDefault.conf:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/f040412c-7856-443c-929b-e5de9ac9f7ad)

Right click on this and select Dupicate to my addon:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/99886506-516a-4c95-a445-1f013946dc8b)

I've named mine MissionBriefing:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/44f5ab39-dd63-4781-8463-f90b03e09b81)

The Resource Browser should now automatically open the new file location. Double click on the MissionBriefing.conf file - this will take you back to the main workbench window to edit the config:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/a2951ebb-b00b-451e-a7be-8ccfd8fca1b1)

Your screen should look something like this:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/58cc685e-77d0-40a1-a9f9-1c8aab1c6c10)

Open up the first SCR_JournalConfig, and type US into Faction Key to make this the briefing for the US Faction:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/b90bc577-28ab-42a7-b6ca-cfb3a137df01)

At the moment there are only three entries, Situation, Mission and Execution. Next to Journal Entry Type you have several default headings or you can select a custom heading:
* Situation
* Mission
* Execution
* Signal
* Intel
* Custom

![image](https://github.com/Herbiie/ArmAReforgerMissionMakingGuide/assets/12444116/17a4c296-1066-4a23-90db-accfbdc78a29)

If you select Custom, then the paragraph heading will be whatever is written under Custom Entry Name:

![image](https://github.com/Herbiie/ArmAReforgerMissionMakingGuide/assets/12444116/19bdbbce-710f-473e-8349-b9301a94e4a9)

Then the paragraph can go into Entry Text:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/a944240c-759b-40f5-b2b9-028d6eb9618c)

You can give your entries ID numbers, which will determine which is shown on start by the Journal Entry To Show On Start. Click on Workbench>Save to save the journal.

## Add Journal to Mission
Go back to the World Editor, and if you need to open your mission world:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/9cc6c75f-d1af-4bd7-9623-2b37f5720758)

In Hierarchy, go click on GameModeSF under your default layer:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/17f11e35-4411-4435-94d2-b64b16f7e74f)

Go over to Object Properties on the right, and click on '+ Add Component' in the bottom left:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/1da57831-050a-4e5c-bb6f-f70c7deaa030)

Either search for or find SCR_RespawnBriefingComponent:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/f2a5f61b-1751-4fd6-940b-1c8b7d6ee447)

And click on it to add it.

This should open up automatically on the object properties:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/20e170f6-ed6d-4094-a86d-42684b5704bd)

Click on the two dots next to Journal Config Path:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/445761e7-e41e-4de5-9376-e3d67f74e647)

And find your briefing config, which should be under MissionFolder>Configs>Journal:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/c9ed0db0-ed41-4b7f-8203-a3093a502bc7)

Now, when you get to the map on the spawn screen there will be your briefing in the top left hand corner:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/ba00d37c-57c2-4ec6-a713-274ed65674cd)

# Publishing the Scenario
## Mission Header
To publish the scenario we need to fill out the Mission Header config - remember when we had to click 'Yes to all' because the Game Mode Setup wizard was doing something about a Mission Header? Well, that's where we're at now.

Go back on the main Workbench window. You should have a mission header already open - it'll have the name of the world you made with a .conf, so mine is ScenarioFrameworkTutorialBasicWorld.conf. If its not open then click on the Missions folder on the left, and double click the .conf file in there:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/ab6845de-4857-4317-9682-dcc406054810)

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/a17e0bfb-2f0c-41ab-9ee6-bbfd95759a93)

Your mission header should look something like this:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/05ed64cf-ab67-4d00-ad6c-2a07dee14f4e)

Fill out the fields - they should be fairly self-explanatory, name, author, description etc.:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/df95ae8e-9c1b-46d0-b245-9983d0fff3dd)

For the Icon, Loading Screen and Preview Image, ake a JPG that is 576x324 pixels, and save it anywhere (I'm not sure if that pixel size is required). Then go to your project folder and click "Import":

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/16644e76-3ed1-4dc7-8e08-0c5f561ac743)

Select your image and click "Open", and it will automatically convert to the required .edds file:

![image](https://user-images.githubusercontent.com/12444116/169402383-70579914-9ad8-4258-b39c-9ae92ca521f6.png)

Click Yes to All again:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/a298fc32-2d75-49b5-a849-e59dbc0d07d2)

Then change your Icon, Loading Screen and Preview Image accordingly by clicking on the two dots and selects the .edds file:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/1ac37101-6bca-4a98-a0bb-91d1b9da7808)

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/6614bba9-9955-487b-b2b9-3ba306cf2c6a)

Then click on Workbench and Save:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/dc24ad61-00df-48cd-9f96-b9e689324e97)

## Upload the Mission
The time is here to upload your scenario to the workshop!

Click on Workbench and then Publish to Workshop:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/3536a845-1eab-43f5-8a70-ba08b67ca825)


And you should get this screen:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/9a8211ea-4d68-45f1-9847-04f09ae5715b)

I've renamed my Project Name to My First Mission (which is technically a lie):

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/755b9625-89b6-4a28-9a1e-59b3cb6e2478)

Then you need to add your preview image by clicking on the open icon next to Preview Image:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/27c071e2-e98a-4934-8b76-d46da0c2b3e2)


Mine didn't like it when I used the preview.jpg from my mission folder, so I saved it to desktop first and took the preview image from there.

You then need to add a category from the drown down menu - I've selected Scenarios MP:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/33e7ea22-729e-42bd-b763-7834769ad952)


Then type in a quick summary of the mission:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/6ba38967-373d-444f-8bd0-f609e6306b8c)

And a description:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/146637b3-0dbc-4751-ab28-b49e5144cd17)

And finally click on the Publish button:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/723e2af2-f42c-462e-94b1-9b7dab7dc98c)

It will tell you the file size and if you wish to continue - but I am OK uploading that hefty 0.1Mb, if you are too then click Yes:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/1b0cd259-fe74-4e55-a5ad-dc04392c0623)

Once you get this screen, your scenario is now on the workshop:

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/1fea5ffb-efbe-4e28-8e3a-e6682fa52582)

Huzzah!

![image](https://github.com/Herbiie/Arma-Reforger---ScenarioFrameworkTutorialBasic/assets/12444116/4b121bda-0af6-49ba-bbee-9e9ef269c8ac)


