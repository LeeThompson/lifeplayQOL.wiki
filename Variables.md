**Quality Of Life**
> A LifePlay Module
-----

The module uses actor variables to track movement within a location and also, where possible, what building the Player is in since `getBuilding` is not available for the Player character.

The location values are floats (as integers) and, unfortunately, you'll need to consult a [[table|Tables]] for their meaning.


| Variable | Type | Description |
| -------- | -------- | -------- |
| `BUILDING_CURRENT` | Integer | Current Building |
| `BUILDING_PREVIOUS` | Integer | Previous Building |
| `BUILDING_LOCATION`     | Integer     | Current "Room"     |
| `BUILDING_PREVIOUS_LOCATION`     | Integer     | Previous "Room"  |


