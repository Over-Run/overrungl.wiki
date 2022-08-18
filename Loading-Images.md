Sometimes we need to load images, for example creating a textures. There are 2 methods to do it.

# Using STB (TODO)

Using STB to load images is very easy.

```java
try (var session = MemorySession.openShared()) {
    var pw = session.allocate(ValueLayout.JAVA_INT);
    var ph = session.allocate(ValueLayout.JAVA_INT);
    var pc = session.allocate(ValueLayout.JAVA_INT);
    var img = STBImage.load("Local.png", pw, ph, pc, STBI_rgb_alpha);
    GL10C.texImage2D(..., img);
    STBImage.free(img);
}
```

# Using `BufferedImage` (Not Recommended)

Using `BufferedImage` to load images on classpath is more easy than STB, but seems like slower.

**Note**: It’s default little-endian in C, so if you pass RGBA type to C functions, the array must be order in ABGR.

```java
// Get input stream
try (var is = ClassLoader.getSystemResource("Classpath.png")) {
    var img = ImageIO.read(is);
    // ---
    // 1. GL_RGBA
    int[] arr = img.getRGB(0, 0, w, h, new int[w * h], 0, w);
    // Convert to ABGR
    for (int i = 0; i < arr.length; i++) {
        int a = arr[i] >> 24 & 0xff;
        int r = arr[i] >> 16 & 0xff;
        int g = arr[i] >> 8 & 0xff;
        int b = arr[i] & 0xff;
        arr[i] = a << 24 | b << 16 | g << 8 | r;
    }
    GL10C.texImage2D(..., GL_RGBA, arr);
    // ---
    // 2. GL_BGRA
    int[] arr = img.getRGB(0, 0, w, h, new int[w * h], 0, w);
    // Required order is ARGB so no need to re-order
    GL10C.texImage2D(..., GL_BGRA, arr);
}
```
