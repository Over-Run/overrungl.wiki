The pointer type of method parameters are all converted to `MemorySegment`.

# Access and Assign

No-`const` pointer types can be assigned from native functions. We overload it to array type.

```java
// C: void load(int* result)
void load(MemorySegment result);
void load(SegmentAllocator allocator, int[] result) {
    MemorySegment seg = allocator.allocate(JAVA_INT);
    load(seg);
    result[0] = seg.get(JAVA_INT, 0);
}
```

This also applied to array in C.

```java
// C: void get(int* results);
void get(MemorySegment results);
void get(SegmentAllocator allocator, int[] results) {
    // we use external libraries
    MemorySegment seg = Marshal.marshal(allocator, result);
    get(results);
    Unmarshal.copy(seg, results);
}
```

For `const` array type, simply allocate an array.

```java
// C: void set(int* const values);
void set(MemorySegment values);
void set(SegmentAllocator allocator, int[] values) {
    set(allocator.allocateArray(JAVA_INT, values));
}
```
