# Overview
Most resources in the game have their animations, textures, behavior and more loaded through the usage of JSON files. These can be found everywhere, from something as basic as a Super Mushroom, to Mario himself. This page aims to serve as a guide to the format of these files, the purposes they serve, and showcase examples of what they can accomplish.
***
## Root Keys
JSON files are split up into 3 root keys: "properties", "variations", and "animations".
> **ALL JSONs REQUIRE a variations root key, otherwise the game will not know where to look for its target asset!**

* "properties" is used on a global scale to modify any variable inside an entity's script, you can view which ones are there inside the source code. I ain't writing down every single variable for every single entity lol, do it yourself.

* "variations" is used to define the different variations and styles used by sprites, there are many different variations to choose from, and a full list can be found [here](https://github.com/JHDev2006/Super-Mario-Bros.-Remastered-Public/wiki/Variation-Keys).

* "animations" is used to define the various animations the entity can use. The player specifically has a few extra animations, which can be optionally added into the json file, however they are purely optional, and the player will use other animations if the optional animation in question, isnt available.

## Properties
Changing properties of an entity is quite easy, and is done by having the variable name be its key, with the value you want it to change to being its value.

> Example - `"properties": { "can_air_turn": true, "JUMP_HEIGHT": 500 }` - allows the player sprite to turn while in the air, and makes the player jump SUPER high.


## Variations
Defining a variation is also super simple, and can allow for MANY different ideas, you can have multiple variations nested inside each other, in any order, and have certain variations link to others of the same type.

There are many variations to choose from, the full list / usage can be found [here](https://github.com/JHDev2006/Super-Mario-Bros.-Remastered-Public/wiki/Variation-Keys).

> Example - `"variations": { "Overworld": { "source": "Goomba.png", "rect": [0, 0, 32, 16] } }`