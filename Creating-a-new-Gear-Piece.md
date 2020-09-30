Gear pieces define collections a collection of cards as a piece of equipment and are stored in the `Assets/Resources/Gear` folder.

## Creating a new Gear Piece

Simply navigate to the `Assets/Resources/Gear` directory, right click, and select `Generic` from the gear menu

![](https://puu.sh/GxPUx/b94b505303.png)

## Setting up the Gear Piece

![](https://puu.sh/GxPYQ/2741d553f8.png)

Some of the fields of a gear piece are self explanatory, like ID, name, and faction.

### Required Slot
Required Slot defines which slot a piece of gear needs to go in, all gear is ambidextrous and so picking hand will allow both hands, etc.

![](https://puu.sh/GxPZN/26c2e09cbe.png)

### Doesn't Provide
Doesnt Provide is used to define if a certain piece of equipment doesn't provide its child slots. Normally this would be left at zero, but for example if you have an `Arm` equipment that doesn't provide a `Hand`, you would add `Hand` to the list of slots not provided.

![](https://puu.sh/GxQ1X/92692c1ba7.png)

Note, this only applies to pieces of equipment that DO provide additional slots, an arm will never provide a head for example. The list of slots that provide other slots is as follows:

* `Body`: Provides `Core`, `Arm`, `Leg` and `Head`
* `Arm`: Provides `Shoulder` and `Hand`

### Cards
Cards is the list of card types that this gear provides to the player when its equipped onto the mech. Values in the Cards list come in pairs, what card to provide (which stat block), and how many copies to provide. For example, if a piece of gear gave 1 copy of Ignite and 3 copies of overclock, the Cards list would look like this:

![](https://puu.sh/GxQ62/2481a3ca2c.png)

Just like cards, once you've defined this file in the `Assets/Resources/Gear` folder, the game will automatically find it and it will be accessible without any additional work.

See Related: [[Creating a new Card]]