The library loader first find the shared library from path `${overrungl.natives}/basename.suffix`.

If shared library not found local, find it in jar with path
`moduleName/osFamilyName/${nativeArch}/basename.suffix` and extract it
to `${java.io.tmpdir}/overrungl${user.name}/basename-version.suffix`.

OS family names:

- `windows`
- `linux`
- `macos`

# Modules

|      | Module Name | Basename | Version |
|------|-------------|----------|---------|
| GLFW | glfw        | glfw3    | 3.3.9.0 |
| NFD  | nfd         | nfd      | 0.1.0.0 |
| STB  | stb         | stb      | 0.1.0.2 |

The artifact id of these native libraries is `io.github.over-run:overrungl-<moduleName>:[overrunglVersion]:natives-<classifier>`.

## Supported Architectures

The `<classifier>` is in the brackets.

| Module/Arch | Linux x64 (linux) | Linux ARM32 (linux-arm32) | Linux ARM64 (linux-arm64) | macOS x64 (macos) | macOS ARM64 (macos-arm64) | Windows x64 (windows) | Windows ARM64 (windows-arm64) |
|-------------|:-----------------:|:-------------------------:|:-------------------------:|:-----------------:|:-------------------------:|:---------------------:|:-----------------------------:|
| GLFW        |         Y         |             N             |             Y             |         Y         |             Y             |           Y           |               N               |
| NFD         |         Y         |             Y             |             Y             |         Y         |             Y             |           Y           |               Y               |
| STB         |         Y         |             Y             |             Y             |         Y         |             Y             |           Y           |               Y               |

