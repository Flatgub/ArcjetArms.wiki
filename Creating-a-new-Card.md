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

`CardBehaviour()` is the most important function in a CardData script, as it defines what a card does when its played. 
Card behaviours have one input, a `CardActionResult` called `outcome`, at the end of your card behaviour, you must call either `outcome.Complete()` or `outcome.Cancel()`, to tell the game whether your card was successfully used or not. For example, if your card requires the player to select a location, but they don't choose any location, your code should do nothing and call `outcome.Cancel()` instead.

CardBehaviours are written as a coroutine, and as such you can use statments like `yield return new WaitUntil` to pause execution until certain events have happened, such as waiting for the user to make a selection.

For an in depth example of how to write a Card Behaviour, plase see: **[[This Example|Card Behaviour Example]]**

## Creating the Stat Block

Once you've finished writing your CardData script, return to the unity window and right click on your card script, you'll have an option to create a stat block.

![](https://puu.sh/GxP7T/c2dde8369f.png)

Stat blocks are what the game actually uses to create cards from, its where you define things like the name, the art, the description text, and the values for the stats you defined earlier.

![](https://puu.sh/GxPAW/163e5825f3.png)

Most of these fields are self explanatory, but Description Template is worth explaining. Remember how back when we defined `GenerateStaticDescription()` we added our extra stats to the end of the format line? Well in Description Template, you can put `{0}` into the description template to have those numbers appear in the description. For example, in the case of our card we have `baseDamage` as the first stat, so in our description template we can write "Deals {0} damage" and in game that will show the actual number. If you have more than one stat, you can use additional tags like `{1}` and `{2}` for each additional stat you add.

Once you've defined a stat block file, the card will be accessible in game! Thats it!

**IMPORTANT: Make sure that the Card ID you use is correct, matches the cards document, and doesn't overlap with any other cards that already exist, as this can cause errors.**
***

See Related: [[Creating a new Gear Piece]], [[Creating a new Status Effect]]