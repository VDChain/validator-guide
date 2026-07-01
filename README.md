# VDChain Validator Setup Guide

Complete guide to run a validator node on VDChain Mainnet.

## Quick Install
curl -sL https://github.com/VDChain/validator-guide/releases/download/v1.0.0/install.sh | bash -s 'YourValidatorName'

## Network Info

| Parameter | Value |
|-----------|-------|
| Chain ID | vdchain_882022-1 |
| EVM Chain ID | 882022 |
| Symbol | VDC |
| Seed Node | 45637d747f3350c30780e39812d38bfd6b428c48@185.209.223.207:26656 |
| RPC | https://rpc.vdscan.io |
| Explorer | https://vdscan.io |

## Server Requirements

| Resource | Minimum |
|----------|---------|
| CPU | 4 cores |
| RAM | 8 GB |
| Storage | 200 GB SSD |
| OS | Ubuntu 20.04+ |

## Steps
1. Download binary
2. Initialize node
3. Download genesis
4. Configure seed node
5. Start systemd service
6. Wait for sync
7. Create wallet
8. Stake VDC
9. Submit create-validator tx

## Links
- Explorer: https://vdscan.io
- GitHub: https://github.com/VDChain
