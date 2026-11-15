Terrain Horizons is an API for putting together highly capable terrain generators. It is intended to be used with Cubic Chunks. It has a crust ranging from a height of 1024 blocks to -64 blocks. The intended sea level is 0 but can be anything else. There are two mantle layers reaching 256 additional blocks down. The lower limit for block placement currently is -1024.

## Current set of capabilities

### Terrain features
Terrain is assembled from a collection of terrain features which control a 2D heightmap. These features can be stacked on top of each other to create highly diverse terrain. Each biome gets full control over its terrain and each biome has its own set of terrain features.

### Oceans
Oceans are used to fill all spaces above the heightmap and below the specified sea level with a filler block. Oceans also have a seabed block and can have a different block on the surface. The ocean's surface can have big cracks of varying thickness and complexity.

### 3D terrain
It is possible to stack 3D terrain on top of the heightmap controlled by terrain features. The 3D terrain can have any desired shape.

### Biome blending
Terrain features and 3D terrain smoothly blend between biomes. There will be no sharp cutoffs as long as the terrain features and 3D terrain make use of a biome significance value. Said value determines how present a biome's terrain should be in a given location.

### Cave shapes
Each biome can have its own cave shape. It cuts air into the terrain with any desired shape. This can be used to create anything ranging from worm caves to a cave shape which cuts away most of the terrain to create floating islands. Cave shapes currently do not blend and just sharply cut off if the adjacent biome does not use the same cave shape.

### Terrain modifiers
Terrain modifiers allow for terrain variation within a biome. It can be used to have some terrain features and even 3D terrain only generate within some regions.

### Mantle layers
Below a height of -64, the crust ends and the mantle begins. It consists of a floor and ceiling divided by a huge and open cavernous interior. Floor and ceiling both use terrain features. There currently are two mantle layers directly below the crust, each being 128 blocks deep. Intermediary caves (controlled by a cave shape) connect the upper mantle to the crust and the lower mantle.

### Terrain population
Terrain gets populated after its shape has been fully generated. This population stage can be used to place small features like trees into the world and putting stalactites into caves.

## Future plans

### Wiki improvements
There will eventually be dedicated pages for all the big features explaining them in more detail both on a technical level and with images to provide good examples. The project's architecture will be represented with class diagrams and other useful visualizations to make it easier to keep track of everything and find room for improvement. The API improvements section should get dedicated pages too because a long collection of ideas is hard to read and keep track of.

### API improvements
Surface and soil blocks should be configurable to change according to the height. This change would also make the existing snow layer logic obsolete. Terrain modifiers need to be reworked into a more flexible system where any mod can add new modifiers for its dimension. Terrain features are hardcoded and need to be replaced by an object-oriented approach where new terrain features can be created as desired. It should be possible to have multiple cave shapes within the same layer of a biome but also more precise height restrictions for better performance. Cave shapes should get the ability to adapt to local biome significance. Biome distribution is quite limited right now, an API for more advanced biome distribution which is both flexible and highly customizable will be needed in the future.