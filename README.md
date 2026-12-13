 # Armaxcore — Developer Documentation

## Overview

Armaxcore is an open-source Layer-1 Proof-of-Work blockchain designed with post-quantum cryptography using ML-DSA-65 (NIST FIPS 204).

## Core Components

| Binary | Description |
|---|---|
| armcoind | Full node daemon and consensus engine |
| armminer | CPU Proof-of-Work miner |
| armwallet | Wallet and keystore management |
| armsend | Transaction signing and broadcasting |
| armgui | Desktop wallet interface |

## Core Technologies

- Consensus: Proof-of-Work
- Mining: ArmaxHash v2
- Signatures: ML-DSA-65
- Standard: NIST FIPS 204
- Difficulty: LWMA-1 / Armax-ASERT-AW
- Networking: TLS 1.3
- Storage: bbolt

## Installation

Download the appropriate release from https://github.com/armaxcore and verify its checksum.

```bash
tar -xzf armaxcore-linux-amd64.tar.gz
./armcoind -version
```

## Full Node

Default configuration:

| Parameter | Value |
|---|---|
| P2P port | 19335 |
| RPC port | 19333 |
| RPC bind | 127.0.0.1 |
| Data directory | ~/.armax |

Development network startup:

```bash
./armcoind -network mainnet
```

Check node status:

```bash
curl http://127.0.0.1:19333/status
```

RPC must remain restricted to localhost unless a properly secured access architecture is configured.

## Mining

Armaxcore uses ArmaxHash v2 Proof-of-Work.

Solo mining example:

```bash
./armminer \
  -network mainnet \
  -daemon http://127.0.0.1:19333 \
  -miner YOUR_ARMX_ADDRESS \
  -threads 4
```

Stratum example:

```bash
./armminer \
  -stratum stratum+ssl://YOUR_POOL_HOST:3333 \
  -miner YOUR_ARMX_ADDRESS
```

Mining pauses while the node is synchronizing.

## Tokenomics

| Parameter | Value |
|---|---:|
| Maximum supply | 126,000,000 ARMX |
| Initial block reward | 60 ARMX |
| Target block time | 120 seconds |
| Halving interval | 1,050,000 blocks |
| Precision | 8 decimals |

1 ARMX = 100,000,000 Armoids.

## Wallet Management

The wallet uses ML-DSA-65 and encrypted keystore storage.

| Parameter | Value |
|---|---|
| Key derivation | Argon2id |
| Memory | 64 MiB |
| Iterations | 3 |
| Parallelism | 2 |
| Recovery phrase | BIP-39 |

Create a wallet:

```bash
./armwallet -network mainnet -create -wallet my_wallet.json
```

Display address:

```bash
./armwallet -address -wallet my_wallet.json
```

Security recommendations:
- Store recovery phrases offline.
- Never share private keys.
- Never commit wallet files to GitHub.
- Use strong encryption passphrases.
- Verify network identity before signing.

## Multisignature

The documented ML-DSA-65 M-of-N implementation supports 2–3 required signatures and up to 4 participants.

Export a public key:

```bash
./armwallet multisig pubkey -wallet cosigner1.json
```

Create a descriptor:

```bash
./armwallet multisig create \
  -m 2 \
  -pubkey @c1.hex \
  -pubkey @c2.hex \
  -pubkey @c3.hex \
  -out treasury.desc
```

Prepare a transaction:

```bash
./armwallet multisig propose \
  -descriptor treasury.desc \
  -to ax1... \
  -amount 100 \
  -nonce 1 \
  -out proposal.json
```

Sign:

```bash
./armwallet multisig sign \
  -in proposal.json \
  -wallet cosigner1.json \
  -out signature1.json
```

Combine signatures:

```bash
./armwallet multisig combine \
  -in signature1.json \
  -in signature2.json \
  -out transaction.json
```

## Transaction Sender

```bash
./armsend \
  -daemon http://127.0.0.1:19333 \
  -to YOUR_RECIPIENT_ADDRESS \
  -amount 5.0 \
  -fee 0.00011
```

Transactions are signed locally before broadcasting.

## Desktop Wallet

Launch:

```bash
./armgui -network mainnet
```

The documented GUI supports wallet management, local transaction history, fee previews, integrated mining, and Light/Dark themes.

## Daemon RPC

Default endpoint:

```text
http://127.0.0.1:19333
```

| Endpoint | Method | Description |
|---|---|---|
| /status | GET | Node status |
| /getblocktemplate | GET | Mining template |
| /tx/new | POST | Transaction submission |
| /mine | POST | Local mining operation |
| /mine/stop | POST | Stop mining |

Submit a transaction:

```bash
curl -X POST http://127.0.0.1:19333/tx/new \
  -H "Content-Type: application/json" \
  -d '{"sender":"YOUR_ADDRESS","recipient":"RECIPIENT_ADDRESS","amount":1000000000,"fee":6000,"nonce":5}'
```

The complete transaction requires the appropriate public key and ML-DSA-65 signature fields.

## Transaction Format

| Field | Description |
|---|---|
| sender | Sender address |
| sender_pub | ML-DSA-65 public key |
| recipient | Destination address |
| amount | Amount in Armoids |
| fee | Transaction fee |
| nonce | Replay protection |
| signature | ML-DSA-65 signature |
| sig_alg | Signature algorithm identifier |

Canonical signing record:

```text
Record = "${NetworkID}:${sig_alg}:${sender_lower}:${sender_pub}:${recipient_lower}:${amount}:${fee}:${nonce}"
TxDigest = SHA256(SHA256(Record))
```

## Limits and Error Handling

| Parameter | Documented Limit |
|---|---:|
| Maximum inbound peers | 38 |
| Maximum outbound peers | 12 |
| Maximum P2P frame | 8 MiB |
| Aggregate large-frame budget | 32 MiB |
| Maximum orphan transactions per peer | 25 |
| IPv4 rate-limit prefix | /24 |
| IPv6 rate-limit prefix | /48 |

Common errors include invalid nonce, insufficient balance, invalid signature, insufficient fee, oversized payload, and initial synchronization in progress.

Documented minimum fee policy: 1,000 Armoids per started kilobyte. Verify against the actual software release.

## Security

- ML-DSA-65 post-quantum digital signatures.
- Argon2id encrypted wallet storage.
- TLS 1.3 peer communication.
- Trust-On-First-Use certificate pinning.
- Local transaction signing.
- Loopback-restricted RPC.
- Offline signing support.

## Technical References

- [NIST FIPS 204 — ML-DSA](https://doi.org/10.6028/NIST.FIPS.204)
- [BIP-173 — Bech32](https://github.com/bitcoin/bips/blob/master/bip-0173.mediawiki)
- [BIP-39 — Mnemonic Code](https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki)
- [RFC 7693 — BLAKE2](https://www.rfc-editor.org/rfc/rfc7693)
- [RFC 8446 — TLS 1.3](https://www.rfc-editor.org/rfc/rfc8446)

## Official Resources

- GitHub: https://github.com/armaxcore