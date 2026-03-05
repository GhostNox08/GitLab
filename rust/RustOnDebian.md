> [Learning](../README.md) > [Rust](./README.md) > Rust on Debian

# ![logo](../logo/rustLogo.png) Rust on Debian ![logo](../logo/debianLogo.png)

## Pre-requisites

- A Debian install

> Note: If you are using a MackLEAPS workstation, RUST is already installed and configured.

## Basic setup

Install basic development tools

```bash
sudo apt install build-essential cmake
```

## Install Rust

```bash
sudo curl --proto '=https' --tlsv1.3 https://sh.rustup.rs -sSf | sh
```

Procedd with the standard installation (default installation)

Restart your session

leave the session

```bash
exit
```

Login again.

Check rust installation:

```bash
rustc --version
```

```bash
cargo --version
```

Update the rust install

```bash
rustup update
```