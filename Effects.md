Effects can be used to give the player temporary/permanent buff/weaknesses on game events.

# Add an effect to an actor:
The actor should implement a subsystem `Subsystem_EffectManager`. This is the authority for the effect applied and cleard on an actor.
Call `GiveEffectToTarget`. An effect is a class an init parameter such as `start on spawn`, `duration` and `type`. A `context` can be used to track the effect. (e.g. the player leaves an aera so we call of effect of the area.)

### Known contexts:
* EffectArea_{Area GUID}

You can then remove an effect with `Remove Effect from target` or remove all the effects from a context `Remove all effects in context`.
## Implement the Effect interface
..

## Redundant give [AC_EffectGiver]

You should consider use the AC_EffectGiver for redundant give of the same set of effect. It Implements an array of effect to give each time it s triggered.

The AC_EffectGiver is linked to an owner: e.g. an affect area. To affect a new target, use `Want to Add effects`. It will give the effects or reinitialise them if already active on the target. It spaws an array of `EffectMaster Child BP` that act on one spoecific target.

We may consider remove all the actives effect: `Want to remove all effects`

All target stores its own active effect so the AC_EffectGiver can affect mutilpe target at the same time, then fetch the active effect on the target and reactivate them.

## Area-specific Effects

This Bp class implements an [AC_EffectGiver]. The arrea grow and retract, you can choose the speed and the radius of the area. In the cosmetic tab you can custumise the effect graphics and UI. Two child classes exits:

### Permanent effect in area

This will active a set of effet as the target enters the radius and remove them on leaving the radius

### Area with duration

The effects are added or resteed on entering the radius. On leaving it, it launches a timer in the effect. The effet then removes

### Traps : One spontaneous activation

You can choose the traps to activate the effect once the target walks on it.


# Effect types

Two kind of effcts:

## Tickable

Implements a tick tick intervall and is adjustable:

* Fire: Tick damage

## Single

Just a child of effectMaster. Activates once:

* Slime : Slowness
* Blindness

# Behaviour

### Type
* `With duration` : Auto destroy after a time is elapsed.
* `Destroy With Authority`: Stays active until the event Effect on Clear (CALL ON THE INTERFACE) is fired.
*` With Authority and Stop Duration` : Same as `Destroy With Authority` but it trigers a timer and destroy it after.

### Concrete Effects 
The array of all library effect to give: give the ID of the effect stored in DT_EffectInfos. Each BP is a set a effects with different intensities.
DO NOT WRITE CONTENT: Use` Add float to concert effet / Integer`
Possible key atm are:
* fDamage
* fMoveSpeed

=> EACH TARGET SHOULD HANDLE THE CONCRETE EFFECT, SPLIT THE KEY=VALUE AND SWITCH ON THE PARAMETERS 

