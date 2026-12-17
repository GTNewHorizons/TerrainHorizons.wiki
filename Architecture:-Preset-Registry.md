Presets are registered in a custom WorldProvider and added to a dimension in order to generate in said dimension. The dimension registering process takes place inside the `DimensionRegistry` class.

<img width="320" height="319" alt="Preset-Registry drawio" src="https://github.com/user-attachments/assets/424285b5-8811-4480-8ed4-90ea8a52ef95" />

### Dimension preset
A properly defined preset is needed in order to set up the desired dimension. More information can be found at [Preset Creation](https://github.com/GTNewHorizons/TerrainHorizons/wiki/Architecture:-Preset-Creation).

### WorldProviderTH
Minecraft WorldProvider with extended functionality for handling TerrainHorizons dimensions. Holds general dimension properties such as the sky, cloud coverage, fog, and other global features. It also holds the data from a terrain generation preset which was fed into it.

### Dimension ID finder
Automatically picks available IDs for dimensions to avoid ID conflicts.

### DimensionManager
Forge class responsible for registering the dimension. It first assigns a WorldProvider to the correct dimension ID and registers a dimension under the same ID afterwards.