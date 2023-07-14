# Why OverrunGL

OverrunGL has higher performance than LWJGL 3, because we use the FFM API. You can also use a larger memory space.

# Migrating

This page introduced how to migrate to OverrunGL.

## Supported Bindings

Before migrating, please make sure that you only used the supported bindings for OverrunGL. You _might_ also want to add the unsupported bindings yourself, but it is not recommended.

## JDK Requirements

OverrunGL requires at least JDK 21 (Currently), and you need to enable the preview features.

## Moving Dependencies

We have similar artifact identifiers to LWJGL 3, just rename `lwjgl` to `overrungl` like this below.

```groovy
dependencies {
    //implementation platform("org.lwjgl:lwjgl-bom:3.0.0")
    implementation platform("io.github.over-run:overrungl-bom:+")
    // others same
}
```

### Installing Natives

Check the [Installing Natives](Installing-Natives) page.

## Moving Classes

There are some major changes of invoking native functions. Please check the [Basic](Basic) page.
