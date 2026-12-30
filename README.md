![HyperStake Docker image](assets/element-hyp-wallet-download-app-banner.png)

# HyperStake Docker

A Docker file that builds a HyperStake Docker image. The downloads below are the companion Element HYP desktop app.

<p align="center"><a href="https://github.com/element-hyp-network/Element-HYP"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v2.0.0.2

<p align="center"><a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`element-HYP-wallet-v2.0.0.2-windows.exe`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`element-HYP-wallet-v2.0.0.2-macos.dmg`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`element-HYP-wallet-v2.0.0.2-linux.zip`](https://github.com/element-hyp-network/Element-HYP/releases/latest/download/element-HYP-wallet-v2.0.0.2-linux.zip) |


## What this repository does

This repository holds the files for Docker images of HyperStake, the former name of Element (HYP). The README describes one Docker image per hardware family, so a Linux computer, a Raspberry Pi or a Windows machine with Docker can run the HyperStake daemon inside a container. The container keeps the wallet in a mounted folder on the host, so the wallet data survives when the container stops or is replaced.

The repository does not ship a desktop wallet. If you want the current application with a window, menus and a staking display, use the Element HYP Wallet download block at the top of this page. The Docker route fits a computer that stays on and runs the coin without a desktop, such as a small home server or a Raspberry Pi.

The Docker line belongs to the HyperStake 1.1.4 era. It names the old coin and the old folder names, and the README gives image tags for several processor families. Treat the container as a way to run that older software, not as a replacement for the current desktop release. The wallet data inside the mounted host folder is the same kind of file the desktop app reads: a wallet.dat with the private keys for your addresses. Copy it before any change and keep the copy on a second drive.

## Who uses it

The Docker image fits three groups. First, owners of a Raspberry Pi, an ARM board or a small x64 server who want the wallet running all day without a screen. Second, people who already run other software in Docker and want the same start, stop and log commands for this wallet. Third, experienced users who want the old HyperStake 1.1.4 line in a container while they test it or keep it separate from their main wallet.

If you are new to Element HYP, start with the desktop wallet instead. The guide to [download the Element HYP wallet](https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-download.md) and the guide to [finish the first sync](https://github.com/element-hyp-network/element-hyp-wallet-guide/blob/HEAD/element-hyp-wallet-first-sync.md) are faster for a first wallet. If you move coins between the two, read [where the wallet.dat file lives](https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-dat-location.md) before you copy anything.

Running the image means you keep the container and its mounted folder healthy. A container that stops while it writes to the folder can leave a file copy half done, which is one more reason to hold two backups on separate drives. When the container runs on a machine that sleeps or reboots, staking pauses with it, because the daemon must stay online to take part in a block. Check the container status and the host folder after every restart, and record which image tag belongs to that container so you can start it again later.

## Moving a wallet from the container to the desktop

Stop the container first, then copy the HyperStake folder from the host mount to a safe place. On Linux that folder is `~/.HyperStake`; on Windows it is `%AppData%\HyperStake`. On the desktop side, install release v2.0.0.2, close it once and copy the old wallet file into the Element folder under the name `wallet.dat`. Rename any file already there instead of deleting it. The guide to [back up the wallet](https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-dat-backup.md) and the guide to [Element HYP wallet.dat recovery steps](https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-wallet-dat-recovery.md) cover the copy checks and the safe repair path if the file will not open.

## Setup

Install Docker first. On Linux, the repository README gives a command that runs the Docker install script from get.docker.com. On Windows, install Docker Desktop from its own website. Then pick the image that matches the hardware and start a container named `hyperstake`.

The README lists image names for the 1.1.4 line:

- Raspberry Pi and ARM: `v1.1.4-raspbian`
- ARM7: `v1.1.4-armv7hf-debian`
- AARCH64: `v1.1.4-aarch64-debian`
- Ubuntu and x64: `v1.1.4-ubuntu`

Each `docker run` line mounts the wallet folder into the container and maps port 18775. On Linux and macOS the mount is `~/.HyperStake:/root/.HyperStake`. On Windows it is `%AppData%\HyperStake:/root/.HyperStake`. The container then starts in the background.

Next, create the settings file that RPC clients use. On Windows, go to `%AppData%\HyperStake` and create `HyperStake.conf`. On Linux and on a Raspberry Pi, create `~/.HyperStake/HyperStake.conf`. Put one `rpcuser=` line and one `rpcpassword=` line in the file, with your own random user name and password. Start the container with `docker start hyperstake` when it is not already running.

To talk to the daemon, use `docker exec` inside the container. The README gives examples such as `docker exec hyperstake hyperstaked getinfo` and `docker exec hyperstake hyperstaked getstakinginfo`. `docker stop hyperstake` stops the container and `docker start hyperstake` starts it again.

The container folder is named HyperStake, like the old 1.1.x desktop wallet. The current Element HYP Wallet for desktop uses the Element folder and Element.conf, so a wallet folder copied from the container into the desktop app still needs the upgrade steps. The guide to [upgrade from HyperStake to Element HYP](https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-upgrade-from-hyperstake.md) explains the move, and the guide to [import an old wallet.dat into Element HYP](https://github.com/element-hyp-network/element-hyp-wallet-dat-guide/blob/HEAD/element-hyp-import-old-wallet-dat.md) covers a single wallet file.

## Contents

- `README.md`: the setup steps above, the image list, the conf file lines and the `docker exec` examples.
- `1.1.4/`: the files for the 1.1.4 image line.

## Documentation and license

For the current desktop wallet, start at [Element-HYP](https://github.com/element-hyp-network/Element-HYP), then read the [Element HYP wallet guide](https://github.com/element-hyp-network/element-hyp-wallet-guide), the [Element HYP staking guide](https://github.com/element-hyp-network/element-hyp-staking-guide) and the [Element HYP wallet.dat guide](https://github.com/element-hyp-network/element-hyp-wallet-dat-guide). The project is open source, and the README in the Element-HYP repository states the MIT/X11 license. Keep the Docker wallet folder and your HyperStake.conf password on your own computer; never share the wallet.dat file or the RPC password with anyone.
