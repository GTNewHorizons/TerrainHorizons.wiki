A terrain generator is used to turn the instructions of a terrain preset into actual terrain inside a dimension. The entire process is steered by the `CubicChunkProviderTH` class which makes use of many other classes to create the desired terrain.

<img width="453" height="543" alt="Terrain-Generator drawio(1)" src="https://github.com/user-attachments/assets/7c9d27fa-7145-4807-8184-81bf5601424e" />

### ChunkProvider
Minecraft's `ChunkProvider` pipeline is used to first generate the terrain and then place features onto generatet chunks.

### Cube provider
TerrainHorizons uses Cubic Chunks which builds chunks from 16x16x16 cubes. The method `provideCube` is responsible for creating new cubes and generating the correct type of terrain in them. There is a single crust layer and two mantle layers below it.

### Crust generator
Generates a heightmap, caves (if provided), and 3D terrain (if provided). Everything is determined by the geologic region (currently handled by biomes, will be reworked). Sharp edges are prevented using terrain blending. Soils, surfaces, and filler materials are generated according to the height of the block. Oceans are supported and can be made of any block at any height. 3D terrain is stacked on top of the heightmap and therefore gets "bent" by it. The ocean surface can also have cracks (might be reworked into a more general purpose system). Intermediary caves can generate at the bottom of the crust which connect to the mantle layer.

### Mantle generator
Generates a floor and ceiling heightmap to create huge caves. Different types of caves can be defined for the floor and ceiling of a mantle layer. These caves overlap either with the crust or a different mantle layer. Only a single filler block is supported right now per mantle layer.