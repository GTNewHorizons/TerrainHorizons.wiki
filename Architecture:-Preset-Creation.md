Presets are a large set of instructions for the terrain generator. Below is a simple diagram to show the preset creation pipeline.

<img width="534" height="302" alt="TH-Preset-Creation drawio(1)" src="https://github.com/user-attachments/assets/bbab5d5a-f62c-4839-8296-7ff4b46f4ad7" />

### Dimension preset
A dimension preset is a single class holding the instructions for generating the terrain (see Testia as a test world example). It contains a single method accessed by a registry with the name `configureWorldProvider(WorldProviderBuilder builder)`.

### Geologic regions
A geologic region defines the terrain shape, ocean presence, caves, and its rock and soil types. The terrain of different regions gets blended at the edges to ensure smooth transitions. These regions (currently) only exist in the crust layer.

### Adjacency matrix
The adjacency matrix places geologic regions into a grid which is used to determine which regions can generate next to specific other regions. This system is only a basic placeholder before pregeneration gets added.

### Dimension attributes
Attributes are added into a new `DimensionTH` object. This includes the name and mantle generation rules.