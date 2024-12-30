# Why OverrunGL

OverrunGL uses the FFM API and developers are usually safe to play with the memory.
You can also use a larger memory space (expanding to `long` range).

# Migrating

This page introduced how to migrate to OverrunGL.

## Supported Bindings

Before migrating, you should make sure that you used only the supported bindings for OverrunGL.

If you are interested in adding your own binding,
you can fork this repository and [ask for help](https://github.com/Over-Run/overrungl/discussions).

## JDK Requirements

OverrunGL requires at least JDK 22 (current), and you need to enable the preview features.

## Moving Dependencies

Use the [customizer](https://over-run.github.io/overrungl-gen/) and select the modules you need.

## Moving Usages

There are some major changes of invoking native functions. Please check the [Basic](Basic) page.
