### The Coffee brewed by the Pot is contained in a Cup where all the additions of special ingredients to it are made

## Requirements:
- The cup should allow addition of a variety of milk, sweetener, syrup, spice and / or alcohol to the coffee inside it.
- It should be possible to describe the cup of coffee by it's additions

## How Cup Satisfies the Requirements:
- The `Cup` class has private fields for milk, sweetener, syrup, spice, and alcohol, and public setters for each of these additions.
- A public method `getDescription()` provides a string with a well formatted list of all the additions in this cup of coffee. Internally it uses a private method `getAdditionsArray()` which returns an array of the string equivalents of each addition, using the utility static function `getAdditionName()` which returns the string version of each addition enum (explained below) 