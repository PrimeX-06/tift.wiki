# Building from source

Building tift requires Rust 1.99.1 or later and a native linker. On Windows install the Visual Studio C++ Build Tools and Windows SDK. On macOS use Xcode Command Line Tools. On Linux install your distribution's C/C++ compiler and linker.

## Install a tagged release

```sh
cargo +1.99.1 install --git https://github.com/PrimeX-06/tift.git --tag v0.5.0 --locked tift
```

## Build a local checkout

```sh
git clone --branch v0.5.0 https://github.com/PrimeX-06/tift.git
cd tift
cargo build --release --locked
```

The checkout selects its Rust toolchain through `rust-toolchain.toml`. The executable is `target/release/tift` on Linux and macOS or `target\release\tift.exe` on Windows. To install the checkout on your Cargo path, run `cargo install --path . --locked`.

## Read the Rust API documentation

```sh
cargo doc --no-deps --locked --open
```

[Library integration examples](Library-API) · [Prebuilt executables](Getting-Started)
