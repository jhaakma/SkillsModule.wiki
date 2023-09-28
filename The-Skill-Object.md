This page documents the Skills Module `Skill` object.

### Table of Contents
- [Properties](#properties)
- [Methods](#methods)
    - [exercise](#skillexercise)
    - [levelUp](#skilllevelup)
    - [isActive](#skillisactive)
    - [setActive](#skillsetactive)
    
---

### Properties
- **id** *(string)* The unique ID of the skill
- **name** *(string)* The name of the skill
- **description** *(string)* The description of the skill
- **specialization** *(tes3.specialization)* The specialization of the skill
- **base** *(number)* The base value of the skill, calculated by adding all base modifiers to the raw value
- **current** *(number)* The current value of the skill, calculated by adding all fortify/drain effects to the base value
- **maxLevel** *(number)* The maximum value of the skill. If set to -1, there is no cap
- **icon** *(string)* The path to the icon of the skill

---

### Methods

#### `Skill:exercise`
Progresses the skill by the given amount, triggering a level up if the skill reaches the progression requirement. Like vanilla skills, the progression requirement is `(1 + skill.base) * GMST.fMiscSkillBonus)`. If the skill has a specialisation which matches the player's class, the progress amount is multiplied by 1.25.

##### Parameters:
- **progressAmount** *(number)* The amount to increase the skill by

##### Returns:
- *(boolean)* Whether or not the skill leveled up

##### Example:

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

#### `Skill:levelUp`
Levels up the skill by the given amount. 

##### Parameters:
- **numLevels** *(number)* `Default: 1` The number of levels to increase the skill by

##### Example:
    
```lua
    local skill = SkillsModule.getSkill("hunting")
    skill:levelUp(2)
```

---

#### `Skill:isActive`
Returns whether or not the skill is active.

##### Returns:
- *(boolean)* Whether or not the skill is active

##### Example:
    
```lua
    local skill = SkillsModule.getSkill("hunting")
    if skill:isActive() then
        -- Do something
    end
```

---

#### `Skill:setActive`
Sets the active state of the skill. 

##### Parameters:
- **active** *(boolean)* Whether or not the skill is active

##### Example:
    
```lua
    local skill = SkillsModule.getSkill("hunting")
    skill:setActive(true)
```

