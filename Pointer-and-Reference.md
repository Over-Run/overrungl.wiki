The pointer type of method parameters are all converted to `MemorySegment`.

# Access and Assign

No-`const` pointer types can be assigned from native functions.

```java
// C: void load(int* results)
void load(MemorySegment results);
void load(SegmentAllocator allocator, int[] results) {
    MemorySegment seg = MemoryUtil.allocArray(allocator, results);
    load(seg);
    MemoryUtil.copy(seg, results);
}
```

For `const` array type, simply allocate an array.

```java
// C: void set(int* const values);
void set(MemorySegment values);
void set(SegmentAllocator allocator, int[] values) {
    set(MemoryUtil.allocArray(allocator, values));
}
```
