StatusEffects are created by extending the abstract `StatusEffect` class, and then implementing the interfaces for the events that are relevant for your desired behaviour. As many event interfaces can be implemented as necessary to access all the required events.

## StatusEffect
All status effects derive from the StatusEffect class, which has two public methods you must implement.

* `GetName()`, which must return the name of the status effect
* `GetDescription()`, which must return the description test for the status effect.

`GetDescription()` specifically is called each time the status effect is updated, so any numbers that change as part of the status effect (e.g. remaining turns, percentage increase, etc) should be inserted into the description. For example, the Charge StatusEffect counts how many punches will be affected by the status before it runs out, and has a `GetDescription` that looks like this:
```cs
public override string GetDescription()
{
    string noun = "punch";
    if (remainingCharges != 1) 
    {
        noun = remainingCharges.Colored(Color.yellow) + " punches";
    }
    return string.Format("The next {0} will deal double damage.", noun);
}
```

# Event Handler Interfaces
The majority of the functionality of a status effect comes from event handler interfaces it implements. A status effect will only receive events that it implements, so to respond to certain events you need to implement their matching interface.

## IStackableStatus
`IStackableStatus` is used for StatusEffects that can "stack", such that when a second copy of the StatusEffect is applied to an entity that already has it, the two stacks should combine together instead of replacing one another. To achieve this, IStackableStatus provides one method, `GainStack(IStackableStatus other)` which is called on a StatusEffect whenever a new version of the same status is applied. The "other" argument is new instance thats attempting to be applied. For example, the Ignite StatusEffect , which increases damage by a certain percentage, implements `IStackableStatus` and has a GainStack method that looks like this
```cs
public void GainStack(IStackableStatus other)
{
    IgniteStatusEffect o = other as IgniteStatusEffect;
    percentageIncrease += o.percentageIncrease;
}
```
Which adds the percentageIncrease of the new stack onto the existing StatusEffect, combining the two together. 

*Note: When two instances of an `IStackableStatus` stack together, `GainStack()` is only called on the existing instance, and then the new instance is destroyed, so that only one will ever exist at a time. If two StatusEffects attempt to stack when they don't implement `IStackableStatus`, the existing instance is destroyed instance and replaced with the new instance.*

## IStatusApplyEventHandler
`IStatusApplyEventHandler` is used for StatusEffects which must perform some logic immediately upon first being applied to an entity, and provides the `OnApply(Entity subject)` method for this, where the "subject" argument is the entity the status effect has been applied to. `OnApply` is called only once during the lifetime of the StatusEffect, immediately after it is added to the entity for the first time. For example, the Overclock StatusEffect, which multiplies outgoing damage but incurs and initial health loss penalty, uses `OnApply` in order to damage the player only when the status is inflicted.
```cs
public void OnApply(Entity subject)
{
    int damage = Mathf.CeilToInt(subject.Health.MaxHealth * healthPenalty);
    subject.ReceiveDamage(null, damage);
}
```

*Note: For StatusEffects which implement `IStackableStatus`, `OnApply` will not be called again when two stacks are combined, `GainStack` must be used for repeated applications. For StatusEffects which do NOT implement `IStackableStatus`, each time the StatusEffect is replaced by a new copy, `OnApply` will be called again on the new instance.*

## IStatusAttackEventHandler
`IStatusAttackEventHandler` is used for StatusEffects which must perform some logic after the entity they affect has attacked something, typically for behaviour such as removing the effect after some number of attacks. The method `OnAttack(Entity subject, Entity target)` is called once **after** an attack has occured, where "subject" is the entity the status effect belongs to, and "target" is the entity that was just attacked. For example, the Charge StatusEffect checks once after each attack whether that attack was caused by the "punch" card, and if it was it reduces the amount of remaining punches, and removes itself if necessary.
```cs
public void OnAttack(Entity subject, Entity target)
{
    if (GameplayContext.ActiveCard?.cardData.cardID == 1) //Card ID 1 is "punch"
    {
        remainingCharges--;
        if (remainingCharges == 0)
        {
            subject.RemoveStatusEffect(this);
        }
    }
}
```
## IStatusCalculateDamageEventHanlder
`IStatusCalculateDamageEventHandler` is used for any StatusEffect which must affect outgoing damage *(i.e. damage before resistance)* calculations in some way, and provides two methods, `OnCalculateDamageAdditive(int damage)` and `OnCalculateDamageMultiplicative(float damage)` where in both cases "damage" is the input amount of damage. Both methods expect a return value matching the input type which represents the new damage value after modification by the StatusEffect. `OnCalculateDamageAdditive` is called *first* and is **only used for modifications to damage that use addition or subtraction**, which is followed by `OnCalculateDamageMultiplicative` which is **only used for modifications to damage that use multiplication or division**. 

Specifically, every time attack damage is calculated:
1. The entity begins the attack with a specific base damage.
2. For each StatusEffect the entity has which implements `IStatusCalculateDamageEventHanlder`, `OnCalculateDamageAdditive` is called, the first call takes the input base damage and outputs a new value, which is then passed into the next function, until each function has been called in a chain.
3. The output from that chain is then fed back into each StatusEffect in the same order, this time calling `OnCalculateDamageMultiplicative` one at a time, passing the output from the last into the next
4. Finally, the last result from the last call of `OnCalculateDamageMultiplicative` is used as the true damage value for that attack after being rounded up.

This order ensures that each StatusEffect gets to separately effect the damage calculation, and that multiplication is the last step.

Any StatusEffect that implements `IStatusCalculateDamageEventHanlder` must provide both an implementation of `OnCalculateDamageAdditive` AND `OnCalculateDamageMultiplicative`, even if only one type of calculation is used. For example, the Overdrive StatusEffect adds 5 to all damage outputs, so has a `OnCalculateDamageAdditive` which looks like
```cs
public int OnCalculateDamageAdditive(int damage)
{
    return damage + 5;
}
``` 
but still must also implement a version of `OnCalculateDamageMultiplicative`, which simply returns the value unchanged
```cs
public float OnCalculateDamageMultiplicative(float damage)
{
    return damage;
}
```
As another example, the Ignite StatusEffect multplies outgoing attacks by some percentage increase, and has a `OnCalculateDamageMultiplicative` which looks like
```cs
public float OnCalculateDamageMultiplicative(float damage)
{
    float multiplier = (100 + percentageIncrease) / 100f;
    return damage * multiplier;
}
```
But still has an implementation of `OnCalculateDamageAdditive` which just returns the value unchanged.

## IStatusReceiveDamageEventHandler
`IStatusReceiveDamageEventHandler` is used by any StatusEffects which want to either perform logic after its entity is attacked, or affect the amount of incoming damage received by that entity. It provides two methods for this, `OnReceivingDamage(int baseDamage)` where "baseDamage" is the amount of damage the entity is about to take, and `OnAttacked(Entity subject, Entity attacker)` where "subject" is the entity the StatusEffect belongs to, and "attacker" is the entity which just attacked. 

For `OnReceivingDamage`, the method is called **before** the attack has completed and functions similarly to methods from `IStatusCalculateDamageEventHanlder`, where a new return value is expected to represent the damage value after calculation. Each StatusEffect which implements `OnReceivingDamage` is given a turn affecting the incoming damage before its finally applied to the entity. For example, the Block StatusEffect reduces the amount of incoming damage by some percentage and then rounds up.
```cs
public int OnReceivingDamage(int baseDamage)
{
    return Mathf.CeilToInt(baseDamage * blockAmount);
}
```

For `OnAttacked`, the method is called **after** the attack has completed and functions similarly to `OnAttack` from `IStatusAttackEventHandler`. For example, the Block StatusEffect removes itself after it has blocked a single attack.
```cs
public void OnAttacked(Entity subject, Entity attacker)
{
    subject.RemoveStatusEffect(this);
}
```
## IStatusTurnStartEventHandler
`IStatusTurnStartEventHandler` is used for any StatusEffect which wants to perform logic at the start of the entity's turn, and provides a single method `OnTurnStart(Entity subject)` for this, where "subject" is the entity affected by the status effect. `OnTurnStart` is called once before an entity has an opportunity to do anything else, and is typically a good opportunity to remove StatusEffects. For example, the Overdrive StatusEffect counts how many turns it has been active during the `OnTurnStart` event and removes itself after the amount of turns has run out
```cs
public void OnTurnStart(Entity subject)
{
    remainingTurns--;
    if (remainingTurns == 0)
    {
        subject.RemoveStatusEffect(this);
    }
}
```

## IStatusTurnEndEventHandler
`IStatusTurnEndEventHandler` is used for any StatusEffect which wants to perform logic at the end of the entity's, and provides a single method `OnTurnEnd(Entity subject)` for this, where "subject" is the entity affected by the status effect. `OnTurnEnd` is called once after an entity's turn has finished but before the next entity's turn has begun, and is typically a good opportunity to remove StatusEffects. For example, the Overclock StatusEffect removes itself at the end of the turn that it was applied
```cs
public void OnTurnEnd(Entity subject)
{
    subject.RemoveStatusEffect(this);
}
```

