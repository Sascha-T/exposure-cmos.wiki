This block has an inventory of exactly one item and accepts any (not-"stacked") photograph item.

It exposes:
* `isPresent(): boolean` Checks if there is a photograph item in the container.
* `getIdentifier(): (boolean, string | nil)` Gets the identifier of this photograph.
* `getPhotographer(): (boolean, string | nil, string | nil)` Gets the photographer, boolean is success state, first string is UUID, second is username
* `getType(): (boolean, string)` Returns the film type 
* `getEntities(): (boolean, Entity...)` Returns entities present in the picture
* `getExtraData(): (boolean, ExtraData)` Returns a lot of extra data. Not to be further elaborated upon. See `de.saschat.cmos.util.ExtraDataTizer`
* `getData(): (true, string, (int, int), string) | (false, nil)` Returns the palette id, size and data in order.

`Entity` consists of `{id: string, name: string, distance: string, pos: (int, int, int)}`

This peripheral emits 2 events.
* `digitizer_empty (side: string)` when the picture is removed
* `digitizer_new(side: string)` when a picture is placed