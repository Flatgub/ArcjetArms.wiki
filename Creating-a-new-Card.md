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
        return string.Format(descriptionTemplate); // <- put stat numbers in here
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
### Filling out `GenerateStaticDescription()`
`GenerateStaticDescription()` is used for generating the description card
### Filling out `GenerateCurrentDescription()`
Ignore this for now, leave it as it is, the feature isn't done yet.
### Filling out `CardBehaviour()`


## Creating the Stat Block
right click for statblock

***

See Related: [[Creating a new Gear Piece]], [[Creating a new Status Effect]]