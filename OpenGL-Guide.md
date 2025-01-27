## Functions

The OpenGL module does not use static but instance methods to invoke functions. An instance is required to be constructed before the methods could be invoked.

To obtain such instance, simply use `new`.

```java
void main() {
    var gl = new GL(GLFW::glfwGetProcAddress);
}
```
