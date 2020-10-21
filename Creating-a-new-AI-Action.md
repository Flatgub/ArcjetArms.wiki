# AI Actions
AI actions are the core pieces of AI templates and the entity AI system as a whole. AI actions are things an AI might do on its turn. Only one AI Action will be done *per turn*, so if an the AI needs to do multiple things (move AND attack, for example), both must be written together in one AI Action

# IAIAction, how to implement it
All AI action classes must implement the `IAIAction` interface, which has four core parts

## ActionName property
The ActionName property is used exclusively for debugging, and implementing it simply involves overwriting the property with a new one that returns the name of the action you're writing, for example BasicMelee has the property

```cs
public string ActionName { get { return "BasicMelee";} }
```

## OnActionFinish event
Implementing this just involves including the definition of the event in your class, like this 

```cs
event Action OnActionFinish;
```

and then remembering to invoke it within `Do`, which we'll get to later.

## IsDoable function
`IsDoable` is one of the two core functions of `IAIAction`, its used to tell the AI system whether or not this action can be done (or whether it should be done). When an AI wants to do an action, it first calls `IsDoable` on every action it is capable of, and then makes a selection from only the actions which return true. More specifically, `IsDoable` is a function that returns `true` if the AI is allowed to do this action, and `false` if not. `IsDoable` has one argument, "with" which is the entity the AI is controlling.

For example, `IsDoable` for BasicMelee looks like this
```cs
public bool IsDoable(Entity with)
{
    List<Entity> adjacent= GridHelper.GetAdjacentEntities(with.Grid, with.Position);
    return (adjacent.Contains(GameplayContext.Player));
}
```
which will return true if the player is adjacent to the enemy, and false if the not. This means the AI will only ever attempt to do BasicMelee when they can actually hit the player.

As another example, MoveWithinRangeOfPlayer has a much larger `IsDoable` function, which I won't copy paste here but you can go have a look at yourself, but it can be broken down into several steps:
1. Get the list of all positions within range of the player
2. Return false if the entity is already in one of those positions *(no moving is required, so we won't do this action)*
3. Remove all positions from the list which can't be stood in
4. Return false if there are no points left in the list *(there's nowhere we can move to, so we won't do this action)*
5. Find the nearest position to us from the remaining list of points
6. Find the path to that position
7. Return true if a path exists, otherwise false *(there's no route towards the player, so we won't do this action)*

As you can see from this example, there are cases where an action is still possible, such as already being in range, where IsDoable will return false because just because the AI *can* do the action, doesn't mean it *should*. AI Actions should always return false in situations where nothing would happen (such as trying to melee when out of range, or pulling the player 0 spaces)

## Do Function
The `Do` function is the other half of an `IAIAction` class, and it defines the behaviour an entity will do when an AI wants to do that action. Just as with `IsDoable` the one argument, "with", is the entity that wants to perform this action. 

There are two important things of note when writing a `Do` function:

* ### `Do` functions are NOT coroutines
Unlike card behaviours, `Do` functions are not coroutines, which means you cannot yield within them. This means things like waiting for animations to finish have to be done using delayed execution and callbacks instead of yielding. Here are two examples:

#### 1. Delayed Call
`BasicMelee` has a `Do` function that looks like this:
```cs
//do damage
with.DealDamageTo(GameplayContext.Player, baseDamage);
with.TriggerAttackEvent(GameplayContext.Player);

//do a little animation (this will take 0.2 seconds)
LeanTween.moveLocal(with.gameObject, GameplayContext.Player.transform.position, 0.1f).setEaseInCubic().setLoopPingPong(1);

//wait 0.2 seconds and then finish
LeanTween.delayedCall(0.2f, () =>
    {
    OnActionFinish?.Invoke();
    OnActionFinish = null;
});
```
The part at the end there, `delayedCall`, takes a delay in seconds, and then a function to call after the delay has passed. In this case, we write an anonymous function *(the `() => { blablabla }` bit)*, where the code within the curly brackets will be executed after 0.2 seconds, which is when the animation will have finished.

#### 2. Callbacks
`MoveTowardsPlayer` has a somewhat similar looking `Do` function
```cs
//get the path to the player
List<Hex> path = GridHelper.GetPathToHex(GameplayContext.Grid, with.Position, GameplayContext.Player.Position);

//don't move into the player
path.Remove(GameplayContext.Player.Position);

//walk along the path, and call the finishing code when we're done
with.MoveAlong(path, maxSteps: speed, callback: () => {
    OnActionFinish?.Invoke();
    OnActionFinish = null;
});
```
Similarly to `delayedCall`, `MoveAlong` takes an argument called "callback" which will be executed once the entity stops moving. This works just the same as the previous example, where we put the code we want to run last inside the curly brackets of the lambda.

Note: you can nest these two methods inside one another, for example if you look at `ApproachMelee` you'll see it has all the code from `BasicMelee` written inside a lambda for `MoveAlong`, so the AI will do the moving first, and then call the attack code next once movement has stopped, and then call the finishing code after the attack animation. 

* ###  You MUST invoke `OnActionFinish` when you're done
The other important thing of note is that somewhere in your `Do` function, when everything is done, you have to call the two lines 
```cs
OnActionFinish?.Invoke();
OnActionFinish = null;
```
to let the game know that your action has finished and it can move on to the next AI. If you don't call these two lines the AI will do its action and then the game will wait forever and never continue. Note that if you call these lines too early, such as before any animations have finished, the game will still move on to the next entity anyway, so ensure the code is only executed *when everything you want to do is finished*




See Related: [[Creating a new AI Template]]