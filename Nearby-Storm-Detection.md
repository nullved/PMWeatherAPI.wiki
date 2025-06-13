Nearby Storm Detection works much the same way [[Nearby Radar Detection]] does.
You can detect storms within a certain radius of either a `BlockPos` or `ChunkPos`

To get nearby storms, you first need a `NearbyStorms` instance, which you can obtain like such:
```java
// Assuming you have a level with type ResourceKey<Level> or Level
NearbyStorms storms = NearbyStorms.get(level);

// If you are on the client-side, use this instead
NearbyStorms stormsClient = NearbyStorms.client();
```

Then, you can use your `NearbyStorms` instance:

```java
// Gets all of the storms within 2048 blocks of (0, 0, 0)
List<Storm> stormsNearBlockPos = storms.stormsNearBlock(BlockPos.ZERO, 2048);

// Gets all of the storms within 1024 blocks of the center of the [0, 0] chunk
List<Storm> stormsNearChunkPos = storms.stormsNearChunk(ChunkPos.ZERO, 1024);
```

There are also helper methods to run a `Consumer` for each `Storm`, called by `#forStormNearBlock` and `#forStormNearChunk` respectively