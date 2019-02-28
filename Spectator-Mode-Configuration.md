# Configure Spectator Mode

If you enable spectator mode, when player die they are in spectator gamemode in them death place. 

To enable it, open **_settings.yml_** file and in the **_"spectator-mode"_** section set : 
> enable: true

### Continue on Join
In spectator mode if player leave the game and come back, it'll be teleported to his respawn location or to the waiting room (if enabled) in the same gamemode when he died. If you disable this feature, player stay in spectator mode and at the same place.

To enable this feature, open **_settings.yml_** file and in the **_"spectator-mode"_** section set : 
> continue-on-join: true

### Through blocks
In spectator mode, players can through the walls. To disable this feature open **_settings.yml_** file and in the **_"spectator-mode"_** section set : 
> through-blocks: false

### Player teleportation
In spectator mode, players can teleport themself to other players. To disable this feature open **_settings.yml_** file and in the **_"spectator-mode"_** section set : 
> player-teleportation: false