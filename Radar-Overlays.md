Radar Overlays are used to render things on the radar. In this example, you will be creating an overlay like this that displays a gray dot at the location of storms.

You can view this example class [here](https://github.com/RealDarkStudios/PMWeatherAPI/blob/master/src/main/java/net/nullved/pmweatherapi/example/ExampleOverlay.java)

<img src="https://github.com/user-attachments/assets/06f76964-8118-46c0-9fcb-67e3a4b7efbf" width=50%>


To create a Radar Overlay, you first must create the method that will actually render the objects on the radar.
In this example, I have placed this method in a new `ExampleOverlay` class.

```java
public class ExampleOverlay {
    public static void render(BlockEntity blockEntity, float partialTicks, PoseStack poseStack, MultiBufferSource multiBufferSource,
                              int combinedLightIn, int combinedOverlayIn, BufferBuilder bufferBuilder) {
        // render code goes here
    }
}
```

The render method **must** have all the shown parameters

Next, we will write the actual code inside the render method:

```java
BlockPos pos = blockEntity.getBlockPos();
Storms.get(blockEntity.getLevel()).forStormNearBlock(pos, 2048,
    s -> renderStormMarker(bufferBuilder, s.position.add(-pos.getX(), -pos.getY(), -pos.getZ())));
```
In this case, I am deferring the render call to a `renderStormMarker` method (and normalizing the position to be relative to the radar):
```java
private static void renderStormMarker(BufferBuilder bufferBuilder, Vec3 relative) {
    float resolution = ClientConfig.radarResolution;
    Vector3f radarPos = relative.add(0.5, 0.5, 0.5).toVector3f().mul(3 / (2 * resolution)).div(2048, 0, 2048).div(1.0F / resolution, 0.0F, 1.0F / resolution);
    Vector3f topLeft = (new Vector3f(-1.0F, 0.0F, -1.0F)).mul(0.015F).add(radarPos.x, 0.005F, radarPos.z);
    Vector3f bottomLeft = (new Vector3f(-1.0F, 0.0F, 1.0F)).mul(0.015F).add(radarPos.x, 0.005F, radarPos.z);
    Vector3f bottomRight = (new Vector3f(1.0F, 0.0F, 1.0F)).mul(0.015F).add(radarPos.x, 0.005F, radarPos.z);
    Vector3f topRight = (new Vector3f(1.0F, 0.0F, -1.0F)).mul(0.015F).add(radarPos.x, 0.005F, radarPos.z);
    int color = 0xFF777777;
        
    bufferBuilder.addVertex(topLeft).setColor(color).addVertex(bottomLeft).setColor(color).addVertex(bottomRight).setColor(color).addVertex(topRight).setColor(color);
}
```

The actual rendering code for the dots mimics how PMWeather draws the red dot at the center of the radar.

After you write your render function, you must register it to `RadarOverlays` as such:
```java
RadarOverlays.registerOverlay(ResourceLocation.fromNamespaceAndPath(MODID, "example"), ExampleOverlay::render);
```

Viola! You have just created an overlay that will update on the radar!