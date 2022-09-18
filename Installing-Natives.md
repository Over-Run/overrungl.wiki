The library loader first find shared library from jar
with path `moduleName/osFamilyName/osArch/basename.suffix` and extract it
to `${java.io.tmpdir}/overrungl${user.name}/basename-version.suffix`.

If shared not found in jar, find it in `${overrungl.natives}/basename.suffix`.

# Modules

|      | Module Name | Basename | Version |
|------|-------------|----------|---------|
| GLFW | glfw        | glfw3    | 3.3.8   |
| STB  | stb         | stb      | 0.1.0   |
