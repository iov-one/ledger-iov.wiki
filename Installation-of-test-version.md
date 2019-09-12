## Warning

The only safe and convenient way to install apps on the Leder is via the Ledger Live Store.
Those instructions are meant for testers and developers only.
We recommend dedicated testing devices.

## Prerequisites

1. You run some kind of UNIX-like environment
2. Python3 installed (check via `python3 --version`)
3. Mac only: XCode (https://apps.apple.com/us/app/xcode/id497799835) and XCode command line tools (`xcode-select --install`) are installed

## Download

Find a recent release from https://github.com/iov-one/ledger-iov/releases that includes a zip package (e.g. `iov-testnet-ledger-0.10.0+3.zip`). The `mainnet`/`testnet` parts in the file name tell you for which network the app works. You can install both apps in parallel.

Download and extract.

## Install / Uninstall

Navigate to the extracted folder, e.g. `cd ~/Downloads/iov-testnet-ledger`.

Connect and unlock Ledger Nano S; navigate to main menu.

To install run `./install_app.sh`; to uninstall run `./install_app.sh --uninstall`.

## Further notes

1. The `+xyz` suffix in versions is build meta data, i.e. the same Ledger app in a different package