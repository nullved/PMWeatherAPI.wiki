To detect nearby storms, you can utilize the `Storms` class

You can detect storms within a certain radius for both a `BlockPos` and a `ChunkPos`

```java
// Assuming you have a Level called level

// Gets all of the storms within 2048 blocks of (0, 0, 0)
List<Storm> stormsNearBlockPos = Storms.get(level).stormsNearBlock(BlockPos.ZERO, 2048);

// Gets all of the storms within 1024 blocks of the center of the [0, 0] chunk
List<Storm> stormsNearChunkPos = Storms.get(level).stormsNearChunk(ChunkPos.ZERO, 1024);
```

There are also helper methods to run a `Consumer` for each `Storm`, called by `#forStormNearBlock` and `#forStormNearChunk` respectively