# doomgeneric for nak

This is a fork of [doomgeneric](https://github.com/ozkl/doomgeneric) containing the source of `doom.nak`, the DOOM app for [nak](https://github.com/nak-labs/nak). The `nak` branch starts at doomgeneric commit `e257a09` and adds a single folder, `nak-guest`, to build DOOM as a nak app. The upstream doomgeneric C code is unchanged.

The original doomgeneric README is in [README.doomgeneric.md](README.doomgeneric.md).

## Inside `nak-guest`

- `build.rs` compiles 80 doomgeneric C files along with `src/guard.c` and `src/hud.c` into a static library using `zig cc`.
- The Rust crate links that library against the minimal C library in `src/libc.rs` and the headers in `include/`.
- The game data is embedded in the binary, so `doom.nak` is a single file.

## Build

Requirements:

- Rust with the `riscv32im-unknown-none-elf` target (`rustup target add riscv32im-unknown-none-elf`)
- Zig 0.17.1 on your `PATH`
- Shareware `doom1.wad` 1.9 (4,196,020 bytes, SHA-1 `5b2e249b9c5133ec987b3ea77596381dc0d6bc1d`)
- The [nak](https://github.com/nak-labs/nak) repository, for `nak-sdk` and `nak-pack`

Place them side by side in one directory:

```
work/
  doomgeneric/     this repository (branch nak), in a directory of any name
  nak/             the nak repository
  wad/doom1.wad
```

Build the app, then pack and sign it:

```
cd work/doomgeneric/nak-guest
cargo build --release
cd ../../nak
cargo run --release -p nak-pack -- pack ../doomgeneric/nak-guest/target/riscv32im-unknown-none-elf/release/doom --key <your key> --out doom.nak
```

To keep the WAD elsewhere, set `DOOM_DIR` to the directory containing `wad/`. To use a Zig binary outside your `PATH`, set `ZIG` to its path.

## License

doomgeneric and `nak-guest` are licensed under the GNU General Public License v2.0 (see [LICENSE](LICENSE)). `doom1.wad` is id Software's shareware game data and is not included in this repository.
