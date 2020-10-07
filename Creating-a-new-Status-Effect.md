Status effects are created by extending the abstract `StatusEffect` class, and then implementing the interfaces for the events that are relevant for your status effect. 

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
`IStatusAttackEventHandler` is used for StatusEffects which must perform some logic after the entity they affect has attacked something, typically for behaviour such as removing the effect after some number of attacks. The method `OnAttack(Entity subject, Entity target)` is called once **after** an attack has occured, where "subject" is the entity the status effect belongs to, and "target" is the entity that was just attacked. For Example, the 