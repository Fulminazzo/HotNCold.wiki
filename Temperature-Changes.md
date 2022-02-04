### Every move you make in the world, every path you take, every little change will affect your journey.
You have to pay attention because being exposed for too long in a harsh environment might result in your death. In here you will find all the possible causes that will freeze you or warm you.

Before continuing, keep in mind that all the following can be **set** in your **config.yml** file (see [Configuration](configuration?) page for more).

| Temperature changes|
| ----------------------- |
| [Biome](#Biome)|
| [World](#World)|
| [Armor](#Armor)|
| [Water](#Water)|
| [Night](#Night)|
| [Drink](#Drink)|
| [Eat](#Eat)|
| [Sun](#Sun)|
| [Weather](#Weather)|
| [Building](#Building)|
| [Blocks](#Blocks)|
| [Moving](#Moving)|
| [Altitude](#Altitude)|

## Biome
While traveling around the world, you will find different biomes with different ambients. These will affect your internal temperature, positively or negatively. For example, the Tundra biome will make you cooler, while the Savanna will make you hotter. Keep in mind that some environment might bring you to death: during certain condition, the default configuration of the desert might bring your internal temperature to over 40°C (104°F) causing excessive sweating and some undesidered effects... (see [Effects](effects) page).

<details>
  <summary><b>View Image</b></summary>
    <p align="center">
      <img src="https://github.com/Fulminazzo/HotNCold/blob/main/images/gif/biomes.gif" width=640 height=360 alt="Biomes Preview"/>
    </p>
</details>

## World
If you specify it in the [Configuration File](config), a certain world might take ownership on the biome and keep the temperature above, below or at a certain level. For example, you may want to keep the temperature in the Nether world not below 30 degrees.

## Armor
The armors are a big part of this plugin and the player's best friends. Of course wearing an armor will make the player warmer, optimal for frozen environments but bad for deserts, savannas and alike. Wearing an armor will increase your temperature, but it is not guaranteed to keep you safe in extremely cold ambients, so it is advisable to always pay attention to which biome you visit and at what time.

**\[>= 1.16\]** If you are playing in 1.16, there is a special setting for the Netherite Armor: since it is forged with a mineral resisting to lava, the player who wears a complete Netherite Armor will have an internal temperature not higher than 30°C (32°F). 

<details>
  <summary><b>View Image</b></summary>
<p align="center">
<img src="https://github.com/Fulminazzo/HotNCold/blob/main/images/gif/armors.gif" width=640 height=360 alt="Armors Preview"/>
</p>
</details>

## Water
Staying in the water will lower your internal temperature. This effect will happen in every biome, but it will only apply if you are "inside" the block of water (so nearing it will not count).

<details>
  <summary><b>View Image</b></summary>
<p align="center">
<img src="https://github.com/Fulminazzo/HotNCold/blob/main/images/gif/water.gif" width=640 height=360 alt="Water Preview"/>
</p>
</details>

## Night
The hour of the day will affect the ambient and your internal temperature. This translates in higher temperatures during noon and lower temperatures in the night (especially during midnight). Also, do keep in mind that there are some exceptions: as you might know, the desert is famous for being very hot during the day, but also extremely cold during the night (with temperatures that vary between 60°C/140°F and -4°C/25°F).

<details>
  <summary><b>View Image</b></summary>
<p align="center">
<img src="https://github.com/Fulminazzo/HotNCold/blob/main/images/gif/night.gif" width=640 height=360 alt="Night and desert Preview"/>
</p>
</details>

## Drink
Drinking water is also a possibility to not only being hydrated, but also lowering your temperature. However, you need to be careful, since drinking too much really quickly might make you fuzzy and slow you down. Also, since it is very rare to find water in the desert, the plugin offers you the possibility to drink cactuses!

<details>
  <summary><b>View Image</b></summary>
<p align="center">
<img src="https://github.com/Fulminazzo/HotNCold/blob/main/images/gif/drinking.gif" width=640 height=360 alt="Night and desert Preview"/>
</p>
</details>

## Eat
When you eat in real life, your body temperature increases since many chemical reactions take place inside of you. While resulting in a little change, this will also happen in the game, so you have to balance your hunger and your temperature.

## Sun
Being exposed to the sun will undoubtely make you hotter. While this is a great advantage in frozen environments, it might result in a huge rise of temperature in hotter ambients, bringing you closer to death.

<details>
  <summary><b>View Image</b></summary>
<p align="center">
<img src="https://github.com/Fulminazzo/HotNCold/blob/main/images/gif/sun.gif" width=640 height=360 alt="Sun Preview"/>
</p>
</details>

## Weather
The weather also has a big influence on the temperature perceived by the player. During storms and rains, the user will feel colder, while in sunny days, the temperature will rise up.

<details>
  <summary><b>View Image</b></summary>
<p align="center">
<img src="https://github.com/Fulminazzo/HotNCold/blob/main/images/gif/weather.gif" width=640 height=360 alt="Weather Preview"/>
</p>
</details>

## Building
As in real life, standing inside of a building will warm the player. Keep in mind though, that while the temperature might rise, being in a closed house (no windows, closed doors, fences or literally anything to let the air flow) will result in a hotter temperature, perfect for frozen environments, but terrible in deserts.

<details>
  <summary><b>View Image</b></summary>
<p align="center">
<img src="https://github.com/Fulminazzo/HotNCold/blob/main/images/gif/building.gif" width=640 height=360 alt="Building Preview"/>
</p>
</details>

## Blocks
Many blocks will affect the player's temperature. This depends on two factors: the block itself and its distance from the player. The second is pretty obvious (the nearer the player, the more the block will have effect on her/him). Blocks like fire, lava, torches, glowstone, campfires (**>= 1.16**) will warm the player; instead, blocks like ice, packed ice, blue ice (**>= 1.10**) and more will lower the temperature. These effects can stack, meaning that two campfires will double the effect on the player. The same goes for the ice, this is why it is crucial to not stand on icebergs (**>= 1.10**) without the proper equipment (a good idea might be a fire or a campfire to warm you up).

<details>
  <summary><b>View Image</b></summary>
<p align="center">
<img src="https://github.com/Fulminazzo/HotNCold/blob/main/images/gif/blocks.gif" width=640 height=360 alt="Blocks Preview"/>
</p>
</details>

## Moving
Much like in real life, moving will produce heat inside of you, while standing still, after a while, will decrease your body temperature.

## Altitude
The altitude takes a crucial part in changing the temperature. If your Y value is close to 0, you will experience higher temperatures. The higher the value, the lower the temperatures. However, it is important to know that at around 400 Y, the player reaches the thermosphere, in which temperatures will rise really high despite of the time of the day or the biome, and they will eventually decrease as the player reaches the space.

<details>
  <summary><b>View Image</b></summary>
<p align="center">
<img src="https://github.com/Fulminazzo/HotNCold/blob/main/images/gif/altitude.gif" width=640 height=360 alt="Altitude Preview"/>
</p>
</details>
