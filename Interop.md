This page documents the Skills Module Interop API. This is used to register skills and skill modifiers.

To use the Skills Module Interop API, you must first include the Skills Module in your project. You can do this by adding the following line to the top of your script:

```lua
local SkillsModule = include("SkillsModule")
if not SkillsModule then return end
```

Once you have registered a skill


### Table of Contents
- [Register a Skill](#skillsmoduleregisterskill)
- [Get a Skill by its ID](#skillsmodulegetskill)
- [Register a Base Modifier](#skillsmoduleregisterbasemodifier)
- [Register a Class Modifier](#skillsmoduleregisterclassmodifier)
- [Register a Race Modifier](#skillsmoduleregisterracemodifier)
- [Register a Fortify or Drain Effect](#skillsmoduleregisterfortifyeffect)
---

#### `SkillsModule.registerSkill`

Register a new skill.

##### Parameters:
- **id** *(string)* A unique ID for the skill
- **name** *(string)* The name of the skill
- **description** *(string)* The description of the skill
- **specialization** (*tes3.specialization)* The specialization of the skill. If set, the skill will get a 25% boost to experience if the player's class has the same specialization (the same behaviour as vanilla skills)
- **value** *(number)* `Default: 5` The starting value of the skill
- **maxLevel** *(number)* `Default: 100` The maximum value of the skill. Set to -1 for no cap
- **icon** *(string)* `Default: "Icons/OtherSkills/default.dds"` The path to the icon of the skill

#### Returns
- *([[skill | The-Skill-Object]])* The registered skill object

##### Example:
This example creates a new "Hunting" skill and uses it to determine whether the player successfully kills an animal. If they do, the skill is progressed by 10 points:
```lua    
    -- Register the skill
    ---@param SkillsModule.Skill.constructorParams
    local skill = SkillsModule.registerSkill{
        id = "hunting",
        name = "Hunting",
        description = "The hunting skill determines how well you can hunt animals for meat and pelts.",
        specialization = tes3.specialization.stealth,
        value = 15,
        maxLevel = -1,
        icon = "Icons/HuntingMod/hunting.dds"
    }
```

---

#### `SkillsModule.getSkill`

Returns a skill object by its ID.

##### Parameters:
- **id** *(string)* The ID of the skill to return

#### Returns
- *([[skill | The-Skill-Object]])* The skill object of the provided ID. 

##### Example:
This example gets the "Hunting" skill object created in the example in the [Register a Skill](#skillsmoduleregisterskill) section and uses it to determine whether the player successfully kills an animal. If they do, the skill is progressed by 10 points:

```lua
    local skill = SkillsModule.getSkill("hunting")
    -- Use the skill to determine hunting success
    local didKillAnimal = math.random() < skill.current / 100
    if didKillAnimal then
        --Progress the skill when its used successfully
        skill:exercise(10)
    end
```

---

#### `SkillsModule.registerBaseModifier`

Registers a base modifier for a skill.

##### Parameters:
- **id** *(string)* A unique ID for the modifier
- **skill** *(string)* The ID of the skill the modifier belongs to
- **callback** *(function(): nil|number)* A callback that returns how much the skill's base level should be modified by. 

##### Example:
This example creates a base modifier for the "Hunting" skill, which adds 10 points to the player's base hunting skill if they are wearing a hunting cap:
```lua
    -- Register the modifier
    SkillsModule.registerBaseModifier{
        id = "huntingCap",
        skill = "hunting",
        callback = function()
            local hat = tes3.getEquippedItem{ 
                actor = tes3.player, 
                objectType = tes3.objectType.armor, 
                slot = tes3.armorSlot.helmet 
            }
            if hat and hat.id:lower() == "hunting cap" then
                return 10
            end
        end
    }
```

---

#### `SkillsModule.registerClassModifier`

Registers a base modifier that is automatically applied when the player is of the given class. 

##### Parameters:
- **skill** *(string)* The ID of the skill the modifier belongs to
- **amount** *(number)* The amount to modify the skill by
- **class** *(string)* The (case-insensitive) ID of the class the modifier applies to

##### Example:
This example creates a class modifier for the "Hunting" skill, which adds 10 points to the player's base hunting skill if they are a member of the "Hunter" class:

```lua
    -- Register the modifier
    SkillsModule.registerClassModifier{
        skill = "hunting",
        amount = 10,
        class = "hunter"
    }

```

---

#### `SkillsModule.registerRaceModifier`

Registers a base modifier that is automatically applied when the player is of the given race.

##### Parameters:
- **skill** *(string)* The ID of the skill the modifier belongs to
- **amount** *(number)* The amount to modify the skill by
- **race** *(string)* The (case-insensitive) ID of the race the modifier applies to

##### Example:
This example creates a race modifier for the "Hunting" skill, which adds 15 points to the player's base hunting skill if they are a Bosmer:

```lua
    -- Register the modifier
    SkillsModule.registerRaceModifier{
        skill = "hunting",
        amount = 10,
        race = "wood elf"
    }
```

---

#### `SkillsModule.registerFortifyEffect`

Registers a fortify or drain effect for a skill. This affect changes the "current" value of the skill rather than the "base" value. If the total fortify/drain amount is positive, the skill is highlighted in gold in the UI. If the total fortify/drain amount is negative, the skill is highlighted in red. 

##### Parameters:
- **id** *(string)* A unique ID for the effect
- **skill** *(string)* The ID of the skill the effect belongs to
- **callback** *(function(): nil|number)* A callback that returns how much the skill's current level should be modified by.

##### Example:
This example creates a drain effect for the "Hunting" skill, which reduces their hunting skill by 5 points if they are under the effect of a "drainHunting" potion:

```lua
    -- Register the effect
    SkillsModule.registerFortifyEffect{
        id = "drainHunting",
        skill = "hunting",
        callback = function()
            local affectedByPotion = tes3.isAffectedBy{
                reference = tes3.player,
                object = tes3.getObject("drainHuntingPotion")
            }
            if affectedByPotion then
                return -5
            end
        end
    }

```

