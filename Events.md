These events are triggered when actions are taken on a skill. All of these events can be filtered on a specific skill by passing the skill ID to the filter parameter, like so:

```lua
event.register("SkillsModule:skillRaisedEventData", function(e)
    tes3.messageBox("The hunting skill just leveled up")
end, { filter = "hunting" })
```

## `SkillsModule.exerciseSkill`
This event is invoked whenever the player gains experience in a SkillsModule skill. The event can be blocked to prevent progress. Additionally, the progress gained can be changed.

This event similar to the [exerciseSkill](https://mwse.github.io/MWSE/events/exerciseSkill/) event for vanilla skills. The main difference is the `skill` value is the skill object instead of the skill ID.

### Event Data
* **skill** [[(Skill) | The-Skill-Object]]: The SkillsModule skill object that is gaining experience.
* **progress** (number): The amount of experience that skill is gaining. Note that for skills using the v2 Skills Module API, experience is not on a scale of 1 to 100 and instead uses the vanilla scaling. This value is modifiable.
* **claim** (boolean): If set to true, any lower-priority event callbacks will be skipped. Returning any non-nil value from the event callback will set this to true.
* **block** (boolean): If set to true, the skill will not be progressed. Returning any non-nil value from the event callback will set this to true.


## `SkillsModule:skillRaised`
This event is invoked whenever a SkillsModule skill levels up.

This event similar to the [skillRaised](https://mwse.github.io/MWSE/events/skillRaised/) event for vanilla skills. The main difference is the `skill` value is the skill object instead of the skill ID.

### Event Data
* **skill** [[(Skill) | The-Skill-Object]]:: The SkillsModule skill object that has gained a new level.
* **level** (number):: *Read only*. The new level of the skill.
* **source** ([tes3.skillRaiseSource](https://mwse.github.io/MWSE/references/skill-raise-sources/)): *Read only*. The source of the skill raise.
* **claim** (boolean):: If set to true, any lower-priority event callbacks will be skipped. Returning any non-nil value from the event callback will set this to true.


## `SkillsModule.skillActiveChanged`
This event is invoked whenever a SkillsModule skill has changed active state.

### Event Data
* **skill** [[(Skill) | The-Skill-Object]]: The SkillsModule skill object that has changed active state.
* **isActive** (boolean): *Read only*. Whether the skill is active or not.