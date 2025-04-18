# Target Traits
_A filter guide written by Tet_

In case you are using custom filters make sure to check the debug mode to see if everything is working correctly.

The filters are made up of the term used in the variable such as "ivSum" or "shiny" and followed by ": " including the space afterwards, then you would input the value you are looking for.

Here I'll leave the ones I think are most useful for easier copy-pasting, just to be clear, the terms in between ¨{}¨ is what you will have to change.
Look in the user\encounter.json file to see examples of encounters.

## Pokémon by Species

There are two ways in which you could filter Pokémon by their species. 

It is recommended to use 'name' since its easier rather than looking for the NatDex number.

For the species you need to type the national dex value of the Pokémon you are looking for.

`species: {national dex number}`

`name: {Pokémon name}`

## Specific Characteristics

Here are some of the characteristics that define your target Pokémon (IVs not included).

If you are looking for Pokémon with specific held item, ability or if they are shiny or not here you can see how to do it. 

Keep in mind the entire list of items and abilities would be too long so you need to write it by yourself in English no matter your game's language. 

Whether they are shiny or not, it is handled as a bolean, meaning you just need to set it to true if you want the target to be shiny and false if not.

Gender is part of the Pokémon's PID substructure, so might happen that the specific trait spread you are looking for with specific gender is not possible.

Level will work as the rest of number based values, so will look for equal or greater.

wont work if you look for low level pokemons but will for high ones (for example, setting a high level for magikarp in resort area in platinum)

`heldItem: {Name of the held item}`

`ability: {ability name}`

`shiny: {true/false}`

`gender: {male/female}`

`level: {level looking for}`

## IVs

If you are looking for a specific iv, unfortunately the bot will just check if its equal or greater than the number you specific.

So even if you wanted for example 0 IV in attack, it will not exclude anything higher than your input.

Also, set up realistic expectations, if you look up for perfect IVs, you won't find what you're looking for.

Usually looking up for 2 or 3 perfect IVs is already too much, instead if you just want them to have high IV values, anything greater than 25 is pretty good, so I would recommend setting that.

`hpIV: {number from 0-31}`

`attackIV: {number from 0-31}`

`defenseIV: {number from 0-31}`

`spAttackIV: {number from 0-31}`

`spDefenseIV: {number from 0-31}`

`speedIV: {number from 0-31}`

`ivSum: {number from 0-186}`

## Hidden Power

This move is a bit tricky to understand if you never looked up for it before. 

The way it works is by doing a formula depending on the IVs to set its type and power. 

This means that maybe if you are looking for a Pokémon with some perfect IV with specific HP type it might not be possible and you would then give up 1 or 2 IV stats.

You can use tools such as Pokémon Showdown to check if the hidden power you are trying to get is possible with the IV spread you want.

Power will also work like with IVs, where the value will be equal or higher than the set target.

The type is determined by the sum of the IV times a power of 2 greater than the previous one, all that times 15 and then divided by 63.

The result will be a number between 0 and 15 which will determine the type. (Dark type is notoriously harder to get than the rest).

HPtype = ((1a+2b+4c+8d+16e+32f)×15)/63

The power works similarly, the sum of the IV times a power of 2 greater than the previous one, all that times 40 and then divided by 63, the result is added to 30.

This second formula ensures that the power will never be lower than 30 and go up to 70. 

HPpower = (((1a+2b+4c+8d+16e+32f)×40)/63)+30

For more information and better explanation look up in some wiki like bulbapedia.

`hpType: {specific name of the type you are looking for**}`

`hpPower: {Number between 30-70}`


















































































































































































