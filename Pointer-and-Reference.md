The pointer type of parameters are all converted to `Addressable`.

# Access and Assign

No-`const` pointer types can be assigned from native functions. We overload it to array type.

```java
// C: void load(int* result)
void load(Addressable result);
void load(int[] result) {
  try (MemorySession session = openShared()) {
    MemorySegment seg = session.allocate(JAVA_INT);
    load(seg);
    result[0] = seg.get(JAVA_INT, 0);
  }
}
```

This also applied to array in C.

```java
// C: void get(int* results);
void get(Addressable results);
void get(int[] results) {
  try (MemorySession session = openShared()) {
    MemorySegment seg = session.allocateArray(JAVA_INT, results/* .length */);
    get(results);
    for (int i = 0; i < results.length; i++)
      results[i] = seg.getAtIndex(JAVA_INT, i);
  }
}
```
