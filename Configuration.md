Welcome to the Configuration Page of HotNCold. In here you will find any information and tips regarding the plugin's features and how it should work in game. It is higly advised to read carefully every section to better understand how the plugin uses these values and how you should set them.

| Sections |
| -------- |
| [temperature-scale](#temperature-scale) |
| [water-percentage](#water-percentage) |
| [night-percentage](#night-percentage) |
| [water-drunk-percentage](#water-drunk-percentage) |
| [water-drunk-time](#water-drunk-time) |
| [food-ate-percentage](#food-ate-percentage) |
| [food-ate-time](#food-ate-time) |
| [sun-percentage](#sun-percentage) |
| [thunder-percentage](#thunder-percentage) |
| [rain-percentage](#rain-percentage) |
| [open-building-percentage](#open-building-percentage) |
| [closed-building-percentage](#closed-building-percentage) |
| [not-moving-percentage](#not-moving-percentage) |
| [lava-percentage](#lava-percentage) |
| [fire-percentage](#fire-percentage) |
| [*fireplace-percentage](#fireplace-percentage) |
| [torch-percentage](#torch-percentage) |
| [glowstone-percentage](#glowstone-percentage) |
| [*soul-fire-percentage](#soul-fire-percentage) |
| [*soul-fireplace-percentage](#soul-fireplace-percentage) |
| [*soul-torch-percentage](#soul-torch-percentage) |
| [ice-percentage](#ice-percentage) |
| [fire-resistance-max-temperature](#fire-resistance-max-temperature) |
| [*netherite-armor-max-temperature](#netherite-armor-max-temperature) |
| [default-max-temperature](#default-max-temperature) |
| [default-min-temperature](#default-min-temperature) |
| [default-middle-altitude](#default-middle-altitude) |
| [freezing-damage](#freezing-damage) |
| [extreme-cold-damage](#extreme-cold-damage) |
| [very-hot-damage](#very-hot-damage) |
| [burning-damage](#burning-damage) |
| [effects](#effects) |
| [armor](#armor) |
| [biomes](#biomes) |
| [items](#items) |
| [thermometer-durability](#thermometer-durability) |
| [worlds](#worlds) |
| [messages](#messages) |

The ones marked with "*" will not be available in every version.

## temperature-scale
The temperature scale defines what scale should be used by the plugin. The default one is Celsius (C) but Fahrenheit (F) and Kelvin (K) are also available. Also, all of these are free to use with their corresponding [placeholders](#Placeholders).

## water-percentage
Many of the following sections defines how the temperature changes when reaching certain conditions. In this case, the water percentage specifies how much the temperature should decrease when the player enters the water.

## night-percentage
Specifies how much the temperature should decrease when reaching night time. Keep in mind that the temperature will always decrease or increase according to which hour of the day it is (in the morning it will go from colder to warmer, while in the afternoon it will pass from high to low).

## water-drunk-percentage
Defines how much the temperature should decrease when drinking water. This option works in pair with [water-drunk-time](#water-drunk-time). Also, drinking too much water might make you slower.

## water-drunk-time
The duration of the water refreshing effect expressed in seconds.

## food-ate-percentage
Much like water, also food will change your temperature, in this case rising it. Because of the chemical reactions which take place inside your body, you will start to feel warmer every time you eat something (the effect is not stackable).

## food-ate-time
The duration of the food increase of temperature effect expressed in seconds.

## sun-percentage
When a player is standing in front of the sun, he will experience a higher temperature than normal. In here you can specify how much the temperature should change (keep in mind that the inclination of the sun, so the hour of the day, might change this value).

## thunder-percentage
Specifies how much the temperature should change when it is thundering in the world she/he is in.

## rain-percentage
Specifies how much the temperature should change when it is raining in the world she/he is in.

## open-building-percentage
This value and the [closed-building-percentage](#closed-building-percentage) work in pair. They define how much the temperature should rise when a player is inside of a building. Keep in mind that having doors open or windows or fences will make the player feel the effect of the [open-building-percentage](#open-building-percentage), while if everything is closed, the user will experience a higher temperature level.

## closed-building-percentage
This value and the [open-building-percentage](#open-building-percentage) work in pair. They define how much the temperature should rise when a player is inside of a building. Keep in mind that having doors open or windows or fences will make the player feel the effect of the [open-building-percentage](#open-building-percentage), while if everything is closed, the user will experience a higher temperature level.

## not-moving-percentage
If the player is being still for too much time, her/his internal temperature will start to decrease thanks to this option.

## lava-percentage
The following sections define specifically how much the temperature should change when the player encounters certain blocks. In this case, the temperature will rise if the user is too near lava.

## fire-percentage
Players can use fire to warm themselves during night time.

## fireplace-percentage
They can also use campfires (**>= 1.14**).

## torch-percentage
Also torches give a very small percentage of heat (by default).

## glowstone-percentage
Glowstone as well might warm the player.

## soul-fire-percentage
Using a soul fire in the nether is a good tactic to stay cool (**>= 1.16**).

## soul-fireplace-percentage
Users can also take advantage of the soul campfires (**>= 1.16**).

## soul-torch-percentage
Soul torches provide a little decrease of temperature aswell (**>= 1.16**).

## ice-percentage
Every type of ice (so also Blue Ice and Packed Ice in newer versions of Minecraft) will highly decrease the player's body temperature. While this might be useful in the desert, you have to keep in mind that in biomes like the Frozen Lakes or the Tundra, this might result in instant death.

## fire-resistance-max-temperature
By default, drinking a fire resistance potion will make the player temporarily immune to higher temperatures, meaning that she/he will not feel a higher temperature than the one specified in here. If you want to disable this effect, you can replace the number with a "".

## netherite-armor-max-temperature
(**>= 1.16**) by wearing a full Netherite Armor you also have a chance to keep yourself warm in very hot ambients (like the desert). You can disable this effect by replacing the number with "".

## default-max-temperature
Defines the maximum temperature a player can experience (this has the highest priority, meaning that if a [biome](#biomes) has a higher temperature, the player will not be able to feel it).

## default-min-temperature
Defines the minimum temperature a user can experience (this has the highest priority, meaning that if a [biome](#biomes) has a lower temperature, the player will not be able to sense it).

## default-middle-altitude
This is the middle altitude that the player usually is on. Every value above will result in a lower temperature (apart from the [thermosphere](https://github.com/Fulminazzo/HotNCold/wiki/Temperature-Changes#Altitude)), while every Y below will make the player hotter. Since the recent changes, it is advisable to reconfigure this option if you are playing on **1.18** or later.

## freezing-damage
When a player is in a freezing state, they will start to experience damage. This value specifies how much per second she/he should be hurt. Keep in mind that all the damage values (the ones following this section) should be divided by two: 2.0 means 1 heart of damage.

## extreme-cold-damage
Much like [freezing-damage](#freezing-damage), also staying in extreme cold environments will result in harm. In this case the player will receive the set value once every two seconds.

## very-hot-damage
[very-hot-damage](#very-hot-damage) is the corresponding value of [extreme-cold-damage](#extreme-cold-damage) for very hot biomes. The value set here will be the number of hearts the player will be damaged with every two seconds.

## burning-damage
Like [freezing-damage](#freezing-damage), staying in extremely hot environments will damage the user each second by the value specified in this section.

## effects


## armor


## biomes


## items


## thermometer-durability


## worlds


## messages
