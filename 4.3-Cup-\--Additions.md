**The Coffee brewed by the Pot is contained in a Cup where all the additions of special ingredients to it are made**

***


**Cup**

It should allow addition of a variety of milk, sweetener, syrup, spice and / or alcohol to the coffee inside it, and it should be possible to describe the cup of coffee by it's additions

The `Cup` class has private fields for milk, sweetener, syrup, spice, and alcohol, and public setters for each of these additions. A public method `getDescription()` provides a string with a well formatted list of all the additions in this cup of coffee. Internally it uses a private method `getAdditionsArray()` which returns an array of the string equivalents of each addition, using the utility static function `getAdditionName()` which returns the string version of each addition enum (explained below) 

![class diagram](https://github.com/pranavgade20/htcpcp-impl/blob/master/images/cup.svg)

**Additions (MilkType, SweetenerType, SyrupType, SpiceType, AlcoholType)**
Each addition type should allow only a certain set of values

Each addition is an enum class defined with a set of values according to the specification. Each addition type and it's permitted values are as follows:
- Milk: Cream, Half and Half, Whole Milk, Part Skim, Skim, Non Dairy 
- Sweetener: Sugar, Stevia, Honey, Maple Syrup, Agave
- Syrup: Vanilla, Almond, Raspberry, Chocolate
- Spice: Cinnamon, Nutmeg, Clove, Cardamom
- Alcohol: Whisky, Rum, Kahlua, Aquavit