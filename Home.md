Terrain Horizons is an API for putting together highly capable terrain generators. It is intended to be used with Cubic Chunks. It has a crust ranging from a height of 1024 blocks to -64 blocks. The intended sea level is 0 but can be anything else. There are two mantle layers reaching 256 additional blocks down. The lower limit for block placement currently is -1024.

## Current set of capabilities
_See [Project Architecture](https://github.com/GTNewHorizons/TerrainHorizons/wiki/Project-Architecture) for a technical overview of the API._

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
There will eventually be dedicated pages for all the big features explaining them in more detail both on a technical level and with images to provide good examples.

### API improvements
- [Improvements to the underground part of terrain generation](https://github.com/GTNewHorizons/TerrainHorizons/wiki/Better-underground)
- [More advanced terrain distribution with continents and other huge formations](https://github.com/GTNewHorizons/TerrainHorizons/wiki/Pregeneration)
- [Detach biomes from terrain](https://github.com/GTNewHorizons/TerrainHorizons/wiki/Terrain-preset-rework)
