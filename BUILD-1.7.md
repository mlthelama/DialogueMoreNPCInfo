# Building for Skyrim SE/AE 1.7.x

Skyrim 1.7.x (e.g. 1.7.104) uses a new Address Library v5 format. Rebuilding **Dialogue More NPC Info**
against **CommonLibSSE-NG 13.1.0** adds native 1.7.x (SKSE 2.3.x) compatibility.

Changes on this branch:

- `CMakeLists.txt`: optional `DMNI_COMMONLIB_ROOT` to build against a CommonLibSSE-NG 13.1.0 source
  checkout with C++23, keeping the default vcpkg build unchanged when unset.
- `src/main.cpp`: update `SKSE::PluginVersionData` to CommonLibSSE-NG 13.1 API (`UsesAddressLibrary()`,
  `UsesNoStructs()`), replace removed `SKSEAPI` macro with `__cdecl`, and pass `false` to
  `SKSE::Init(a_skse, false)` to preserve the custom spdlog sink.
- `src/hook/dialoguemenu.h` & `src/scaleform/menu/dialogueinfomenu.h`: use runtime-safe
  `RE::VTABLE_DialogueMenu[0]` instead of the hardcoded AE Address Library ID (`215255`), make
  `process_message_hook`/`advance_movie_hook` static, and drop `const` on `std::va_list` in
  `LogMessageVarg` for `clang-cl` `va_copy` compatibility.
- `cmake/cross/directxtkConfig.cmake`: header-only stand-in for `Microsoft::DirectXTK`.

## Cross-compiling on macOS/Linux (clang-cl + xwin), as used for the release DLL

```bash
TC=$PWD/CommonLibSSE-NG/cmake/toolchain-linux-clangcl.cmake
cmake -S DialogueMoreNPCInfo -B dmni-build -G Ninja -DCMAKE_BUILD_TYPE=Release \
      -DCMAKE_TOOLCHAIN_FILE=$TC -DXWIN_SYSROOT=$PWD/xwin-out \
      -DCMAKE_MSVC_RUNTIME_LIBRARY=MultiThreadedDLL \
      -DBUILD_TESTS=OFF -DENABLE_SKYRIM_VR=OFF \
      -DDMNI_COMMONLIB_ROOT=$PWD/CommonLibSSE-NG \
      -Dspdlog_DIR=$PWD/deps-install/lib/cmake/spdlog \
      -Ddirectxtk_DIR=$PWD/DialogueMoreNPCInfo/cmake/cross \
      -DDIRECTXTK_INCLUDE_DIR=$PWD/DirectXTK/Inc \
      -DRAPIDCSV_INCLUDE_DIRS=$PWD/rapidcsv/src \
      "-DCMAKE_CXX_FLAGS=-I$PWD/xbyak -I$PWD/simpleini"
cmake --build dmni-build
# -> dmni-build/DialogueMoreNPCInfo.dll
```

Tested live on Skyrim 1.7.104 with SKSE 2.3.1: loads (`loaded correctly`), installs `DialogueMenu`
vtable hooks, sinks input events, and registers `DialogueInfoMenu` cleanly.
