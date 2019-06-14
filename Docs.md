# Minimal Example
```zenscript
SummoningDirector.addSummonInfo(
    SummoningInfo.create()
        .setCatalyst(<ore:treeSapling>)
        .setReagents([<minecraft:stone>])
        .addMob(MobInfo.create()
            .setMob("minecraft:cow")
        )
);
```

# Full Example Script
```zenscript
import mods.zensummoning.SummoningDirector;
import mods.zensummoning.SummoningAttempt;
import mods.zensummoning.SummoningInfo;
import mods.zensummoning.MobInfo;

SummoningDirector.addSummonInfo(
    SummoningInfo.create()
        .setCatalyst(<minecraft:stick>)
        .setReagents([<minecraft:stone>, <minecraft:egg>*12])
        .addMob(MobInfo.create()
            .setMob("minecraft:cow")
            .setCount(4)
            .setOffset(0,4,0)
            .setSpread(3,3,3)
            .setData({"Health": 200, "Attributes":[{"Name":"generic.maxHealth","Base":200}]})
        )
        .setMutator(function (attempt as SummoningAttempt) {
            if (attempt.world.raining) {
                attempt.success = false;
                attempt.message = "Can't summon this in the rain!";
            } else {
                attempt.message = "Woohoo!";
            }
        })
);
```

# Explanation
The `SummoningDirector` holds the list of available summoning situations, each of which are described by a new `SummoningInfo`.

The `Reagents` of a summoning are the items that are stored in the altar. They are consumed when the summoning begins.\
The `Catalyst` for a summoning is the ingredient that is held in the hand of the player, and used to shift-right-click the altar to begin the summoning. The catalyst is also consumed.

A `SummoningInfo` can summon multiple mobs, each mob is described using the `MobInfo` object.\
The count is the quantity of the specified mob to be summoned.\
The offset is the offset from the altar where the mob will be positioned once summoned.\
The spread is the randomness of the placement from the altar, a spread of (1,0,0) means the mob can appear +/- 1 block on the x axis from the altar's location.\
The data is the NBT that is to be applied to the mob.

A `SummoningInfo` can also have a `Mutator`. A Mutator is a way for the script author to have more control over the conditions under which certain summons can be performed.\
Mutators consume a `SummoningAttempt` object, as seen in the full example script above.\
Setting the attempt's `success` property to `false` will prevent the summoning from starting, and no items will be consumed.\
Setting the attempt's `message` property will change the message that is displayed to the user, whether it succeeds or not.\

