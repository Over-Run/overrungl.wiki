This starting program uses JDK 22.  
It creates a window with sky blue background color using GLFW and OpenGL.
You can use the [customizer](https://over-run.github.io/overrungl-gen/).

```java
import overrun.marshal.Unmarshal;
import overrungl.glfw.GLFW;
import overrungl.glfw.GLFWCallbacks;
import overrungl.glfw.GLFWErrorCallback;
import overrungl.opengl.GL;
import overrungl.opengl.GLLoader;

import java.lang.foreign.MemorySegment;
import java.util.Objects;

/**
 * Hello world
 *
 * @author You
 */
public final class HelloWorld implements AutoCloseable {
    private final GLFW glfw = GLFW.INSTANCE;
    /**
     * The window handle.
     */
    private MemorySegment window;
    /**
     * The OpenGL context.
     */
    private GL gl;

    public void start() {
        // Set up an error callback. The default implementation
        // will print the error message in System.err.
        GLFWErrorCallback.createPrint().set();

        // Initialize GLFW. Most GLFW functions will not work before doing this.
        // If you are using Kotlin, you can use the builtin check function
        if (!glfw.init()) throw new IllegalStateException("Failed to initialize GLFW");

        // Configure GLFW
        // optional, the current window hints are already the default
        glfw.defaultWindowHints();
        // the window will stay hidden after creation
        glfw.windowHint(GLFW.VISIBLE, false);
        // the window will be resizable
        glfw.windowHint(GLFW.RESIZABLE, true);

        // Create the window
        window = glfw.createWindow(300, 300, "Hello World!", MemorySegment.NULL, MemorySegment.NULL);
        if (Unmarshal.isNullPointer(window)) throw new IllegalStateException("Failed to create the GLFW window");

        // Set up a key callback. It will be called every time a key is pressed, repeated or released.
        glfw.setKeyCallback(window, (handle, key, _, action, _) -> {
            if (key == GLFW.KEY_ESCAPE && action == GLFW.RELEASE) {
                // We will detect this in the rendering loop
                glfw.setWindowShouldClose(handle, true);
            }
        });
        glfw.setFramebufferSizeCallback(window, (_, width, height) -> {
            // Resize the viewport
            if (gl != null) {
                gl.viewport(0, 0, width, height);
            }
        });

        // Get the resolution of the primary monitor
        var vidMode = glfw.getVideoMode(glfw.getPrimaryMonitor());
        if (vidMode != null) {
            // Get the window size passed to GLFW.createWindow
            var size = glfw.getWindowSize(window);
            // Center the window
            glfw.setWindowPos(
                window,
                (vidMode.width() - size.x()) / 2,
                (vidMode.height() - size.y()) / 2
            );
        }

        // Make the OpenGL context current
        glfw.makeContextCurrent(window);
        // Enable v-sync
        glfw.swapInterval(1);

        // Load OpenGL capabilities with GLFW.
        // The default loading function uses a forward compatible profile,
        // which cannot access deprecated and removed functions.
        gl = Objects.requireNonNull(GLLoader.load(GLLoader.loadFlags(glfw::getProcAddress)), "Failed to load OpenGL");
        initGL(gl);

        // Make the window visible
        glfw.showWindow(window);

        run();
    }

    private void initGL(GL gl) {
        // Set the clear color
        gl.clearColor(0.4f, 0.6f, 0.9f, 1.0f);
    }

    public void run() {
        // Run the rendering loop until the user has attempted to close
        // the window or has pressed the ESCAPE key.
        while (!glfw.windowShouldClose(window)) {
            // Poll for window events. The key callback above will only be
            // invoked during this call.
            glfw.pollEvents();
            render(gl);
        }
    }

    private void render(GL gl) {
        // clear the framebuffer
        gl.clear(GL.COLOR_BUFFER_BIT | GL.DEPTH_BUFFER_BIT);
        // swap the color buffers
        glfw.swapBuffers(window);
    }

    @Override
    public void close() {
        // Free the window callbacks and destroy the window
        GLFWCallbacks.free(window);
        glfw.destroyWindow(window);

        // Terminate GLFW and remove the error callback
        glfw.terminate();
        glfw.setErrorCallback(null);
    }

    public static void main(String[] args) {
        try (HelloWorld helloWorld = new HelloWorld()) {
            helloWorld.start();
        }
    }
}
```