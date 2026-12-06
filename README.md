# doomgeneric for nak

This is a fork of [doomgeneric](https://github.com/ozkl/doomgeneric) with the source of `doom.nak`, the DOOM app that runs in nak. The branch `nak` starts at doomgeneric commit `e257a09` and adds one folder, `nak-guest`, which builds DOOM as a nak app. The C code of doomgeneric is unchanged.

The original README of doomgeneric is [README.doomgeneric.md](README.doomgeneric.md).

## What `nak-guest` holds

- `build.rs` compiles 80 C files of doomgeneric, `src/guard.c` and `src/hud.c` with `zig cc` into a static library.
- The Rust crate links that library with the small C library in `src/libc.rs` and the headers in `include/`.
- The game data is built into the app, so `doom.nak` is one file.

## Build

You need these:

- Rust with the `riscv32im-unknown-none-elf` target (`rustup target add riscv32im-unknown-none-elf`)
- Zig 0.17.1
- the shareware `doom1.wad` 1.9 (4,196,020 bytes, SHA-1 `5b2e249b9c5133ec987b3ea77596381dc0d6bc1d`)
- the nak repository, for `nak-sdk` and `nak-pack`

Put them side by side in one folder:

```
work/
  doomgeneric/     this repository, on the branch nak
  nak/             the nak repository
  wad/doom1.wad
  zig/zig.exe
```

Build the app, then pack and sign it:

```
cd work/doomgeneric/nak-guest
cargo build --release
cd ../../nak
cargo run --release -p nak-pack -- pack ../doomgeneric/nak-guest/target/riscv32im-unknown-none-elf/release/doom --key <your key> --out doom.nak
```

To use other places, set `DOOM_DIR` to the folder that holds `doomgeneric/` and `wad/`, and `ZIG` to the Zig binary. On Linux, set `ZIG` to the path of `zig`.

## License

doomgeneric and `nak-guest` are under the GNU General Public License version 2, in [LICENSE](LICENSE). `doom1.wad` is the shareware data of id Software and is not in this repository.
