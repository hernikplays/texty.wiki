## File
The file format of a single game is [**YAML**](https://yaml.org/)
## Format
I tried to explain all the parts in the `example` game file

A game is split into `nodes`. Each node represents one text prompt with optional choices. If there are no choices, the game exits.

Basically
### Meta
Contains all the game's metadata

#### name
`str`
Game's name

#### creator
`str`
Author's name

#### equippable
Contains a list of items, that can be equipped by the player (weapons or armor)

##### <Item name>
If the item has only `def` set, it is considered an armor, otherwise it's considered a weapon
###### atk
`int`
Sets the *weapon's* attack
###### def
`int`
Sets *armor* defense
###### starter

### game
Contains all the game logic and nodes

#### start
is the starting node/prompt of the game, **every game needs a `start`, or it will not start**

##### actions
is a list of nodes that a player can choose from

##### description
`str`
contains the text that will appear in the prompt

##### text
`str`
is the text that appears AFTER selecting the prompt

##### add_inventory
is the name for an item that will be added to player's inventory, if it's the same name as an item from `equippable`, also allows to equip it

Item names are case sensitive and need to be exact otherwise checks will fail
##### has_item
checks for the item in player's inventory and removes it


## Note
Some points to take:
- If the prompt has no actions, the program will exit

## Example
Check the example file for a real-life usage example:
```yaml
meta: # make sure every key is in lowercase
  name: "My Text Adventure" # Game name
  id: "examplegame" # An original game ID (please try to be original)
  creator: "hernik" # Your name as a creator
  equippable:
    - iron_sword:
        atk: 3
        starter: true
    - chainmail:
        def: 2
        starter: true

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
