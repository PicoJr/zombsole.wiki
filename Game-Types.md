# Game Types
## Extermination
You must kill all zombies, and at least 1 player must survive.
> tip: use `-z` option to set number of zombies (not `-n` otherwise zombies will keep spawning forever)

```
python play.py extermination troll,sniper -z 300 -m fort
```

## Evacuation
all players start far away from each other, and must get together
  to be evacuated at any place by an helicopter. At least half of the team must
  survive.

```
python play.py evacuation troll,sniper -n 50 -m village_for_evacuation
```

## Safe House
all players must travel and get inside a single safe house. At 
  least 1 player must reach it, but to win, all the living players must be 
  inside.

```
python play.py safehouse troll,sniper -n 100 -m city_for_safehouse
```

Note: `Safe House` mode require map to have `o` tiles, see [Creating Maps Page](https://github.com/PicoJr/zombsole/wiki/Creating-Maps)

## Delivery (Experimental)

All objective points must be reached at least once (pizza delivery).

```
python play.py delivery john,john,john -n 40 -m city_for_delivery
```
