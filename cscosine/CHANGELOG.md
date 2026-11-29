# Changelog of the cscosine fork of Catch2

## v3.16.1-cs.3 (to tag once third_party_base_libs has built it)

- Built at C++17 (`CMAKE_CXX_STANDARD` in `csCMakeProjectSetup.json`), the standard of the cscosine projects: the
  library has `StringMaker<std::string_view>` (with Clang 14, MSVC and AppleClang it was built at C++14, without it,
  and a test comparing `std::string_view` values did not link).

## v3.16.1-cs.2 (to tag once third_party_base_libs has built it)

- Our changes as a clean stack on upstream `v3.16.1`; the build is the same as cs.1.
- Upstream's `.github/` and `.gitignore` back as they are (Actions disabled on the repository instead).
- `cscosine/README.md`, this file.

## v3.16.1-cs.1

- Upstream 3.16.1, csCMake presets; none besides the presets. The commit third_party_base_libs `v0.1.0-rc8` was built from (and the
  history of the fork before the clean stack).
