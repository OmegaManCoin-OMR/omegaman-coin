# OmegaMan Coin™ (OMR)

OmegaMan Coin™ (OMR) is a fair-launch, CPU-mineable cryptocurrency. This
repository contains the OmegaMan Coin™ core node software (`omegamand`) and
command-line tools.

> **Public testnet only.** The network currently running is the public
> OmegaMan Coin™ testnet. **Testnet coins have no monetary value.**

## Overview

| Parameter | Value |
|---|---|
| Proof of work | RandomX (CPU), with OmegaMan Coin™ parameters |
| Difficulty adjustment | ASERT (aserti3-2d), active from block 1 |
| Initial block reward | 35 OMR |
| Target block time | 120 seconds (2 minutes) |
| Halving interval | every 1,000,000 blocks |
| Maximum supply | 70,000,000 OMR |
| Coinbase maturity | 100 blocks |
| Launch | Fair launch: 0% premine, 0% ICO, 0% dev fee |
| Testnet P2P port | 28330 |
| Testnet RPC port | 28331 |

### Proof of work

OmegaMan Coin™ uses the RandomX proof-of-work algorithm, which is designed for
general-purpose CPUs. It uses its own RandomX parameters: the Argon2d salt
`OmegaManCoin-OMR-RandomX-2026` and the epoch seed string
`OmegaManCoin/RandomX/Epoch/%d`. Difficulty is adjusted on every block with the
ASERT algorithm (aserti3-2d), anchored at the genesis block.

### Fair launch

Every OMR is created through mining. The genesis block pays no spendable
reward: its first output is a 0-value OP_RETURN, so there is no premine. There
was no ICO or token sale, and there is no developer fee or founder reward.

### Genesis block (testnet)

- Block hash: `79003e44eb35e28228e78e36b8e5bca32db5449c13218f8e8e7256df5d6b4814`
- Timestamp message: `OmegaMan Coin (OMR) - Deut. 8:18 | Job 22:25`

### Relay policy

Standard OP_RETURN data carrier outputs (up to 83 bytes) are relayed and mined
by default, so that HTLC-style atomic swap transactions can be used. This is a
relay policy only; consensus rules are unchanged.

## Building

OmegaMan Coin™ is built the same way as Scash and Bitcoin Core. Like Scash, it
needs the `depends` system, which builds RandomX 1.2.1 with the OmegaMan Coin™
parameters (`depends/patches/randomx/custom_configuration.patch`).

On Ubuntu or Debian, install the build tools:

```bash
sudo apt update
sudo apt install build-essential libtool autotools-dev automake pkg-config bsdmainutils curl git cmake bison
```

Then build the node without the GUI:

```bash
./autogen.sh
make -C depends NO_QT=1
./configure --without-gui --prefix=$PWD/depends/x86_64-pc-linux-gnu
make -j$(nproc)
```

The programs are written to `src/` (`src/bitcoind` is the node,
`src/bitcoin-cli` is the command-line client). The official release packages
install them as `omegamand` and `omegaman-cli`.

For full dependency lists and other platforms, see
[doc/build-unix.md](doc/build-unix.md), [doc/build-scash.md](doc/build-scash.md)
and the other guides in [doc/](doc/).

## Running on the testnet

```bash
src/bitcoind -omrtestnet -daemon
src/bitcoin-cli -omrtestnet getblockchaininfo
src/bitcoin-cli -omrtestnet stop
```

The default data directory is `~/.omegamancoin`, and the configuration file is
`omegaman.conf`. `chain=omrtestnet` in the configuration file selects the
testnet as well. Only open the P2P port 28330 to the internet; keep the RPC
port 28331 private to your own computer.

## Links

- Website: https://omegamancoin.com
- Block explorer: https://explorer.omegamancoin.com
- Mining pool: https://pool.omegamancoin.com
- Downloads: https://downloads.omegamancoin.com
- Bitcointalk announcement: https://bitcointalk.org/index.php?topic=5604462.0

## License

OmegaMan Coin™ is released under the MIT License. See [COPYING](COPYING).

## Credits

- [Scash](https://github.com/scashnetwork/scash): OmegaMan Coin™ is based on
  Scash v2.0.0 (`scash_v2.0.0-narnia-core-27.0.0`), which brought RandomX CPU
  mining to the Bitcoin Core codebase.
- [Bitcoin Core](https://bitcoincore.org): the foundation of Scash and of
  OmegaMan Coin™.
- [RandomX](https://github.com/tevador/RandomX): the proof-of-work algorithm,
  released under the BSD-3-Clause license. See
  [LICENSE-RandomX.txt](LICENSE-RandomX.txt).
- [ASERT](https://reference.cash/protocol/forks/2020-11-15-asert): the
  aserti3-2d difficulty adjustment algorithm.
