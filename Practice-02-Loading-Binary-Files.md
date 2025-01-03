We can load binary files into `MemorySegment` and manage them with `Arena`.

See [IOUtil.java](https://github.com/Over-Run/overrungl/blob/main/modules/samples/src/test/java/overrungl/demo/util/IOUtil.java) for more infomation.

## Example

```java
try (var is = ClassLoader.getSystemResourceAsStream("path")) {
    var seg = arena.allocateFrom(JAVA_BYTE, is.readAllBytes());
    // use the data...
}
```
