### The most important entity in this system is without a doubt the pot, which receives commands and accordingly brews coffee as per the user's orders

## Requirements:
- Accept requests to `start` brewing coffee
- Take up a cup of plain coffee and add to it milk, sweetener, syrup, spice and/or alcohol if possible (allowed in coffee pot but not in tea pot) and as requested by the client, else signal inability of the pot to brew coffee.
- Keep brewing the cup of coffee until receipt of command to `stop` brewing, and then remove the ready cup of coffee from itself.

## How Pot Satisfies the Requirements:
- A state variable `brewing` keeps track of if the Pot server is currently occupied in brewing a cup of coffee, and accordingly responds to `start` / `stop` requests. If the request method header is anything other than `POST` or `BREW` it responds with the appropriate error.
- The Pot class defines a `brew` method that takes in a `request` object and returns the appropriate `response` object.
- If not yet `brewing`, on receiving the `start` command, the pot instantiates a `Cup` object, switches to `brewing` state, and adds all the requested additions to it one by one. If all the additions are successful, it responds appropriately saying that the coffee is being brewed.
- If `brewing`, on receiving the `stop` command, switches of the brewing state, detaches the cup, gets a suitable description of this brewed cup of coffee, and responds accordingly with the description as the response body.

## Class Fields:
### Private:
- `brewing` - a state variable
- `Cup` - pointer to a cup in brewing state
### Public:
- A constructor
- `brew()` - responds to `BREW` and `POST` requests, else sends a response with appropriate error
- `add[AdditionType]()` - adds the requested addition to the cup while brewing
- `removeCup()`
- `isBrewing()` - getter for `brewing`