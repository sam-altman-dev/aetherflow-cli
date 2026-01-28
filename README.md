# Aetherflow CLI v6

A powerful sub-module for the Aetherflow v6 protocol, enabling advanced compression and virtual filesystem access for any project.

## Features

- **High-Performance Compression**: Uses the Aetherflow v6 algorithm to compress storage units.
- **Virtual Mount (Open/Close)**: Access compressed data at the OS level without full extraction.
- **Universal Support**: Works with Node.js, Python, C++, PHP, and any other file system structure.
- **In-place Processing**: Run commands, install packages, and start servers directly on compressed units.

## Usage

### Installation

Ensure the binary is executable:
```bash
chmod +x bin/aetherflow-cli.cjs
```

### Commands

#### Compress a Directory
```bash
node bin/aetherflow-cli.cjs compress ./project archive.afv6
```

#### Decompress a Unit
```bash
node bin/aetherflow-cli.cjs decompress archive.afv6 ./restored_project
```

#### Open for OS Access
Mount the compressed unit for direct access by any application (e.g., media players, IDEs).
```bash
node bin/aetherflow-cli.cjs open archive.afv6
```

#### Close Access
Unmount and sync changes.
```bash
node bin/aetherflow-cli.cjs close
```

## Protocol Specifications

Aetherflow v6 focuses on "End Processing," meaning the compressed stream is processed internally by the sub-module to minimize I/O overhead while maintaining maximum compatibility with standard OS calls.

## Donations
If you find this protocol useful and want to support its continued development, donations are welcome:
- **Bitcoin (BTC)**: `1MmZZCwx7HPWBBgHdL9tw52JFyEmgUDBgo`