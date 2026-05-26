# Installation 

ComChan can be installed in many ways 

## crates.io (Recommended)

```bash 
# Standard installation (CPU Braille Engine)
cargo install comchan

# Installation with Hardware-Accelerated 3D support (Ratty Terminal)
cargo install comchan --features ratty
```

## AUR 

Thanks to [orhun](https://github.com/orhun), `comchan` is now available in the AUR 

```bash
# Using yay
yay -S comchan

# Using paru
paru -S comchan
```

## From Source

For the latest development version

```bash
git clone https://github.com/Vaishnav-Sabari-Girish/ComChan.git
cd ComChan

# Build and install 
cargo install --path .
```
