# Porting units to Archipelago Player mod
SW you need:  
1. Starcraft2 Editor (aka Editor)
2. IDE, recommended are IntelliJ platform based (IntelliJ IDEA, PyCharm) 

Let's say there are two modes you can work under: Grabbing mode and Testing mode

## Grabbing mode
- Is intended for taking stuff from an another dependency

### Entering Grabbing mode
Simply add a dependency you want to take the stuff from.  
You can do this operation directly in the Editor or in any text editor.  
If you're doing it in a text editor (like IntelliJ), close the SC2Mod in the Editor first. You're editing the `DocumentInfo` file

## Testing mode
- Is intended for testing your stuff

### Entering the testing mode
1. Close the SC2Mod in the Editor
2. Go into `DocumentInfo` file and remove the dependency you've added when you were entering the **Grabbing Mode**. Only this should remain for `AchipelagoPlayer.SC2Mod`:
```xml
<?xml version="1.0" encoding="utf-8"?>
<DocInfo>
    <Dependencies>
        <Value>bnet:Liberty (Mod)/0.0/999,file:Mods/Liberty.SC2Mod</Value>
    </Dependencies>
</DocInfo>
```
3. Open the SC2Mod in the Editor again
4. Save the SC2Mod

These two modes will be later referred in this manual

# Porting the stuff
Bro tip: Start with something easy, with too few dependencies. A good example is a simple unit like Dragoon.  
Bro tip: Save often  
Do units first (and its upgrades), then buildings, global upgrades last  
Do one unit at the time. One unit per git commit - you can see better what you're dealing now with at the moment
1. Enter Grabbing mode
2. Open the data editor - go to units tab
3. Find your unit, right-click it and select Duplicate Unit option (The related item dialog works properly only if one item is selected to duplicate)
4. Tick child objects. Don't tick:
  - Anything grey-colored (Belongs to Core.SC2Mod - there's absolutely no need to duplicate these stuff)
  - Models and sounds belonging to `Liberty.SC2Mod` - this is game's art data, that's available everywhere
  - Anything too generic - like basic attack ability, `Fly` mover, etc
  - General Weapon/Armor upgrades. Touch them as the last thing.
5. Search other tabs:
![SC2EditorDataTabs](https://github.com/Ziktofel/Archipelago/assets/3447808/1ea39ac8-8a0a-4e54-b7b8-51e1fa284daf)
  These tabs can have something related to the unit.  
  Duplicate the things that could be related to your unit.
6. When done with duplicating, close the project in the Editor, enter the IntelliJ
7. Select `ArchipelagoPlayer.SC2Mod` - right click - reload from disk. This refreshes indexes for searching.
8. Go into `Base.SC2Data/GameData` subforlder
9. Examine the modified XML files. They're highlighted.
10. For each XML file check all newly added elements. They are highlighted in row numbers and scroll bar. The element ID looks like `SomeStuff2`. Open Edit -> Find -> Replace in Files. Now Replace `SomeStuff2` with `AP_SomeStuff` - This way you do the update everywhere
11. Fix broken links - Even if you duplicate, some links still refer the original, Usually it's with Actors, sometimes Effects and Behaviors - You can see them in the XML. Use IntelliJ to spot 'em and fix 'em
12. Enter Testing mode and test your stuff
13. Fix all the bugs you encounter
14. Do a git commit when the stuff you've added looks fine

## Validators
If you have to port a validator like `IsMedivac`, do it to accept both Vanilla and AP Medivac
Use this pattern:
```xml
    <CValidatorUnitType id="AP_IsAPMedivac">
        <Value value="AP_Medivac"/>
    </CValidatorUnitType>
    <CValidatorUnitType id="AP_IsVanillaMedivac">
        <Value value="Medivac"/>
    </CValidatorUnitType>
    <CValidatorCombine id="IsMedivac" parent="CValidatorCombine">
        <!-- Override -->
        <CombineArray value="AP_IsVanillaMedivac"/>
        <CombineArray value="AP_IsAPMedivac"/>
    </CValidatorCombine>
```
Use the similar pattern for `Not...` Validators. If the `Is...` Validator is also present, you can implement as negating the `Is...` Validator:
```xml
    <CValidatorCombine id="NotHellion" parent="CValidatorCombine">
        <!-- Override -->
        <CombineArray value="IsHellion"/>
        <Negate value="1"/>
    </CValidatorCombine>
```
NOTE: Apply this pattern if the validator is part of `Liberty.SC2Mod`, otherwise do the plain duplicate (`AP_IsSomeStuff`). Merging then happens at campaign-specific mod. See `Vulture`

# Weapon/Armor upgrades
See this commit: https://github.com/Ziktofel/Archipelago/commit/13f659c570d75873629d469c893a4c74a51c6aad

# Testing
Create a new Map - Use Arcade map (not Melee as Melee maps get a melee dependency injected at runtime!)
Add `ArchipelagoPlayer.SC2Mod` as dependency. For Terran race the test maps are here: https://github.com/Ziktofel/AP_PlayerTestMaps

Bro tip: you can have the map opened in the Editor while making changes in IntelliJ in the underlying mod.

# If something isn't working
- If something happens and shouldn't, check Validators and Requirements. A missing validator always resolves to true IIRC
- If a sound or animation is missing, check Actors, usually you're missing an Actor
- Check the warning messages, there shouldn't be any with AP units (at least there are none with Terran ones so far)
- Wireframe, button face (the button appears but as blank square) or unit voice is missing - That means the: Use CASCView (http://www.zezula.net/en/casc/main.html) or Stormex(https://github.com/Talv/stormex) to extract the data and add it to the project (See one of the many examples . Add `AP\` prefix to the path to avoid any conflicts. Restart the game to clear the caches
- If nothing above worked, enter the Grabbing mode again and try to spot differences 
- Check my commit history to look how to do stuff

# Few useful tips and links
- https://sc2mapster.github.io/mkdocs/setup/
- https://s2editor-guides.readthedocs.io/
- https://github.com/Ahli/sc2xml - Clone the repo and you can use Find in Files in IntelliJ when digging for something