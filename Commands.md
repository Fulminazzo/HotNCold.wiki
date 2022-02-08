In this page of the Wiki you will find any information regarding the commands of the plugin and their functioning. There are not a lot of them, but the few are important, so pay close attention. Underneath every command you will find a list of all the aliases available.

| Commands |
| -------- |
| [GodTemperature](#GodTemperature) |
| [ReloadHotNCold](#ReloadHotNCold) |
| [RestoreTemperature](#RestoreTemperature) |
| [ToggleTemperature](#ToggleTemperature) |
| [ToggleTips](#ToggleTips) |

## GodTemperature
#### (godt, tgod, temperaturegod)
As the name implies, this command will make you invulnerable to temperature changes. It will fix your internal temperature at 36°C (98°F) and you will not receive any effect during your travel. This command is intendend to only be used by admins. Execute the command again to toggle the god effect.

<p style="align: center">
    <img src="https://github.com/Fulminazzo/HotNCold/blob/main/images/png/godtemperature.png" alt="GodTemperature Preview">
</p>

## ReloadHotNCold
#### (reloadhotncold, reloadhotc, reloadhcold)
This command will reload all the plugin configuration files ([config.yml](https://github.com/Fulminazzo/HotNCold/wiki/Configuration) and [messages.yml](https://github.com/Fulminazzo/HotNCold/wiki/Messages)). Warning: it may produce strange behaviours so it is highly suggest to NOT use this command on a public server.

<p style="align: center">
    <img src="https://github.com/Fulminazzo/HotNCold/blob/main/images/png/reloadhotncold.png" alt="ReloadHotNCold Preview">
</p>

## RestoreTemperature
#### (rtemperature, restoret, rt)
`/restoretemperature` will change your internal temperature to the default one (36°C, 98°F). This effect is only temporary: if you are in a harsh environment (for example, the desert), your temperature will change (rise up) immediately after executing the command.

<p style="align: center">
    <img src="https://github.com/Fulminazzo/HotNCold/blob/main/images/png/restoretemperature.png" alt="RestoreTemperature Preview">
</p>

## ToggleTemperature
This command will only be available if the option `messages.temperature-message` is not an empty string (see [Messages](https://github.com/Fulminazzo/HotNCold/wiki/Configuration#Messages) for more on that). If you execute it once, you will stop seeing the temperature being displayed on your screen. Reusing it, will toggle the option.

<p style="align: center">
    <img src="https://github.com/Fulminazzo/HotNCold/blob/main/images/gif/toggletemperature.gif" alt="ToggleTemperature Preview">
</p>

## ToggleTips
This command will only be available if the option `messages.tips` is not an empty string (see [Messages](https://github.com/Fulminazzo/HotNCold/wiki/Configuration#Messages) for more on that). By executing this command, you will disable or enable the visibility of the tips when temperature is changing.

<p style="align: center">
    <img src="https://github.com/Fulminazzo/HotNCold/blob/main/images/gif/toggletips.gif" alt="ToggleTips Preview">
</p>