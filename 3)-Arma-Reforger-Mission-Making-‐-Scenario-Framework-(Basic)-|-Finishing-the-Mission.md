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
