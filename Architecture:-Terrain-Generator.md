A terrain generator is used to turn the instructions of a terrain preset into actual terrain inside a dimension. The entire process is steered by the `CubicChunkProviderTH` class which makes use of many other classes to create the desired terrain.

<img width="453" height="543" alt="Terrain-Generator drawio(1)" src="https://github.com/user-attachments/assets/7c9d27fa-7145-4807-8184-81bf5601424e" />

### ChunkProvider
Minecraft's `ChunkProvider` pipeline is used to first generate the terrain and then place features onto generated chunks.

### Cube provider
TerrainHorizons uses Cubic Chunks which builds chunks from 16x16x16 cubes. The method `provideCube` is responsible for creating new cubes and generating the correct type of terrain in them. There is a single crust layer and two mantle layers below it.

### Crust generator
Generates the surface of the world. More information can be found [here](https://github.com/GTNewHorizons/TerrainHorizons/wiki/Architecture:-Crust-Generator).

### Mantle generator
Generates a floor and ceiling heightmap to create huge caves. Different types of caves can be defined for the floor and ceiling of a mantle layer. These caves overlap either with the crust or a different mantle layer. Only a single filler block is supported right now per mantle layer.