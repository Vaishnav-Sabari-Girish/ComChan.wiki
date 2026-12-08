# Installation 

ComChan can be installed in many ways 

## crates.io (Recommended)

```bash 
# Standard installation (CPU Braille Engine)
cargo install comchan

# Installation with Hardware-Accelerated 3D support (Ratty Terminal), BLE and Scripting
cargo install comchan --all-features
```

## AUR 

Thanks to [orhun](https://github.com/orhun), `comchan` is now available in the AUR 


```bash
# Using yay
yay -S comchan

# Using paru
paru -S comchan
```

> [!IMPORTANT]
> The ComChan AUR package staring from `v0.16.0` will now compile all the features, so if in case your system may not be able to compile all the features, please use the binary instead.

> [!IMPORTANT]
> To install with specific features, please use `cargo install comchan` instead.

### Install the binary 

You can install the binary `comchan-bin` from the AUR 

```bash
yay -S comchan-bin
# OR 
paru -S comchan-bin
```

You can also use `cargo binstall`

```bash
cargo binstall comchan
```

> [!NOTE]
> The binary is packaged with the `ratty`, BLE and Scripting feature enabled, which means you can install the binary if your machine is unable to compile `comchan` with all the features.


## Using `elda`

`comchan` (Without 3D support for now) can also be installed via 
[`elda`](https://github.com/Mjoyufull/Elda) as follows 

```bash
elda i https://github.com/Vaishnav-Sabari-Girish/ComChan
```

## From Source

For the latest development version

```bash
git clone https://github.com/Vaishnav-Sabari-Girish/ComChan.git
cd ComChan

# Build and install  (No extra features (3D, BLE and scripting))
cargo install --path .

# Build and Install (With all features)
cargo install --path . --all-features
```
