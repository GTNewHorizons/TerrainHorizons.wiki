The crust generator handles any terrain generation above a height of -64. Anything below this height is handled by the mantle generator instead. While the system currently runs on biomes, "geologic region" is already being used on this page.

<img width="722" height="381" alt="Crust Generator drawio" src="https://github.com/user-attachments/assets/9f135431-e35c-465d-9475-531809e11388" />

### Data fetching
Terrain generation is not hardcoded but instead relies on the biome in the location. There are plans to use an independent system for geologic regions instead. Same goes for the "biome" cave generation and 3D terrain.

### Block placement
A local heightmap is calculated and any blocks within its range are considered for placement. The heightmap is the result of geologic region blending alongside terrain modifiers which function independently from the distribution of geologic regions. Terrain modifiers can be used to control the presence of terrain shapes in a geologic region, leading to varied terrain within a region. Caves determine blocks which are skipped in the block placement process, leaving open space inside the terrain. Oceans can be used to fill any blocks which are both above the heightmap and below the specified sea level.