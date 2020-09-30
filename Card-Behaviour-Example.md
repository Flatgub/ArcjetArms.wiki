# A worked example using `CPunch`
Using `CPunch` as an example, lets go over the various things a card behaviour might need to do:
```cs
public override IEnumerator CardBehaviour(CardActionResult outcome)
{
    //get a list of adjacent entities
    List<Entity> adjacentEnts = GridHelper.GetAdjacentEntities(GameplayContext.Grid,GameplayContext.Player.Position);

    //let the player select one of the adjacent enties
    SingleEntityResult target = GameplayContext.Ui.OfferSingleEntitySelection(adjacentEnts);

    //wait for the player to make a selection
    yield return new WaitUntil(target.IsReadyOrCancelled);

    // If the player didn't cancel the selection
    if (!target.WasCancelled())
    {
        //hit 'em
        Entity victim = target.GetResult();
        GameplayContext.Player.DealDamageTo(victim, baseDamage);
        GameplayContext.Player.TriggerAttackEvent(victim);
        outcome.Complete();
    }
    else
    {
        outcome.Cancel();
    }
}
```
Lets break this down step by step,
## Getting Adjacent enemies

Punch is a melee attack, so we only want to be able to target enemies that are adjacent to the player. To get a list of enemies that are adjacent to the player we do:
```cs
List<Entity> adjacentEnts = GridHelper.GetAdjacentEntities(GameplayContext.Grid, GameplayContext.Player.Position);
```
`GameplayContext` is an static class which contains useful information such as references to the grid, the player, the UI, and other things. `GridHelper` is another static class and it contains various helpful methods (See also: [[Useful Helper Functions to Know About]]). In this case, we're using `GetAdjacentEntities`, which requires a reference to the grid we're using, and the position we want to check around, we can get both of these from the `GameplayContext` object. This gives us a list of all the entities that are next to that location, which we can then use for the next step.

## Having the player select one enemy to attack

This step is easy, we want to ask the player to select a single entity as a target from the list we just got, which we can do using 
```cs
SingleEntityResult target = GameplayContext.Ui.OfferSingleEntitySelection(adjacentEnts);
```
We get a reference to the UI from `GameplayContext`, and then ask the UI to offer the player a selection using `OfferSingleEntitySelection`, this takes a list of possible entities and asks the player to select only one of them, and then gives us back the result!
However, it takes time for the player to make a selection, so the `SingleEntityResult` we get back wont initially have a value, we have to wait until the player chooses something, which we do using 
```cs
yield return new WaitUntil(target.IsReadyOrCancelled);
```
This line will have your code pause here and wait until the player has made a decision before continuing.

## Dealing Damage to the target

```cs
if (!target.WasCancelled())
{
    Entity victim = target.GetResult();
    GameplayContext.Player.DealDamageTo(victim, baseDamage);
    GameplayContext.Player.TriggerAttackEvent(victim);
    outcome.Complete();
}
```

