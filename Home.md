Creates a simple Blizzlike frame for your changelog.

 

## Usage
 

local LibChangelog = LibStub("LibChangelog")
 

### Methods
 

LibChangelog:Register(addonName, changelogTable, savedVariablesTable, lastReadVersionKey, onlyShowWhenNewVersionKey)
 

Description: Registers your changelog table and creates 

Arguments:

* addonName: string, the name of your addon, used to store the data internally and to show the changelog frame via :Display()
* 

* changelogTable: table, Your changelog table (changelogTable[1] must be the entry/sub table for the newest version)
* savedVariablesTable: table, a reference to your saved variables, this will be used to save the last read version and wheter or not the user only wants to see the frame if there is a new version
* lastReadVersionKey:  string,will be accessed like savedVariablesTable[lastReadVersionKey]       The last version the user has read, the addon will gray out entrys for older versions 
* onlyShowWhenNewVersionKey: string,   will be accessed like savedVariablesTable[onlyShowWhenNewVersionKey]  when true the addon will only show the changelog frame when there is a unread entry in the changelogTable
 

regarding lastReadVersion and onlyShowWhenNewVersion: You probably want this two variables to be saved in your SavedVariables.

 

LibChangelog:ShowChangelog(addonName)
Arguments:

addonName: string, the name of your addon, same as you used in :Register()
 
Example

```
local addonName, Data = ...
local LibChangelog = LibStub("LibChangelog-1.0")
local savedVariables = {} --Just for demonstration purpose, you would use your own saved variables table here
local changelog = {
    { 
Version = "1.0", 
    General = "Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet. Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet.",
     Sections = { 
        NewFeatures = { 
            "NewFeature 1", 
            "NewFeature 2" }, 
        Changes = { 
            "change 1",
            "Change 2" }, 
        Bugfixes = { 
            "Bugfix 1",
            "Bugfix 2" } 
        } 
    }, 
    { 
        Version = "2.0", 
        General = "General text", 
        Sections = { 
            NewFeatures = { 
                "NewFeature 1", 
                "NewFeature 2" 
            }, 
            Changes = { 
                "change 1", 
                "Change 2" 
            }, Bugfixes = { 
                "Bugfix 1", 
                "Bugfix 2" 
            } 
        } 
    }, 
    { 
        Version = "3.0", 
        General = "general text", 
        Sections = { 
            NewFeatures = {
                "NewFeature 1", 
                "NewFeature 2" 
            }, 
            Changes = { 
                "change 1", 
                "Change 2" 
            }, 
            Bugfixes = { 
                "Bugfix 1", 
                "Bugfix 2" 
            } 
        } 
    }
} 
LibChangelog:Register(addonName, changelog, savedVariables, "lastReadVersion", "onlyShowWhenNewVersion")
LibChangelog:ShowChangelog(addonName)
```
 