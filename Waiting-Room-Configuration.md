# Configure Waiting-Room

The waiting-room is a place were player will be teleported during the countdown. At the end, they will teleported at their respawn location. (home, spawn, faction home etc...)

### Set the waiting-room.
**You need to configure the waiting-room before enable it.**
 
First create a waiting room.
Set the teleport's location's point with :
> /wbr setroom

_Your look is taken in account_
***
To try this teleportation use : 
> /wbr tproom

### Enable waiting-room
To enable this feature open the **_settings.yml_** and change in the **_"waiting-room"_** section
> enable: true

You can allow players to move in the waiting-room, again in the **_"waiting-room"_** section:
> player-moves: true

***
Then use the reload command !
> /wbr reload