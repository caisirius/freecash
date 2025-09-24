# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Freecash is a cryptocurrency forked from Bitcoin ABC, focusing on peer-to-peer electronic cash with features like Schnorr signatures, SHA256 PoW consensus, 1-minute confirmations, and 100 million total issuance.

## Build System

### CMake Build (Primary)
Supports macOS and Linux

```bash
mkdir build && cd build
cmake .. -DCMAKE_BUILD_TYPE=Debug -DOPENSSL_ROOT_DIR=/opt/homebrew/opt/openssl@1.1 -DBUILD_BITCOIN_QT=OFF -DENABLE_HARDENING=ON -DENABLE_REDUCE_EXPORTS=OFF -DPYTHON=$(which python3)
make -j4
```

**Note**: On macOS, you may need to specify the Python path explicitly to avoid test generation failures.

### Legacy Autotools Build (Linux Only)
```bash
./autogen.sh
mkdir build && cd build
../configure
make -j$(nproc)
```

### Key Build Options
- `BUILD_BITCOIN_WALLET=ON/OFF` - Wallet functionality
- `BUILD_BITCOIN_QT=ON/OFF` - Qt GUI
- `BUILD_BITCOIN_ZMQ=ON/OFF` - ZeroMQ support
- `BUILD_BITCOIN_SEEDER=ON/OFF` - DNS seeder
- `ENABLE_HARDENING=ON/OFF` - Security hardening
- `ENABLE_SANITIZERS` - Enable address/undefined sanitizers

### Testing
```bash
# Run all tests
make check

# Run specific test categories
ctest -R test_bitcoin
ctest -R functional
```

**Note**: The Python 3 compatibility issue in `src/test/data/generate_header.py` has been fixed for proper test header generation.

## Architecture Overview

### Core Components

**Consensus Layer** (`src/consensus/`):
- `consensus.h` - Network consensus rules and constants
- `params.h` - Chain parameters and validation rules
- `tx_check.cpp` - Transaction validation logic

**Validation Engine** (`src/validation.cpp`):
- Block validation and chain state management
- UTXO set maintenance
- Script validation

**Network Layer** (`src/net*.cpp`):
- P2P protocol implementation
- Node discovery and connection management
- Message handling

**Memory Pool** (`src/txmempool.*`):
- Transaction mempool management
- Fee estimation and RBF logic

**RPC Interface** (`src/rpc/`):
- JSON-RPC API for wallet and node operations
- Administrative commands

**Wallet** (`src/wallet/`):
- Key management and transaction signing
- Address derivation (BIP32/44)
- Backup and recovery

### Build Configuration
- Uses CMake 3.5+ with C++14 standard
- Supports cross-compilation via `cmake/platforms/`
- Integrates ccache for faster rebuilds
- Provides both Debug and Release build configurations

### Key Dependencies
- **Boost 1.88+** - Critical dependency (current branch fixes compilation issues)
- **LevelDB** - Blockchain storage
- **secp256k1** - Cryptographic operations
- **Univalue** - JSON handling
- **ZeroMQ** - Message bus (optional)
- **Qt 5** - GUI (optional)

## Development Notes

### Code Style
- Uses `.clang-format` for consistent formatting
- Follows Bitcoin Core naming conventions
- C++14 with modern features where appropriate

### Testing Strategy
- Unit tests in `src/test/`
- Functional tests in `test/functional/`
- Benchmark tests in `src/bench/`

### Build Artifacts
- `bitcoind` - Daemon/node
- `bitcoin-cli` - Command-line interface
- `bitcoin-tx` - Transaction utility
- `bitcoin-qt` - GUI client (optional)
- `bitcoin-seeder` - DNS seeder (optional)

### Configuration Files
- `bitcoin.conf` - Node configuration
- `wallet.dat` - Encrypted wallet data
- `blocks/` and `chainstate/` - Blockchain data

## Branch Management

Current branch: `compile_boost1.88` - Fixes Boost 1.88 compilation issues
Main branch: `master` - Production release branch
