# PayeeLock

**Pay the approved invoice. Not a changed one.**

PayeeLock is a Solana-based B2B payment prototype for invoice approval, revision control and payment evidence. Built for the Busan Solana hackathon.

[한국어](README.ko.md) · [Live sample application](https://payeelock.hkalbertkim.chatgpt.site/) · [Recorded local proof](https://hkalbertkim.github.io/payeelock-proof/)

## Contents

- [How it works](#how-it-works) — the payment workflow
- [Development status](#development-status) — December 9, 2026
- [Evidence and limits](#evidence-and-limits) — what has actually been demonstrated

<br />

## How it works

1. Review invoice terms and approve them.
2. If the recipient or amount changes, invalidate the earlier approval.
3. Review and approve the revised invoice.
4. Process the approved payment and retain a receipt.
5. Reject a repeat payment request for the same paid invoice.

The prototype binds payment approval to invoice revision, recipient, token mint, exact amount and document hash. It does not verify every supplier's identity or protect payments made outside PayeeLock.

<br />

## Development status

Updated December 9, 2026 (KST), based on recorded project QA.

| Component | Status |
| --- | --- |
| Public application v7 | Deployed; build and integration checks 59/59 passed |
| Read-only wallet capability check | Independent checks 11/11 passed |
| Public sample workflow | 13/13 recorded checks passed |
| Trade documents | PDF and canonical JSON download checks completed |
| Korean narrated sample demo | 133 seconds; independent technical media checks 28/28 passed |
| Local Solana program | Recorded LiteSVM execution available in this repository |
| Live payment | Not enabled in the public application |

The public sample demonstrates invoice INV-026 changing from 1,250 to 1,255, rejection of the stale approval, reapproval, sample receipt generation and duplicate request rejection. The sample does not move real assets.

<br />

## Evidence and limits

- [Recorded local proof](index.html): December 8 execution of the compiled program with SPL Token and ATA programs in LiteSVM. The local test changes 1.000000 to 1.255000 TEST tokens.
- [File checksums](SHA256SUMS.txt): integrity checks for the published evidence.
- [Public application](https://payeelock.hkalbertkim.chatgpt.site/): separate interactive sample.
- [Wallet capability check](https://payeelock.hkalbertkim.chatgpt.site/wallet-check): read-only feature discovery, not proof of signing support or device safety.

This repository contains recorded local evidence, not application source code. No independently confirmed public-chain payment receipt is published here. Mainnet payment is not demonstrated. The public sample uses fictional trade documents; its receipts are not on-chain receipts. Do not send funds to addresses in the recorded materials.

Original execution records and canonical document bytes remain unchanged. The evidence viewer is read-only.
