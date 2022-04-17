## File
The file format of a single game is [**YAML**](https://yaml.org/)
## Format
I tried to explain all the parts in the `example` game file
Basically
### Meta
Contains all the game's metadata

#### name
Game's name

#### creator
Author's name

### game
Contains all the game logic

#### start
is the starting point/prompt of the game, **every game needs a `start`, or it will not start**

##### actions
is a list of prompts that a player can choose from

##### description
contains the text that will appear in the prompt

##### text
is the text that appears AFTER selecting the prompt

##### add_inventory
is the name for an item that will be added to player's inventory

##### has_item
checks for the item in player's inventory and removes it


## Note
Some points to take:
- If the prompt has no actions, the program will exit
- Name in the `game` block == name when selecting actions

## Example
Check the example file for a practic use:
```yaml
meta: # make sure every key is in lowercase
  name: "My Text Adventure" # Game name
  id: "examplegame" # An original game ID (please try to be original)
  creator: "hernik" # Your name as a creator

game: # here goes all the game logic
  start: # the starting point always HAS to be named "start" (lowercase), the order and name of the rest does not matter
      text: "&bYou arrive to a small tavern in the middle of nowhere.\nYou are greeted with a non-welcoming look on the faces of all the customers." # here is the text, which gets printed
      actions: # here you add a list of actions that are inside of `game`, the user can select them
        - wave
        - sit
  wave:
      description: "Wave" # this appears in the selection box, if no description is supplied
      text: "&bYou wave at the customers to signal your arrival. &rThey all ignore you and look away."
  sit: # if no `actions` are supplied, the game exits
      description: "Sit down"
      text: "You quietly sit down and check the menu."
      actions:
        - beer
        - nothing
  beer:
      description: "Order beer"
      text: "You order some &ebeer"
      add_item: "Beer" # add something to inventory
      actions:
        - do_something
  nothing:
    description: "Do nothing"
    text: "You sit and wait..."
    actions:
      - drink
      - leave
  do_something:
    description: "Continue"
    text: "You start to feel bored."
    actions:
      - drink
      - leave
  drink:
    has_item: ["Beer"] # item names are case-sensitive
    description: "Drink beer"
    text: "You take a sip of your cold &eBeer"
    actions:
      - leave
  leave:
    description: "Leave"
    text: "You decide to leave."
```
