Effects can be used to give the player temporary/permanent buff/weaknesses on game events.

# Add an effect to an actor:

## Implement the Effect interface


## Redundant give [AC_EffectGiver]

You should consider use the AC_EffectGiver for redundant give of the same set of effect. It Implements an array of effect to give each time it s triggered.

The AC_EffectGiver is linked to an owner: e.g. an affect area. To affect a new target, use `Want to Add effects`. It will give the effects or reinitialise them if already active on the target. It spaws an array of `EffectMaster Child BP` that act on one spoecific target.

We may consider remove all the actives effect: `Want to remove all effects`

All target stores its own active effect so the AC_EffectGiver can affect mutilpe target at the same time, then fetch the active effect on the target and reactivate them.

## Area-specific Effects

This Bp class implements an [AC_EffectGiver]. The arrea grow and retract, you can choose the speed and the radius of the area. In the cosmetic tab you can custumise the effect graphics and UI. Two child classes exits:

### Instants effect area

This will active a set of effet as the target enters the radius and remove them on leaving the radius

### Area with duration

The effects are added or resteed on entering the radius. On leaving it, it launches a timer in the effect. The effet then removes