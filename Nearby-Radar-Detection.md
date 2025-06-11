Radar Detection works much the same way [[Storm Detection|Nearby Storm Detection]] does, with the additional requirement of a `Level` parameter

You can detect radars within a certain radius of either a `BlockPos` or `ChunkPos`

```java
// Assuming you have a Level called level

// Gets all of the radars within 2048 blocks of (0, 0, 0)
Set<BlockPos> radarsNearBlockPos = NearbyRadars.radarsNearBlock(level, BlockPos.ZERO, 2048);

// Gets all of the radars within 1024 blocks of the center of the [0, 0] chunk
Set<BlockPos> radarsNearChunkPos = NearbyRadars.stormsNearChunk(level, ChunkPos.ZERO, 1024);
```

There are also helper methods to run a `Consumer` for each `BlockPos`, called by `#forRadarNearBlock` and `#forRadarNearChunk` respectively