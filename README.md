# Voting

A simple Solana voting dApp built with Anchor.

## Overview

This repository contains an Anchor program that manages polls, candidates, and voting on Solana.

The smart contract supports:
- `init_poll`: create a poll with a name, description, start time, and end time.
- `init_candidate`: register a candidate for a specific poll.
- `vote`: submit a vote for a candidate while the poll is active.

## Repository structure

- `Anchor.toml` — Anchor configuration and localnet settings.
- `Cargo.toml` — workspace manifest for the Rust packages.
- `programs/voting/` — Anchor program source code.
- `tests/` — Anchor test suite.
- `migrations/` — deployment scripts.
- `app/` — optional frontend or client code (if provided).

## Requirements

- Rust toolchain with `cargo`
- Solana CLI
- Anchor CLI
- Node.js / Yarn
- A Solana wallet keypair configured at `~/.config/solana/id.json`

## Setup

1. Install dependencies:

```bash
yarn install
```

2. Verify Anchor and Solana are configured:

```bash
anchor --version
solana --version
```

3. Confirm localnet or devnet cluster settings in `Anchor.toml`.

## Build

Compile the Anchor program:

```bash
anchor build
```

## Deploy

Deploy to the configured cluster (default is `localnet`):

```bash
anchor deploy
```

To deploy to devnet or another cluster, override provider settings or use the `--provider.cluster` flag:

```bash
anchor deploy --provider.cluster devnet
```

## Test

Run the Anchor test suite:

```bash
yarn test
```

The `Anchor.toml` script also defines:

```bash
yarn run ts-mocha -p ./tsconfig.json -t 1000000 "tests/**/*.ts"
```

## Program usage

### Create a poll

Use `init_poll` with:
- `poll_id` (u64)
- `start` (u64 timestamp)
- `end` (u64 timestamp)
- `name` (String)
- `description` (String)

### Add a candidate

Use `init_candidate` with:
- `poll_id` (u64)
- `candidate_name` (String)

### Vote

Use `vote` with:
- `poll_id` (u64)
- `candidate` (String)

Voting is only accepted after `poll_voting_start` and before `poll_voting_end`.

## Notes

- Candidate accounts are derived by PDA from `poll_id` and candidate name.
- Poll accounts are derived by PDA from `poll` and `poll_id`.
- The program does not currently enforce unique candidate names across polls.

## License

This project is licensed under the ISC License.
