Use this procedure to make the SDK for NAIM CLI on Linux x86-64.

1. If you build the SDK for NAIM CLI, check out the NAIM Core commit in the [CLI library lock](https://github.com/Chainzano/naim-cli/blob/main/library.lock.json).
2. Install GCC 13, CMake, Ninja, and the dependencies in the [build instructions](https://github.com/Chainzano/naim-core#build-the-linux-sdk). Prepare vcpkg and set `VCPKG_ROOT` to its checkout directory.
3. From the NAIM Core repository, configure and build the package.

```bash
cmake -S . -B build-sdk -G Ninja -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_TOOLCHAIN_FILE="$VCPKG_ROOT/scripts/buildsystems/vcpkg.cmake" \
  -DVCPKG_TARGET_TRIPLET=x64-linux -DNAIM_ENABLE_LLAMA_RUNTIME=OFF \
  -DNAIM_ENABLE_VOICE_MODULE=OFF -DNAIM_ENABLE_CEF_BROWSING=OFF
cmake --build build-sdk --target naim-package --parallel 8
```

4. Run the package consumer test. If it passes, pack the SDK.

```bash
ctest --test-dir build-sdk -R '^naim-package-consumer$' --output-on-failure
scripts/release/pack-library.sh build-sdk build-sdk/packed
```

5. Pass `build-sdk/packed` to the [NAIM CLI build](https://github.com/Chainzano/naim-cli/wiki/Build-from-source) and use the same compiler.
