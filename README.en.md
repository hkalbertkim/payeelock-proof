<div align="center">

<a href="https://payeelock.krako.xyz/"><img src="assets/payeelock-banner.webp" alt="PayeeLock — Approved-Invoice Settlement Control on Solana" width="100%" /></a>

<h1 align="center">PayeeLock</h1>

<h2 align="center">Pay the approved invoice. Not a changed one.</h2>

Invoice approval and verifiable B2B settlement on Solana

**[한국어 · Korean](README.md) | English**

<a href="https://payeelock.krako.xyz/"><img alt="Live sample" src="https://img.shields.io/badge/LIVE_SAMPLE-Try_PayeeLock-087F5B?style=for-the-badge"></a>
<a href="https://hkalbertkim.github.io/payeelock-proof/devnet/"><img alt="Devnet proof" src="https://img.shields.io/badge/DEVNET-View_Proof-9945FF?style=for-the-badge"></a>
<a href="https://explorer.solana.com/tx/4pzZWYcjwYKXonipXTEPxxgQttmmUzKyi5QJLicTA6JdzmizHHd2ztk9ueP9vVLFcrhoykZs8iDd6QQKudB3hu1W?cluster=devnet"><img alt="Explorer finalized" src="https://img.shields.io/badge/EXPLORER-Finalized-14A085?style=for-the-badge"></a>

![Solana](https://img.shields.io/badge/Solana-Devnet-9945FF?logo=solana&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-Program-CE422B?logo=rust&logoColor=white)
![React](https://img.shields.io/badge/React-Web-087EA4?logo=react&logoColor=white)
![Tests](https://img.shields.io/badge/v7_integration-59%2F59-238636)
![Hackathon](https://img.shields.io/badge/Busan-Solana_Hackathon-F59E0B)
![Mainnet](https://img.shields.io/badge/Mainnet-Not_enabled-64748B)

[Try the sample](https://payeelock.krako.xyz/) · [Devnet proof](https://hkalbertkim.github.io/payeelock-proof/devnet/) · [Verify transaction](https://explorer.solana.com/tx/4pzZWYcjwYKXonipXTEPxxgQttmmUzKyi5QJLicTA6JdzmizHHd2ztk9ueP9vVLFcrhoykZs8iDd6QQKudB3hu1W?cluster=devnet)

</div>

<br />

## Contents

- [What is PayeeLock?](#what-is-payeelock) — Product overview
- [Problem and solution](#problem-and-solution) — Payment risk after approval
- [How PayeeLock works](#how-payeelock-works) — Sample workflow and Devnet proof
- [Product experience](#product-experience)
- [Devnet proof](#devnet-proof)
- [Development status](#development-status)
- [Evidence and scope](#evidence-and-scope)

<br />

## What is PayeeLock?

**PayeeLock is a Solana-based B2B payment verification prototype that checks approved invoice terms again at payment time.**

It helps finance and operations teams review invoices and track approvals, revisions and payment records. Changed terms require reapproval. PayeeLock rejects repeat payments for the same recorded invoice.

The public web app lets visitors try the workflow with sample data. A separate Solana Devnet proof records actual test-token payments.

<br />

## Problem and solution

If the amount or recipient changes after approval, the payment can differ from the invoice that was approved. Teams can also accidentally pay the same invoice twice.

PayeeLock checks the approved revision, recipient, token mint, exact amount and document hash at payment time. Changed terms require reapproval.

| Risk | PayeeLock |
| --- | --- |
| Terms change after approval | Invalidate stale approval and require reapproval |
| Incorrect payment terms | Check approved terms |
| Repeat payment of the same invoice | Reject an already-paid invoice |

<br />

## How PayeeLock works

The public web app lets visitors try invoice approval, revisions and sample receipts. The separate Devnet proof verifies payer and recipient approvals, test-token payment and transaction records.

[![How PayeeLock works: sample invoice review, approval and receipt; separate Devnet approvals, terms verification and test-token payment](assets/payeelock-workflow-en.png)](assets/payeelock-workflow-en.png)

*The public sample and Devnet proof are currently separate. Click the image to view it at full size.*

<br />

## Product experience

<a href="https://payeelock.krako.xyz/app"><img src="assets/workflow.jpg" alt="PayeeLock sample invoice workspace" width="100%"></a>

Review → approve → revise → reject stale terms → reapprove → payment result and receipt. The public web application is a sample workflow without real asset movement.

<img src="assets/use-cases.jpg" alt="Illustrative use cases: logistics, operations and finance" width="100%">

Illustrative use cases for freight settlement, contractor payments and finance teams. These are not customer case studies.

<br />

## Devnet proof

**December 9, 2026 — seven actual Solana Devnet transactions finalized**

| Verification | Result |
| --- | --- |
| Original invoice | 1,250 TEST |
| Revised invoice | 1,255 TEST |
| Stale approval attempt | StaleTerms (RPC simulation) |
| Final payment | 1,255 TEST — Finalized |
| Vault / recipient balance change | −1,255 / +1,255 TEST |
| Duplicate attempt | AlreadyPaid (RPC simulation) |

[All recorded Devnet transactions](https://hkalbertkim.github.io/payeelock-proof/devnet/) · [Finalized receipt](devnet/finalized-receipt.html) · [Solana Explorer transaction](https://explorer.solana.com/tx/4pzZWYcjwYKXonipXTEPxxgQttmmUzKyi5QJLicTA6JdzmizHHd2ztk9ueP9vVLFcrhoykZs8iDd6QQKudB3hu1W?cluster=devnet) · [Verification JSON](devnet/verification.json)

The two negative checks were Devnet RPC simulations, not broadcast transactions. This controlled execution used test tokens, not real USDC or Mainnet commercial payments.

<br />

## Development status

| Component | Recorded QA result |
| --- | --- |
| Public v7 build and integration | 59/59 |
| Independent read-only wallet capability checks | 11/11 |
| Public sample workflow | 13/13 |
| Sample PDF/JSON downloads | Verified |
| Controlled Devnet execution | 7 finalized transactions |
| Live payment in public web app | Not integrated |
| Mainnet | Not executed |

<br />

## Evidence and scope

<a href="https://hkalbertkim.github.io/payeelock-proof/"><img src="assets/local-proof.jpg" alt="Recorded local LiteSVM evidence viewer" width="100%"></a>

- [Local LiteSVM proof](index.html) — 1.000000 → 1.255000 TEST.
- [Trade documents PDF](trade-documents.pdf)
- [Local evidence checksums](SHA256SUMS.txt)
- [Devnet revision evidence](devnet/revision-proof.json)
- [Read-only wallet capabilities](https://payeelock.krako.xyz/wallet-check)

This repository publishes evidence, not the original application source. It does not claim real customer transactions, universal supplier identity verification, protection of payments outside PayeeLock, or Mainnet readiness. Do not send funds to addresses in the evidence.

<br />

<div align="center">

**PayeeLock · Built for Busan Solana Hackathon**

[한국어 · Korean](README.md) | English

</div>
