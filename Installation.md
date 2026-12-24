# Installation 

ComChan can be installed in many ways 

## crates.io (Recommended)

```bash 
# Standard installation (CPU Braille Engine)
cargo install comchan

# Installation with Hardware-Accelerated 3D support (Ratty Terminal), BLE and Scripting
cargo install comchan --all-features
```

## From AUR

[![AUR package](https://repology.org/badge/version-for-repo/aur/comchan.svg)](https://repology.org/project/comchan/versions)

For Arch Linux users, ComChan is available in the AUR (thanks to
[orhun](https://github.com/orhun)!):

```bash
## Using yay
yay -S comchan
## Using paru 
paru -S comchan
```

> [!IMPORTANT]
> As of `v0.16.0`, the `comchan-ratty` package has been deleted and the
> `comchan` package itself enables all the features when installing.


> [!IMPORTANT]
> To install with specific features, please use `cargo install comchan` instead.


## Fedora COPR

[![Copr build status](https://copr.fedorainfracloud.org/coprs/vaishnavs/ComChan/package/comchan/status_image/last_build.png)](https://copr.fedorainfracloud.org/coprs/vaishnavs/ComChan/package/comchan/)

ComChan is now available in the Fedora COPR repository. Install it using the
below steps

```bash
sudo dnf copr enable vaishnavs/comchan
sudo dnf install comchan
```

> [!NOTE]
> The COPR package now ships the pre-built binary from GitHub releases, so even the `ratty` feature is enabled now


## OpenSUSE Tumbleweed (OBS)

[![build result](https://build.opensuse.org/projects/home:vaishnavs/packages/comchan/badge.svg?type=default)](https://build.opensuse.org/package/show/home:vaishnavs/comchan)

To install ComChan run :

```bash
# If you have not installed any of my packaged tools before run this or else start from refresh
sudo zypper addrepo https://download.opensuse.org/repositories/home:/OBS_USER/openSUSE_Tumbleweed/home:vaishnavs.repo

sudo zypper refresh
sudo zypper install comchan
```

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
