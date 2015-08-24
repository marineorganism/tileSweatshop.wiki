This is subject to change, but my initial plan for the commandline interface is
as follows:

`tilesetCreate tileWidth tileHeight filename` Creates a new tileset
file called 'filename' with tiles of 'tileWidth' width and 'tileHeight' height.

`tileSweatshop filename` opens the graphical editor for the tileset
called 'filename'.

`tilesetExport in out` converts the file 'in' to the picture
file 'out'.

`mapCreate name` creates a new map file called 'name'.

`mapSweatshop name` opens the graphical editor for the map called
'name'.

There is no exportMap command, since this will be different for each game and
users will have to write one of these themselves.