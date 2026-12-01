Having a single cave shape per geologic zone is very limiting. There are many different types of caves which can be found within the same region.

### How things can be improved
- The singular cave shape per geologic zone should be converted into an array with multiple cave shapes. How to efficiently handle them all is something which still needs to be figured out
- Groundwater is not supported. This is different from the sea level. The question however is if absolutely every cave should be flooded at a certain depth or if some are isolated enough to not be flooded
- Rock type strongly impacts cave formation. This means the API needs to allow for the addition of extra rules
- It should be possible for cave shapes to be affected by the terrain blending instead of sharply cutting off
- Height restrictions for cave shapes to prevent calculations where they are irrelevant