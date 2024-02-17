The library loader first find the shared library from path `${overrungl.natives}/basename.suffix`.

If shared library not found local, find it in jar with path
`moduleName/osFamilyName/nativeArch/basename.suffix` and extract it
to `${java.io.tmpdir}/overrungl${user.name}/basename-version.suffix`.

OS family names:

- `linux`
- `macos`
- `windows`

# Modules

|      | Module Name | Basename |
|------|-------------|----------|
| GLFW | glfw        | glfw3    |
| NFD  | nfd         | nfd      |
| STB  | stb         | stb      |

The artifact id of these native libraries are `io.github.over-run:overrungl-<moduleName>:[overrunglVersion]:natives-<classifier>`.

## Supported Architectures

| Name          | &lt;classifier&gt; |
|---------------|--------------------|
| Linux x64     | linux              |
| Linux arm32   | linux-arm32        |
| Linux arm64   | linux-arm64        |
| macOS x64     | macos              |
| macOS arm64   | macos-arm64        |
| Windows x64   | windows            |
| Windows arm64 | windows-arm64      |


| Module/Arch        | Linux x64 | Linux arm32 | Linux arm64 | macOS x64 | macOS arm64 | Windows x64 | Windows arm64 |
|--------------------|:---------:|:-----------:|:-----------:|:---------:|:-----------:|:-----------:|:-------------:|
| GLFW               |     Y     |      N      |      Y      |     Y     |      Y      |      Y      |       N       |
| Native File Dialog |     Y     |      Y      |      Y      |     Y     |      Y      |      Y      |       Y       |
| STB                |     Y     |      Y      |      Y      |     Y     |      Y      |      Y      |       Y       |
