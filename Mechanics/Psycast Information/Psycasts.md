---
tags:
  - Info
aliases:
  - Psycast
---
## Psycast Overview
- Psycasts are the equivalent to spells and are how magic is done in this universe. Psycasts can only be used by creatures with a [[NOR-1 My First Psylink|Psylink]] (called psycasters or casters) who know that specific psycast.
- Psycasts all have several properties, they are each covered in depth in the sections below.
	- [[#Psycast Paths|Psycasting Path]]
	- [[#Casting Time]] 
	- [[#Psycast Costs|Costs]]
	- [[#Psycast Range|Range]]
	- [[#Psycast Targeting|Targets]]
	- [[#Psycast Components|Components]]
	- [[#Psycast Duration, Concentration, and Channeling|Duration]]
	- [[#Psycast Effects|Effects]]
	- [[#Psycast Stats|Stats]]
	- [[#Upcasting|Upcast Effects]]. 
- A creature with a [[NOR-1 My First Psylink|Psylink]] may only use psycasts that they have learned. More info on learning psycasts in [[#Learning Psycasts]].
## Learning Psycasts
- A creature has known psycasts that they may use, you may learn new psycasts when prompted by an effect (typically a level up) to permanently add psycasts to your known psycasts.
- When you learn a new psycast, you choose a psycast that you fulfill all of its conditions to learn. Different types of psycasts have different conditions but they all can be put into three broad categories: Level 1 Psycasts, Upper-Level Psycasts, and Crosspath Psycasts.
### Learning Level 1 Psycasts
- Level 1 psycasts have no prerequisites to learn.
### Learning Upper-Level Psycasts
- If a psycast is above level 1, then you must know a psycast of 1 lower level from the same [[#Psycast Paths|Path of the Psycast Being Learned]].
	- For example, learning a level 3 [[Aquator Psycasts|Aquator Psycast]] requires a level 2 [[Aquator Psycasts|Aquator Psycast]] to be known.
### Learning Crosspath Psycasts
- If a psycast is a [[#Crosspaths|Crosspath Psycast]], you must know a psycast of 1 lower level from any [[#Psycast Paths|Path of the Psycast Being Learned]]. You must also know a psycast (of any level) from every [[#Psycast Paths|Path of the Psycast Being Learned]].
	- For example, learning a Level 4 [[Neuropath Psycasts|Neuropath]] [[Aquator Psycasts|Aquator]] Psycast requires either of the following to be known:
		- A level 3 [[Neuropath Psycasts|Neuropath Psycast]] and any level [[Aquator Psycasts|Aquator Psycast]] to be known 
		- A level 3 [[Aquator Psycasts|Aquator Psycast]] and any level [[Neuropath Psycasts|Neuropath Psycast]] to be known.
## Psycast Phases
- The psycast has an order of phases that it goes through when used. 
- The order of phases is: Use -> Casting -> Cast -> Active -> End
- If an effect forces a psycast into a phase, the phases before are skipped and their effects do not occur.
### Use Phase (Pay neural costs and determine targeting)
- This is the phase the psycast starts out in when it is initially used. During this phase you pay the [[Neural Heat]] and [[Psyfocus]] costs of the psycast and determine the [[#Psycast Targeting|Targets]] of the psycast. This phase passes instantly to the casting phase if there are no interruptions.
- The caster may [[#Interrupting|Interrupt]] the use phase at any time.
### Casting Phase (Pay component and casting time costs)
- This phase lasts throughout the casting time of the psycast, during this time the psycast may be interrupted depending on the casting time (more details under [[#Casting Time]]). During this phase you satisfy the [[#Psycast Components|Psycast's Components]] at all times. Once the casting time has elapsed, the psycast moves to the cast phase.
- The caster may [[#Interrupting|Interrupt]] the casting phase at any time.
### Cast Phase (Immediate effects occur)
- This phase happens immediately after the casting phase has passed, during this phase all immediate effects of the psycast occur (more details under [[#Psycast Effects]]) and you roll on the [[Neural Heat#Exceeding the Neural Heat Limit|cast effect table]] if applicable. This phase passes to the active phase once all immediate effects are dealt with.
- The caster cannot [[#Interrupting|Interrupt]] the cast phase without external effects.
### Active Phase (Recurring, passive, afflicting and delayed effects occur)
- This phase happens after the cast phase, during this phase all recurring, passive, afflicting, or delayed effects from the psycast occur. Once the duration of the psycast passes, the phase passes to the end phase. 
- The caster cannot [[#Interrupting|Interrupt]] the active phase without external effects.
### End Phase (End psycast effects)
- This phase happens after the active phase, during this phase all effects of the psycast end except effects that have their own duration. 
## Psycasting Modifier and Save DC
- There are two relevant properties that may be referenced by psycasts, psycasting ability modifier and the psycast save DC.
### Psycasting Modifier
- A psycaster's psycasting ability modifier is determined by their class.
### Psycast Save DC
- A psycaster's psycast save DC is 8 + their proficiency bonus + their psycasting ability modifier. 
	- All psycast saving throws and skill checks without an explicit DC use the psycaster's psycast save DC as the save DC.
## Psycast Paths
- Each path contains 10 core psycasts of varying levels which correspond the the path.
- All psycasts belong to a path or paths. Each path is part of an overarching category, there are 4 categories; Creation, Damage, Support, and Utility.
### Creation Paths
- [[Abominator Psycasts|Abominator]] - Summoning Abominations and Abomination Goo Manipulation
- [[Aquator Psycasts|Aquator]] - Water Manipulation and Weather
- [[Gravitor Psycasts|Gravitor]] - Force Creation and Gravity Manipulation
- [[Luzator Psycasts|Luzator]] - Light Creation and Information Revealing
- [[Technonator Psycasts|Technonator]] - Item Creation and Repairing
- [[Vegetator Psycasts|Vegetator]] - Plant Creation and Growth
### Damage Paths
- [[Blazelord Psycasts|Blazelord]] - Fire Damage and Area Denial
- [[Chemlord Psycasts|Chemlord]] - Corrosion Damage and Varied Chemicals
- [[Frostlord Psycasts|Frostlord]] - Cold Damage and Freezing Anything
- [[Mortilord Psycasts|Mortilord]] - Necrotic Damage and Debuffs
- [[Staticlord Psycasts|Staticlord]] - Electrical Damage and Electricity Creation
- [[Terralord Psycasts|Terralord]] - Slow But High Damage and Earth Shaping
- [[Toxilord Psycasts|Toxilord]] - Poison Damage and Stacking Damage Over Time
### Support Paths
- [[Empath Psycasts|Empath]] - Emotions and Feelings
- [[Melodipath Psycasts|Melodipath]] - Area of Effect Buffs and Debuffs
- [[Mendopath Psycasts|Mendopath]] - Healing and Stabilization
- [[Neuropath Psycasts|Neuropath]] - Psycast and Neural Manipulation
- [[Tegopath Psycasts|Tegopath]] - Damage Mitigation and Damage Debuffs
- [[Wagepath Psycasts|Wagepath]] - Damage Buffs and Accuracy Increases
### Utility Paths
- [[Chronomancer Psycasts|Chronomancer]] - Temporal Manipulation and Freezing
- [[Harmomancer Psycasts|Harmomancer]] - Balance and Probability
- [[Hemomancer Psycasts|Hemomancer]] - Wound Manipulation and Bleeding 
- [[Illusiomancer Psycasts|Illusiomancer]] - Illusion Creation and Sense Disabling
- [[Noctomancer Psycasts|Noctomancer]] - Darkness Manipulation and Stealth
- [[Puppetmancer Psycasts|Puppetmancer]] - Creature Commanding and Mind Meddling
- [[Skipmancer Psycasts|Skipmancer]] - Teleportation and Portals
- [[Wildemancer Psycasts|Wildemancer]] - Animal Commands and Tracking
### Crosspath Psycasts
- Some psycasts are part of two or more paths, these psycasts are called crosspath psycasts. These psycasts are affected by all effects relevant to either path and have different learning conditions.
- See [[#Learning Crosspath Psycasts]].
## Casting Time
- All psycasts have a casting time, there are two types of casting time; action based and time based. Each type of casting time details how the psycast is cast when used. 
- If the caster is damaged during the casting time, they make a Wisdom saving throw. The DC is equal to 10 or half the damage received, whichever is higher. On a failure, the psycast is interrupted. On a success, nothing happens.
### Action Based
- Action based psycasts require the caster to expend the listed action type to cast the psycast (Action, Bonus Action, Reaction). The only way to interrupt these psycasts are with reactions.
### Time Based
- Time based psycasts require the caster to be busy with the psycast for the casting time. When the specified time passes, the psycast casts. These psycasts can be interrupted with actions.
- 6 seconds of casting time is equivalent to 1 turn spent casting the psycast.
## Psycast Costs
- There are two resources that are concerned with casting psycasts, [[Neural Heat]] and [[Psyfocus]]. Both are detailed in-depth in their own documents. You pay these costs when you use the psycast but you do not roll on the [[Neural Heat#Exceeding the Neural Heat Limit|cast effect table]] (if applicable) until you cast.
### Neural Heat
- [[Neural Heat]] rapidly dissipates and limits how many psycasts you can cast in a short time.
- See [[Neural Heat]].
### Psyfocus
- [[Psyfocus]] is only regenerated when you rest and limits how many psycasts you can cast before having to rest.
- See [[Psyfocus]].
## Psycast Range
- All psycasts have a range, this is referred to by other properties such as targeting and has no inherent effects on the psycast.
	- "Within range of you" in the psycast effects means you can draw a straight line from you to a relevant point within range that is equal to or less than the length specified within range.
		- For ranges that are shapes, this means that a point encapsulated within the shape when the shape is centered on you is within range.
		- Additionally, the point must be in line of sight of you.
	- "Touch" means up to the caster's reach, for most creatures this is 5ft.
	- "Self" in the range means the direct center of the caster.
- There may be a modifier in parenthesis after the range, this indicates the change in range when the psycast is [[#Upcasting|Upcast]] to one degree.
## Psycast Targeting
- All psycasts have a target, it determines what the caster can choose to be the target of the psycast. The target must be in the caster's line of sight unless otherwise stated and the target is determined when the psycast is used.
	- "Self" refers to the caster.
	- "A creature" refers to 1 creature of the caster's choice. This includes allied creatures and the caster.
	- "A point" refers to 1 point in space, this doesn't need to be grounded unless explicitly stated.
	- "Within range" means the target's distance to the caster must be under the psycast's range through the cast phase. It must also be in line of sight.
		- This is different from "within a unique range" as that refers to stats ranges and does not require line of sight unless specified.
	- A shape of any kind means it targets everything in the shape. 
		- A shape in range can be arbitrarily placed by the caster anywhere as long as every point in the shape is within range.
		- If a shape has a specific point that must be in range, only points that are in line of sight of the point and within the shape are targeted.
			- "Goes around corners" allows points to be targeted within the shape where a continuous path (which does not leave the shape and does not go through objects) can be drawn from the point within range to the point.
	- A target that is "grounded" is touching the floor.
	- A "surface" target is touching some stable surface such as a wall, floor, ceiling.
- A psycast's target doesn't have an inherent effect on the psycast and instead is referred to by other properties of the psycast.
	- An effect that refers to a "target" or "targets" can only affect things satisfied by the psycast's target property.
		- Some effects refer to a "target creature" or "target point", these are equivalent to target and just specify the type of target for ease of reading.
- A psycast's target does not follow the caster if the caster moves unless otherwise stated.
	- For example, a psycast may target a sphere centered on the caster. If the caster moves, the sphere does not move unless the psycast states it follows the caster.
- There may be a modifier in parenthesis after the targeting, this indicates the change in targets when the psycast is [[#Upcasting|Upcast]] to one degree.
## Psycast Components
- All psycasts require components listed in that psycast's description, the components are as follows: Kinetic, Gesture, Verbal, Material, and Focus. 
	- The components must be satisfied during the [[#Casting Time]] of the psycast, otherwise the psycast moves to the end phase.
	- See [[#Channeling]].
### Kinetic Component
- Kinetic components require the psycaster have one free hand during casting.
- When [[#Psycasts and Stealth|Stealth Casting]], these psycasts require a dexterity (stealth) check against any relevant creatures' [[Sight-Based Perception]] to avoid being [[Stealth and Hiding#Observed|Observed]]. 
- When [[#Channeling]] a psycast with a kinetic component, the caster must dedicate one hand to channeling, they may not use that hand for anything else until they stop channeling.
### Gesture Component
- Gesture components require the psycaster have two free hands during casting.
- When [[#Psycasts and Stealth|Stealth Casting]], these psycasts require a dexterity (stealth) check at disadvantage against any relevant creatures' [[Sight-Based Perception]] to avoid being [[Stealth and Hiding#Observed|Observed]]. 
- When [[#Channeling]] a psycast with a gesture component, the caster must dedicate two hands to channeling, they may not use those hands for anything else until they stop channeling.
### Verbal Component
- Verbal components require the psycaster to be able to speak during casting.
- When [[#Psycasts and Stealth|Stealth Casting]], these psycasts require a charisma (stealth) check against any relevant creatures' [[Sound-Based Perception]] to avoid being [[Stealth and Hiding#Observed|Observed]]. The range of these psycasts are halved when doing this.
- When [[#Channeling]] a psycast with a verbal component, the caster must dedicate their voice to channeling, they may not use their voice for anything else until they stop channeling.
### Material Component
- Material components require that the psycaster has the listed items within their inventory during casting, these items are not consumed unless explicitly stated.
- When [[#Psycasts and Stealth|Stealth Casting]], these psycasts require a dexterity (stealth) check against any relevant creatures' [[Sight-Based Perception]] to avoid being [[Stealth and Hiding#Observed|Observed]]. 
- When [[#Channeling]] a psycast with a material component, the caster must dedicate the material to channeling, they may not use the listed material for anything else until they stop channeling.
	- Consumable materials do not need to be dedicated to channeling.
### Focus Component
- Focus components require that the psycaster has the listed items held, equipped, or used during casting, these items are not consumed unless explicitly stated.
	- When combined with a kinetic or gesture component, the caster's hand(s) are occupied with the focus during casting.
- When [[#Psycasts and Stealth|Stealth Casting]], these psycasts require a dexterity (stealth) check against any relevant creatures' [[Sight-Based Perception]] to avoid being [[Stealth and Hiding#Observed|Observed]]. If an instrument is the focus, [[#Psycasts and Stealth|Stealth Casting]] is impossible.
- When [[#Channeling]] a psycast with a focus component, the caster must dedicate the focus to channeling, they may not use the listed focus for anything else until they stop channeling.
	- When combined with a kinetic or gesture component, the caster's hand(s) are occupied with the focus during [[#Channeling]].
	- Consumable focuses do not need to be dedicated to channeling
## Psycast Duration, Concentration, and Channeling
- All psycasts have a duration, the duration may be one of three types; Instant, $n$ turn, and time based. 
- In addition to a duration, some psycasts may require concentration from the user or the channeling of the psycast's components.
- When the duration ends, the psycast moves into the end phase.
- There may be a modifier in parenthesis after the duration, this indicates the change in duration when the psycast is [[#Upcasting|Upcast]] to one degree.
### Instant Duration
- Instant psycasts have their effects occur immediately, they do not take place over time.
### n Turn Duration
- $n$ turn psycasts last until the start of the caster's $n$th turn from when the psycast was cast. The turn the psycast is cast is counted as the 0th turn.
	- If the psycast is cast between that caster's turns, the caster's next turn is considered the 0th turn.
	- Effects that occur at the beginning of the caster's turn happen before the duration can end.`
### Time Based Duration
- Time based psycasts last for the specified length of time from when the psycast was cast. If these are cast in combat, 6 seconds is equivalent to 1 turn.
### Concentration
- Some psycasts may require concentration during the psycasts duration. Concentration may only be held on 1 psycast at a time. Concentration can be dispelled by the caster at any time, [[#Interrupting]] the psycast.
	- While concentrating on psycasts, your baseline [[Neural Heat]] may not drop below a specified amount. This amount is indicated in parenthesis next to the initial [[Neural Heat]] cost. This is referred to as the neural baseline.
	- If you take damage while concentrating on a psycast you must make a Wisdom saving throw to continue concentrating. The DC is equal to 10 or half the damage taken, whichever is higher. 
		- On a failure, you lose concentration and the psycast immediately moves to the end phase. 
		- On a success, nothing happens.
	- Some psycasts allow for concentrating on multiple instances of the psycast, each instance of this psycast being concentrated on adds to the baseline [[Neural Heat]] level by the specified amount.
### Channeling
- Some psycasts may need to be channeled for their duration. These psycasts require their [[#Psycast Components|Component]] costs be satisfied during the cast phase and active phase (called channeling the psycast). If the [[#Psycast Components|Component]] cost cannot be satisfied at all times during both phases, the psycast moves to the end phase. 
	- The caster may decide at any time to stop channeling the psycast, [[#Interrupting]] the psycast.
	- Each component has its specific interactions when channeled listed in the components section.
		- When channeled, most components become unavailable to be used on other actions for the psycast duration.
	- Some psycasts may specify that certain components needed in the casting phase are not required to channel the psycast.
		- For example, [[Alador's Abomination Arms]] has a clause stating that the kinetic component does not need to be satisfied to channel it. However a kinetic component is still needed during casting.
## Psycast Effects
- A psycast's effects are the qualitative parts of a psycast, determining what a psycast does when used.
- There are five types of psycast effects; immediate, recurring, passive, affliction and delayed. All effects will not occur if the psycast has ended.
- Psycast effects that affect creatures may affect all creatures, this includes the caster and their allies.
- Italic lines in the psycast's effects do not have any tangible gameplay effect and only serve as flavor for the psycast.
- Some lines in the psycast's effects do not correspond to any effect and instead affect the way other parts of the psycast work. These are always in effect and take priority over other parts of the psycast.
- If a psycast has no ongoing effects or effects that are yet to trigger, it automatically ends. An ongoing effect is any effect that has triggered and there is a way it can be triggered again.
	- This applies to psycasts requiring concentration and channeled psycasts.
### Immediate Effects
- Immediate effects occur only once, when the psycast enters the cast phase. 
	- For example, [[Cinder]] has only immediate effects.
### Recurring Effects
- Recurring effects are effects that may occur when a certain trigger condition is met, notably they may trigger multiple times. 
	- For example, [[Poison Cloud]] has a recurring effect for creatures starting their turn in the cloud, entering the cloud for the first time this turn, or ending their turn in the cloud.
### Passive Effects
- Passive effects are always in effect while the psycast is active.
	- For example, [[Levitation]] has only passive effects.
	- These effects are usually indicated with "For the duration of this psycast." which means the effects end when the psycast moves to the end phase.
### Affliction Effects
- Affliction effects are effects that affect only afflicted creatures. Psycasts only afflict creatures if explicitly stated, additionally psycasts mentioning afflicted creatures only refer to creatures afflicted by the same psycast instance.
	- For example, [[Eternal Night]] afflicts 5 creatures and has them deal with effects.
	- Affliction is not a condition or status, but it can still be lost and given.
	- If a creature gains affliction by satisfying some trigger, they lose affliction when they stop satisfying the trigger unless otherwise noted.
	- If an affliction grants a [[Conditions|Condition]], unless the [[Conditions|Condition]] has a specified duration, it is removed when the creature loses the affliction.
### Delayed Effects
- Delayed effects are effects that happen once after a certain trigger condition is met. They may not trigger if already triggered.
	- For example, [[Gravitic Flux|Gravitic Flux's]] slam is a delayed effect that uses the caster's next turn as its trigger condition.
### Variables
- A psycast's effects may specify a variable, these are values tracked for the duration of the psycast which may be referenced by other parts of the psycast.
- Variables start at an initial value specified in the [[#Psycast Stats]], the variable starts at this value when the psycast is cast.
- Variables have limits to what values they store as specified in the effects description. If a new value for the variable cannot fit within these limits, the value is rounded to the nearest valid value.
## Psycast Stats
- A psycast's stats are the quantitative parts of the psycast, determining the exact numbers, variables, or dice used in a [[#Psycast Effects|Psycast's Effects]] or a [[#Psycast Targeting|Psycast's Targeting]].
- Each stat has a qualitative stat along with an identifier (or name), this is how the stat may be referred to in the [[#Psycast Effects|Psycast's Effects]] or the [[#Psycast Targeting|Psycast's Targeting]]. This reference may be direct or inferred. All listed stats are used in the psycast.
- A stat may have a modifier in parenthesis after the stat identifier, this indicates the change the stat receives when the psycast is [[#Upcasting|Upcast]] by one degree.
## Upcasting
- Some psycasts may be upcast for an additional psyfocus cost specified in their description. The effects of upcasting are listed in each psycast's description.
	- Upcasting a psycast one time is called a first degree upcast, upcasting it two times is called a second degree upcast and so on.
## Miscasts
- All psycast paths have 2 miscasts associated with them, one of first level and one of second level. Miscasts are psycasts although they cannot be learned or used like other psycasts, instead they are only cast when another effect casts them. 
- The most common effect that will cast a miscast is rolling on the [[Neural Heat#Exceeding the Neural Heat Limit|cast effect table]]. This has a chance of casting either a first or second level miscast.
- When a miscast is cast, the effects occur immediately and last until all effects of the miscast are resolved. Miscasts cannot be interrupted in any way by actions from the caster of the miscast.
## Interrupting
- Psycasts can be interrupted by many different effects. When a psycast is interrupted, the psycast immediately passes to the end phase. All costs already paid are not refunded.
## Psycasts and Stealth
- Psycasts may be used stealthily to avoid detection or observation. They may be stealthily cast while the caster is [[Stealth and Hiding#Undetected|Undetected]] or [[Stealth and Hiding#Unnoticed|Unnoticed]] by the target. 
- The drawbacks of stealth casting depend on psycast's components (the specific effects are listed in [[#Psycast Components]]). 
	- If a psycast has multiple components, you make a check for each component.
- When using a psycast while [[Stealth and Hiding#Undetected|Undetected]] or [[Stealth and Hiding#Unnoticed|Unnoticed]], all other rules of stealth must be obeyed.
