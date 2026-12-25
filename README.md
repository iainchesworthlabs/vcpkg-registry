# vcpkg registry for iclforge

This [vcpkg](https://vcpkg.io) registry has one port: [iclforge](https://github.com/iainchesworthlabs/iclforge), a library that encodes and decodes AC-3, E-AC-3, AC-4 and TrueHD.

## Use it

Put a `vcpkg-configuration.json` file beside the `vcpkg.json` file of your project:

```json
{
  "default-registry": {
    "kind": "builtin",
    "baseline": "<a commit of microsoft/vcpkg>"
  },
  "registries": [
    {
      "kind": "git",
      "repository": "https://github.com/iainchesworthlabs/vcpkg-registry",
      "baseline": "<the newest commit of this repository>",
      "packages": ["iclforge"]
    }
  ]
}
```

Then add the package to `vcpkg.json`. The features are optional:

```json
{
  "dependencies": [
    { "name": "iclforge", "features": ["ac4", "truehd"] }
  ]
}
```

In CMake:

```cmake
find_package(iclforge CONFIG REQUIRED)
target_link_libraries(main PRIVATE iclforge::ac3)
```

`ports/iclforge/usage` has the full list of features and targets. The library needs a C++23 compiler.

## Update it

Do not edit the version files. `tools/release/update_vcpkg_registry.py` in the iclforge repository writes them for each release.
