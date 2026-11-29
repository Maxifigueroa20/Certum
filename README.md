<div align="center">

<img src="frontend/public/favicon.svg" alt="Certum" width="108" height="108" />

<h1>Certum</h1>

**Verifiable institutional credentials on Solana. Issued by institutions, audited by anyone.**

[![Solana Devnet](https://img.shields.io/badge/Solana-Devnet-1B3B8B.svg)](https://explorer.solana.com/address/22zoJMtdu4tQc2PzL74ZUT7FrwgB1Udec8DdW4yw4BdG?cluster=devnet)
[![SAS Protocol](https://img.shields.io/badge/Protocol-Solana%20Attestation%20Service-F5B731.svg)](https://explorer.solana.com/address/22zoJMtdu4tQc2PzL74ZUT7FrwgB1Udec8DdW4yw4BdG?cluster=devnet)
[![Anchor 0.32.3](https://img.shields.io/badge/Anchor-0.32.3-10141D.svg)](programs/certum_attest)
[![License: GPLv3](https://img.shields.io/badge/License-GPLv3-1B3B8B.svg)](LICENSE)

Certum is an open-source credentialing platform built natively on the **Solana Attestation Service (SAS)**. Universities, technical bootcamps, accreditation boards, and public agencies sign and anchor tamper-proof diplomas, licenses, and civic records directly from their own wallet. Graduates, employers, and auditors verify any record in seconds with no wallet login required and export a 2x HiDPI PNG certificate snapshot.

Built for the **Dev3pack Global Hackathon**.

[Live App](https://certum-attest.vercel.app) · [Public Verifier](https://certum-attest.vercel.app/verify) · [Issuance Console](https://certum-attest.vercel.app/issue)

</div>

## The problem

Academic degrees, bootcamp certificates, and professional licenses still travel as static PDFs or live behind closed institutional portals. Hiring teams cannot tell whether a credential was forged without emailing a registrar, graduates lose access when portals shut down, and custodial credential platforms force institutions to trust a middleman with their signing authority.

## How it works

1. **Authorize & Categorize.** The issuing institution connects Phantom on Solana Devnet, selects a category (`Academic Degree`, `Bootcamp & Cohort`, `Professional License`, or `Public & Civic Record`), and fills in the recipient, dates, and public summary.
2. **Pre-Flight Devnet Guard.** Before building the transaction, Certum checks live Devnet balance and opens an explicit Devnet confirmation modal. Every transaction uses `solana:devnet` blockhashes, so Mainnet funds can never be spent.
3. **Anchor SAS Accounts.** Certum derives the deterministic `Credential PDA`, `Schema PDA`, and `Attestation PDA` under the official Solana Attestation Service program (`22zoJMtdu4tQc2PzL74ZUT7FrwgB1Udec8DdW4yw4BdG`). Unlike memo-only proofs, every field lives inside a structured Borsh account on-chain.
4. **Sync Automatically.** Whenever an issuer reconnects their wallet, Certum queries `getProgramAccounts` (`memcmp` at byte offset `33`) to recover every attestation issued under their `Credential PDA`.
5. **Verify & Export Anywhere.** Anyone with the 44-character `Attestation PDA` or verification link audits SAS ownership, PDA seeds, authorized signer membership, schema status, and expiry without connecting a wallet, then downloads or shares a rendered PNG certificate card.

## For judges: try it in two minutes

1. Open the **Public Verifier** (`/verify`) and click **Load Sample Credential Card** or paste any Devnet `Attestation PDA` to inspect the 5 on-chain cryptographic checks and download the 2x HiDPI PNG snapshot.
2. To issue a real on-chain attestation, switch Phantom to **Solana Devnet** (`Settings -> Developer Settings -> Testnet Mode`) and request test SOL from [faucet.solana.com](https://faucet.solana.com).
3. Open **Issue Credential** (`/issue`), connect Phantom, pick a category (or click **Fill Sample**), confirm the Devnet pre-flight modal, review the simulated compute units and rent, and approve the transaction.
4. Click **Open in Public Verifier** on the confirmation receipt to inspect the live Devnet account and shareable verification link.

## Repository layout

```text
frontend/                  React 19 + Vite + TypeScript + Bootstrap 5 web application
programs/certum_attest/    Anchor 0.32.3 CPI wrapper & on-chain SAS verifier (Rust)
Anchor.toml                Anchor workspace configuration
Cargo.toml                 Rust workspace manifest
```

## Tech stack

| Layer | Choice |
| --- | --- |
| On-chain protocol | Solana Attestation Service (`22zoJMtdu4tQc2PzL74ZUT7FrwgB1Udec8DdW4yw4BdG`) on Devnet |
| Rust program | Anchor `0.32.3`, `solana-attestation-service-client` `1.0.9`, Borsh `1.5.5` |
| Solana client | `@solana/kit` `8.6`, `@solana/react` `8.6`, `@solana/kit-plugin-rpc`, `@solana/kit-plugin-wallet`, `@solana/attestation` `2.1.0` |
| Frontend | React 19, Vite 7, TypeScript 5.9, Bootstrap 5.3.9, Bootstrap Icons, Motion, Sonner, Fontsource (`Onest Variable`, `JetBrains Mono Variable`) |
| Export | Client-side 2x HiDPI HTML5 Canvas PNG renderer + Web Share API |

## Running locally & tests

```sh
# Rust program unit tests (Borsh round-trip + SAS link validation)
cargo test --manifest-path Cargo.toml

# Frontend dependencies, unit tests, production build, and dev server
npm --prefix frontend install
npm --prefix frontend test
npm --prefix frontend run build
npm --prefix frontend run dev
```

## License

Released under the [GNU General Public License v3.0](LICENSE).
