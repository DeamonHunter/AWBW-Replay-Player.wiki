This is a subsection of [Reading a Turn Data Replay File](Reading-a-Turn-Data-Replay-File) concerning the "players" section of a replay.

# Helpful Notes
- Every player has 2 IDs, which will be referred to as follows:
  - AWBWUserID: The ID of the user across the whole website.
  - PlayerID: The ID of the user for this particular game.
- The Values are listed in Alphabetical order and won't reflect when you would receive them.
- Any section containing `[Not Confirmed]` is generally speculation and may not be entirely correct.

# Reading Players

When attempting to read the players section of a turn, you should expect the following:
```
a:[playerCount]{i:0;O:10:"awbwPlayer":[attributeCount]{... Contents of player 0 ...}i:1;O:10:"awbwPlayer":[attributeCount]{... Contents of player 1 ...} ... }
```

The information contained in one player object, does not reflect any other player.

# Base Values
### "accept_draw"
| Type: | Can Be Null: | Changes Per Turn |
| --- | --- | --- |
|  Integer | No | Yes |

Whether or not the player has accepted for a draw to occur. If all players say yes, a draw happens.

Note: Due to turn information being taken at the start of a turn, this is not a reliable way of seeing if a game is drawn, as AWBW does not update this for the last turn.

### "aet_count"

| Type: | Can Be Null: | Changes Per Turn |
| --- | --- | --- |
|  Integer | No | Yes |

The amount of time (in seconds) the player has left at the start of the turn, before the player would automatically end their turn. Not to be confused with ["turn_clock"](#"turn_clock"), which is the time left until the game is forfeited.

### "countries_id"
| Type: | Can Be Null: | Changes Per Turn |
| --- | --- | --- |
|  Integer | No | No |

This is the ID of the country that the player is playing as.

The possible values are:
```
1 - Orange Star
2 - Blue Moon
3 - Green Earth
4 - Yellow Comet
5 - Black Hole
6 - Red Fire
7 - Grey Sky
8 - Brown Desert
9 - Amber Blaze
10 - Jade Sun
16 - Cobalt Ice
17 - Pink Cosmos
19 - Teal Galaxy
20 - Purple Lightning
21 - Acid Rain
22 - White Nova
```
Note: There is no country for ids: 11, 12, 13, 14, 15 and 18.

### "co_id"
| Type: | Can Be Null: | Changes Per Turn |
| --- | --- | --- |
|  Integer | No | Yes |

This is the ID of the CO that the player is playing as. This value can change when a player swaps the active Tag CO. Tag COs are under ["tags_co_id"](#"tags_co_id").

The possible values are:
```
1 - Andy
2 - Grit
3 - Kanbei
5 - Drake
7 - Max
8 - Sami
9 - Olaf
10 - Eagle
11 - Adder
12 - Hawke
13 - Sensei
14 - Jess
15 - Colin
16 - Lash
17 - Hachi
18 - Sonja
19 - Sasha
20 - Grimm
21 - Koal
22 - Jake
23 - Kindle
24 - Nell
25 - Flak
26 - Jugger
27 - Javier
28 - Rachel
29 - Sturm
30 - Von Bolt
31 - No Active CO
```
Note: There is no CO for ids: 4, 6.

### "co_image"
| Type: | Can Be Null: | Changes Per Turn |
| --- | --- | --- |
|  String | No | Yes |

This is the path to the image of the CO that the player is currently using.

### "co_power"
| Type: | Can Be Null: | Changes Per Turn |
| --- | --- | --- |
|  Integer | No | Yes |

This is the player's current amount of power.

For the tag version, see ["tags_co_power"](#"tags_co_power").

Note: This value is multiplied by 10, compared to the shown value, to allow the last digit for fractional value.

### "co_power_on"
| Type: | Can Be Null: | Changes Per Turn |
| --- | --- | --- |
|  String | No | Yes |

This is the player's currently active power. Can be either `S` (Super), `Y` (Normal) or `N` (No active power).

### "co_max_power"
| Type: | Can Be Null: | Changes Per Turn |
| --- | --- | --- |
|  Integer | Yes | Yes |

This is the power needed in order to active the COs Normal Power. This can be null if the CO has no Normal Power. 

This value can change after a player uses a power, or swaps to a Tag CO.

For the tag version, see ["tags_co_max_power"](#"tags_co_max_power").

Note: This value is multiplied by 10, compared to the shown value, to allow the last digit for fractional value.

### "co_max_spower"
| Type: | Can Be Null: | Changes Per Turn |
| --- | --- | --- |
|  Integer | Yes | Yes |

This is the power needed in order to active the COs Super Power. This can be null if the CO has no Super Power.

This value can change after a player uses a power, or swaps to a Tag CO.

For the tag version, see ["tags_co_max_spower"](#"tags_co_max_spower").

Note: This value is multiplied by 10, compared to the shown value, to allow the last digit for fractional value.

### "email"
| Type: | Can Be Null: | Changes Per Turn |
| --- | --- | --- |
|  String | Yes | No? |

[Not Confirmed]

This is likely the email being used by the player. Seems to always be null.

### "emailpress"
| Type: | Can Be Null: | Changes Per Turn |
| --- | --- | --- |
|  String | Yes | No? |

[Not Confirmed]

This is likely to do with the email being used by the player. Seems to always be null.

### "eliminated"

| Type: | Can Be Null: | Changes Per Turn |
| --- | --- | --- |
|  Bool | No | Yes |

Whether the player has been eliminated from the game.

Note: This only reflects the players status at the start of a turn.

### "funds"

| Type: | Can Be Null: | Changes Per Turn |
| --- | --- | --- |
|  Integer | No | Yes |

The amount of funds the player has at their disposal at the start of their turn. 

Note: Starting funds is not added to the players funds, until the players first turn.

### "games_id"

| Type: | Can Be Null: | Changes Per Turn |
| --- | --- | --- |
|  Integer | No | No |

The id of the game (replay) that the player is playing in. (Likely redundant.)

### "id"

| Type: | Can Be Null: | Changes Per Turn |
| --- | --- | --- |
|  Integer | No | No |

The ID of the player for this replay. Not to be confused with ["users_id"](#"users_id"), which is the ID of the player for AWBW.

### "interface"

| Type: | Can Be Null: | Changes Per Turn |
| --- | --- | --- |
|  String | No | Yes |

[Not Confirmed]

What interface the player was currently using in that turn. `Y` seems to be the old interface, while `N` is the new interface.

### "last_read"

| Type: | Can Be Null: | Changes Per Turn |
| --- | --- | --- |
|  String | Yes | Yes? |

[Not Confirmed]

The last time the player has read messages. Seems to always be null.

### "last_read_broadcasts"

| Type: | Can Be Null: | Changes Per Turn |
| --- | --- | --- |
|  String | Yes | Yes? |

[Not Confirmed]

The last time the player has read broadcasts. Seems to always be null.

### "order"

| Type: | Can Be Null: | Changes Per Turn |
| --- | --- | --- |
|  Integer | No | No |

This is the index at which the player takes their turn. This is typically in the order of country id, see ["country_id"](#"country_id") for more info on which country ID is to what country.

### "signature"

| Type: | Can Be Null: | Changes Per Turn |
| --- | --- | --- |
|  String | Yes | Yes? |

[Not Confirmed]

The players signature. Seems to always be null.

### "tags_co_id"
| Type: | Can Be Null: | Changes Per Turn |
| --- | --- | --- |
|  Integer | Yes | Yes |

This is the ID of the Tag CO that the player is playing as. A null value means there is no Tag CO. This value can change when a player swaps the active Tag CO.

Normal COs are under ["co_id"](#"co_id"). Please refer to that for the ID's.

### "tags_co_power"
| Type: | Can Be Null: | Changes Per Turn |
| --- | --- | --- |
|  Integer | No | Yes |

This is the player's current amount of power for the Tag CO.

For the tag version, see ["co_power"](#"co_power").

Note: This value is multiplied by 10, compared to the shown value, to allow the last digit for fractional value.

### "tags_co_max_power"
| Type: | Can Be Null: | Changes Per Turn |
| --- | --- | --- |
|  Integer | Yes | Yes |

This is the power needed in order to active the COs Normal Power. This can be null if the CO has no Normal Power, or has no Tag CO.

This value can change after a player uses a power, or swaps to a Tag CO.

For the normal version, see ["co_max_power"](#"co_max_power").

Note: This value is multiplied by 10, compared to the shown value, to allow the last digit for fractional value.

### "tags_co_max_spower"
| Type: | Can Be Null: | Changes Per Turn |
| --- | --- | --- |
|  Integer | Yes | Yes |

This is the power needed in order to active the COs Super Power. This can be null if the CO has no Super Power, or has no Tag CO.

This value can change after a player uses a power, or swaps to a Tag CO.

For the normal version, see ["co_max_spower"](#"co_max_spower").

Note: This value is multiplied by 10, compared to the shown value, to allow the last digit for fractional value.

### "team"

| Type: | Can Be Null: | Changes Per Turn |
| --- | --- | --- |
|  String | No | No |

This is the team that the player is on. There are two main cases for this:

- If this is a team game, this will be one of the following: "A", "B", "C", "D", "E", "F", "G" or "H"
- If not, this will be the ["id"](#"id") of the player, stored as a string. (i.e. If the "id" is `123456` this will be `"123456"`.

### "turn"

| Type: | Can Be Null: | Changes Per Turn |
| --- | --- | --- |
|  String | Yes? | No? |

[Not Confirmed]

Unknown value. Likely a holdover from previous versions.

### "turn_start"

| Type: | Can Be Null: | Changes Per Turn |
| --- | --- | --- |
|  String | No | Yes |

The time at which the turn started.

### "turn_clock"

| Type: | Can Be Null: | Changes Per Turn |
| --- | --- | --- |
|  Integer | Yes | Yes |

The amount of time (in seconds) the player has left at the start of the turn, before the player forfeits the game. Null if there is no timer. Not to be confused with ["aet_count"](#"aet_count"), which is the time left until the turn is ended.

### "uniq_id"

| Type: | Can Be Null: | Changes Per Turn |
| --- | --- | --- |
|  String | Yes | Yes? |

[Not Confirmed]

Unknown value. Maybe to do with Discord ID's? This value is mostly null, but does appear sometimes.

### "users_id"

| Type: | Can Be Null: | Changes Per Turn |
| --- | --- | --- |
|  Integer | No | No |

The ID of the player for this replay. Not to be confused with ["id"](#"id"), which is the ID of the player for AWBW.

[Not Done Yet]