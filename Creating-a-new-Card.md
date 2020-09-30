# Creating a Card
A card is a combination of 3 things:
* A CardData script
* A Sprite for the art
* A Stat Block. 

All of these things exist together in a single folder inside the `Assets/Resources/Cards` directory.
## Creating the folder
To create a new card colder, navigate to the `Assets/Resources/Cards` directory from the project menu and right click

![](https://puu.sh/GxweN/4f57006409.png)

Select `CreateNewCard`, this will create a new folder for your card, remember to rename this folder to the name of the card you're going to create

![](https://puu.sh/Gxwfw/4695a407bf.png)

## Defining the Behaviour in the CardData script

Inside the new folder you've made, there will be a C# script called `CNewCard`, rename this to the name of the card you're making with a C at the front, so for example "Punch" would become `CPunch`. Open this file in your editor or choice, you'll see a template script that looks like this.
```cs
//rename CardDataTemplate to the name of the card, like CStep or CSalvage
public class CardDataTemplate: CardData
{
    //put any numbers relevant to the card here

    //generate the "basic" description, without doing any calculations.
    public override string GenerateStaticDescription()
    {
        return string.Format(descriptionTemplate); // <- put stat variables in here
    }

    public override string GenerateCurrentDescription()
    {
        // replace this if any of the cards numbers are calculated, such as damage.
        return GenerateStaticDescription(); 
    }

    //what should the card do when its played, remember to do outcome.Complete or outcome.Cancel
    public override IEnumerator CardBehaviour(CardActionResult outcome)
    {
        throw new System.NotImplementedException();
    }

}
```
__The most important thing you need to do after opening this file is to rename the class at the top of the script from `CardDataTemplate` to whatever you renamed the script to, so if you were making `CPunch`, you would need to rename the class to match `CPunch`.__
### Defining stats
At the top of the script, there's a section labelled `//put any numbers relevant to the card here`, this is where you define public values that are important to the card, things like damage, range, etc. For example, `CPunch` has one stat, 
```cs
public int baseDamage;
```
which is used to store how much damage each punch does.

### Filling out `GenerateStaticDescription()`

`GenerateStaticDescription()` is used for generating the description text for cards. All you need to do here is add all the stat variables to the end of the function, so with our `CPunch` example, we only have one stat, `baseDamage`, so we change `GenerateStaticDescription()` to look like
```cs
public override string GenerateStaticDescription()
{
    return string.Format(descriptionTemplate, baseDamage);
}
```
You'll see why this is important to do later. You can also do maths in this section, say for example if you're storing a value as a float (0 to 1) but you want it to appear in the description as a percentage, you could do 
```cs
int percentage = Mathf.CeilToInt(floatStat*100);
return string.Format(descriptionTemplate, percentage );
```

### Filling out `GenerateCurrentDescription()`

_Ignore this for now, leave it as it is, the feature isn't done yet._

### Filling out `CardBehaviour()`

`CardBehaviour()` is the most important function in a CardData script, as it defines what a card does when its played. Using `CPunch` as an example, lets go over the various things a card behaviour might need to do:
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
#### Getting Adjacent enemies

Punch is a melee attack, so we only want to be able to target enemies that are adjacent to the player. To get a list of enemies that are adjacent to the player we do:
```cs
List<Entity> adjacentEnts = GridHelper.GetAdjacentEntities(GameplayContext.Grid, GameplayContext.Player.Position);
```
`GameplayContext` is an static class which contains useful information such as references to the grid, the player, the UI, and other things. `GridHelper` is another static class and it contains various helpful methods (See also: [[Useful Helper Functions to Know About]]). In this case, we're using `GetAdjacentEntities`, which requires a reference to the grid we're using, and the position we want to check around, we can get both of these from the `GameplayContext` object. This gives us a list of all the entities that are next to that location, which we can then use for the next step.

#### Having the player select one enemy to attack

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

#### Dealing Damage to the target

```cs
if (!target.WasCancelled())
{
    Entity victim = target.GetResult();
    GameplayContext.Player.DealDamageTo(victim, baseDamage);
    GameplayContext.Player.TriggerAttackEvent(victim);
    outcome.Complete();
}
```

## Creating the Stat Block
right click for statblock

***

See Related: [[Creating a new Gear Piece]], [[Creating a new Status Effect]]