# Helpful Notes
- Every player has 2 IDs, which will be referred to as follows:
  - AWBWUserID: The ID of the user across the whole website.
  - PlayerID: The ID of the user for this particular game.
- The Values are listed in Alphabetical order and won't reflect when you would receive them.
- Rules for the game (i.e. Whether the game has Fog of War.) are repeated every Turn, but will not change.
- Any section starting with `[Not Confirmed]` is generally speculation and may not be entirely correct.

# Base Values
### "active"
| Type: | Can Be Null: | Changes Per Turn |
| --- | --- | --- |
|  Bool? | No? | No? |

[Not Confirmed]

Is likely to specify whether or not the current player was active. Seems to always be `"Y"` in replays however.

### "activity_date"

| Type: | Can Be Null: | Changes Per Turn |
| --- | --- | --- |
|  String | No | Yes |

The time at which the last action was done on this turn.

### "aet_date"
| Type: | Can Be Null: | Changes Per Turn |
| --- | --- | --- |
|  String | Yes | Yes |

[Not Confirmed]

Describes the time that the current player would've had "Auto End Turn" activate ending the turn.

### "aet_interval"
| Type: | Can Be Null: | Changes Per Turn |
| --- | --- | --- |
|  Integer | No | No |

[Not Confirmed]

Describes the amount of time, in seconds (?), per turn time that the player would have before "Auto End Turn" would activate ending the turn.

-1 is used to denote that there is no AET active for this game.

### "boot_interval"
| Type: | Can Be Null: | Changes Per Turn |
| --- | --- | --- |
|  Integer | No | No |

[Not Confirmed]

Describes the amount of time, in seconds (?), per turn time that the player would have before being booted from the game because of inactivity.

-1 is used to denote that there is no Inactivity boot for this game.

Possibly superseded by ["timers_initial"](#"timers_initial"),  ["timers_increment"](#"timers_increment") and ["timers_max_turn"](#"timers_max_turn").

### "buildings"

| Type: | Can Be Null: | Changes Per Turn |
|--- | --- | --- |
|  Array | No | Yes |

Provides an array containing this turn's data on each [building](#Buildings). See the linked heading for more detail on what this contains.

### "capture_win"
| Type: | Can Be Null: | Changes Per Turn |
| --- | --- | --- |
|  Integer | No | No |

Specifies how many buildings is required to win the game by building count alone.

If the number is `>=1000`, then this game cannot be won be capturing buildings.
If the number is `<1000`, then this `"capture_win" + 2` will specify how many buildings is needed to win the game. 

The +2 likely comes from the HQ (Or final Lab, if there are no HQs) and the final Base which if captured would end the game anyway.

### "comment"
| Type: | Can Be Null: | Changes Per Turn |
| --- | --- | --- |
|  String | Yes | No? |

[Not Confirmed]

Typically `null`. Was likely a description or comment on the game.

### "creator"

| Type: | Can Be Null: | Changes Per Turn |
| --- | --- | --- |
|  Integer | No | No |

The AWBWUserID of the player who created the game.

### "day"

| Type: | Can Be Null: | Changes Per Turn |
| --- | --- | --- |
|  Integer | No | Yes |

The current Day number of this turn.

### "end_date"

| Type: | Can Be Null: | Changes Per Turn |
| --- | --- | --- |
|  String | No | Yes |

The time at which this turn was ended.

This is typically null. Use ["activity_date"](#"activity_date") instead.

### "fog"

| Type: | Can Be Null: | Changes Per Turn |
| --- | --- | --- |
|  Boolean | No | No |

Whether or not this game will have Fog of War.

### "funds"

| Type: | Can Be Null: | Changes Per Turn |
| --- | --- | --- |
|  Integer | No | No |

The amount of funds each building will give per turn.

Not to be confused with ["starting_funds"](#"starting_funds").

### "id"

| Type: | Can Be Null: | Changes Per Turn |
| --- | --- | --- |
|  Integer | No | No |

This is the ID of this game. This will likely match the name of the file, and can also be used to find the link to the game on AWBW.

### "league"

| Type: | Can Be Null: | Changes Per Turn |
| --- | --- | --- |
|  Boolean | Yes | No |

Whether or not this game is a League match.

Generally superseded by ["type"](#"type").

### "maps_id"

| Type: | Can Be Null: | Changes Per Turn |
| --- | --- | --- |
|  Integer | No | No |

The ID of the map being played on. 

To get more information on this map, such as the name, size or tiles, you can use the following link to the API: 

https://awbw.amarriner.com/matsuzen/api/map/map_info.php?maps_id=[MAPIDHERE]

***Note**: The map used by the replay may be different to the version you get from the website/api. AWBW does not have any way to get old versions of maps.* 

### "max_rating"
| Type: | Can Be Null: | Changes Per Turn |
| --- | --- | --- |
|  Integer | Yes | No |

[Not Confirmed]

Describes the maximum rating a person can have before entering this game.

This is typically `null`. And likely is not saved to replays.

### "min_rating"
| Type: | Can Be Null: | Changes Per Turn |
| --- | --- | --- |
|  Integer | No | No |

[Not Confirmed]

Describes the minimum rating a person can have before entering this game.

This is typically `0`. And likely is not saved to replays.

### "name"

| Type: | Can Be Null: | Changes Per Turn |
| --- | --- | --- |
|  String | No | No |

The name that the game was created with.

### "official"

| Type: | Can Be Null: | Changes Per Turn |
| --- | --- | --- |
|  Boolean | No | No |

[Not Confirmed]

Whether or not this game is officially created game. Typically not useful information.

### "password"
| Type: | Can Be Null: | Changes Per Turn |
| --- | --- | --- |
|  String | Yes | No |

[Not Confirmed]

The password needed to see the game. (Unverified.) 

Very likely to just be `null`.

### "players"

| Type: | Can Be Null: | Changes Per Turn |
|--- | --- | --- |
|  Array | No | Yes |

Provides an array containing this turn's data on each [Player](#Players). See the linked heading for more detail on what this contains.

### "starting_funds"

| Type: | Can Be Null: | Changes Per Turn |
| --- | --- | --- |
|  Integer | No | No |

The amount of funds given to each player at the start of a game.

Not to be confused with ["funds"](#"funds").

### "start_date"

| Type: | Can Be Null: | Changes Per Turn |
| --- | --- | --- |
|  String | No | Yes |

The time at which this turn was started.

### "team"

| Type: | Can Be Null: | Changes Per Turn |
| --- | --- | --- |
|  Boolean | Yes | No |

Whether or not this game is a team game.

### "timers_increment"
| Type: | Can Be Null: | Changes Per Turn |
| --- | --- | --- |
|  Integer | No | No |

[Not Confirmed]

Describes the additional amount of time, in seconds (?), that will be gained per turn, before a player will lose the game.

### "timers_initial"
| Type: | Can Be Null: | Changes Per Turn |
| --- | --- | --- |
|  Integer | No | No |

[Not Confirmed]

Describes the starting amount of time, in seconds (?), a player will have before losing the game.

### "timers_max_turn"
| Type: | Can Be Null: | Changes Per Turn |
| --- | --- | --- |
|  Integer | No | No |

[Not Confirmed]

Describes the additional amount of time, in seconds (?), that will be gained per turn, before a player will lose the game.

### "turn"

| Type: | Can Be Null: | Changes Per Turn |
| --- | --- | --- |
|  Integer | No | Yes |

The PlayerID of the player who is taking this turn.

### "type"
| Type: | Can Be Null: | Changes Per Turn |
| --- | --- | --- |
|  String | No | No |

Typical Values: "L", "N" or "A"

Specifies what type of game this is:

- "L" This game is a league game.
- "N" This game is a normal, non-tag, game.
- "A" This game is a Tag game.

### "units"

| Type: | Can Be Null: | Changes Per Turn |
|--- | --- | --- |
|  Array | No | Yes |

Provides an array containing this turn's data on each [unit](#Units). See the linked heading for more detail on what this contains.

### "use_powers"

| Type: | Can Be Null: | Changes Per Turn |
| --- | --- | --- |
|  Boolean | No | No |

Whether or not this game will allow CO powers to be used.

***Note**: This is typically also used with the Empty CO. (ID: `31`) Which has no Day to Day abilities and Powers.*

### "weather_code"

| Type: | Can Be Null: | Changes Per Turn |
| --- | --- | --- |
|  String | No | Yes |

Typical Values: "C", "R" or "S"

This is the weather that the turn *starts* with.

### "weather_start"

| Type: | Can Be Null: | Changes Per Turn |
| --- | --- | --- |
|  Integer | Yes | Yes |

This is the ID of the turn with which the current weather started on. Will be null if the weather has not changed since the start of the game.

### "weather_type"
| Type: | Can Be Null: | Changes Per Turn |
| --- | --- | --- |
|  String | No | No |

Known Values: "Clear", "Rain", "Snow" or "Random".

This is the base weather for the entire game. For the weather of the current turn, look at [#"weather"]()

If set to "Clear", "Rain" or "Snow" then the weather will always be the specified type. (Unless changed by a COP)

If set to "Random", it will follow general random weather rules.

### "win_condition"

| Type: | Can Be Null: | Changes Per Turn |
| --- | --- | --- |
|  String? | Yes | No? |

[Not Confirmed]

Unknown, and probably unused? Was likely an older method of specifying the win condition.

# Players
See [Reading the Players Section of a Replay](Reading the Players Section of a Replay).

# Units
[Not Done Yet]

# Buildings
[Not Done Yet]