# Greeter indexer on Fuel

_Please refer to the [documentation website](https://docs.envio.dev) for a thorough guide on all Envio indexer features_

This repo holds a Sway `Greeter` contract (`contract/`) and an Envio HyperIndex indexer for it (`indexer/`, envio 3.20.0).

## Local usage

Requires Node.js 22.15 or newer, [pnpm](https://pnpm.io/) and Docker.

1. Clone the repository

   ```sh
   git clone git@github.com:enviodev/fuel-greeter.git
   ```

2. Open the indexer

   ```sh
   cd fuel-greeter/indexer
   ```

3. Install dependencies and generate types

   ```sh
   pnpm i
   pnpm codegen
   ```

4. Run the tests, or run the indexer

   ```sh
   pnpm test
   pnpm dev
   ```

5. Open http://localhost:8080 to see the GraphQL Playground. The local password is `testing`.

## About the ABI

The indexer reads `indexer/abis/greeter-abi.json`, which uses the Fuel JSON ABI spec v1 (`"specVersion": "1"`) that forc 0.63.0 and newer emit. envio 3 only reads this format.

`contract/sway-contract/out/debug/greeter-abi.json` is the original forc 0.60 build output of the deployed contract, in the older ABI format, kept for reference. Both files list the same log IDs for `NewGreeting` and `ClearGreeting`, so the indexer matches the deployed contract's logs. If you change the contract, rebuild it with forc 0.63.0 or newer and copy the new ABI into `indexer/abis/`.

For AI coding agents: see https://docs.envio.dev/docs/HyperIndex-LLM/hyperindex-complete for the current HyperIndex API.
