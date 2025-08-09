You may load your own symbol lookup with `*Library::useLookup`.

## Example

This loads GLFW from LWJGL 3.

```java
GLFWLibrary.useLookup(name -> {
    long address = org.lwjgl.glfw.GLFW.getLibrary().getFunctionAddress(name);
    // return empty for unsupported functions
    return address != 0 ? Optional.of(MemorySegment.ofAddress(address)) : Optional.empty();
});
// OverrunGL methods
GLFW.glfwInit();
GLFW.glfwTerminate();
```
