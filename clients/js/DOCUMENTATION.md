# JavaScript Client for Marketplace

A web3.js 2.0 compatible JavaScript library for interacting with the Marketplace program.

---

## Getting Started

Install the library:

```sh
npm install @tensor-foundation/marketplace
```

Import in your project:

```js
import * as marketplace from '@tensor-foundation/marketplace';
```

---

## API Overview

- [Manual APIs (src/hooked)](#manual-apis-srchooked)
  - [Nullable Address Utilities](#nullable-address-utilities)
  - [PDA Utilities](#pda-utilities)
  - [Resolvers](#resolvers)
- [Generated APIs](#generated-apis)
  - [Accounts](#accounts)
  - [Errors](#errors)
  - [Instructions](#instructions)
  - [Types](#types)
- [Usage Examples](#usage-examples)
- [Further Reading](#further-reading)

---

## Manual APIs (`src/hooked`)

### Nullable Address Utilities

#### Types
- `NullableAddress`: `Address | null`
- `NullableAddressArgs`: Alias for `NullableAddress`

#### Functions
- `getNullableAddressEncoder()`: Returns an encoder for a nullable address (32 bytes, null encoded as all-ones address).
- `getNullableAddressDecoder()`: Returns a decoder for a nullable address.
- `getNullableAddressCodec()`: Returns a codec (encoder + decoder) for a nullable address.

#### Example
```js
import { getNullableAddressCodec } from '@tensor-foundation/marketplace';

const codec = getNullableAddressCodec();
const encoded = codec.encode(null); // Encodes null as default address
const [decoded] = codec.decode(encoded); // Decodes back to null
```

---

### PDA Utilities

#### Types
- `TreeAuthoritySeeds`: `{ merkleTree: Address }`
- `FeeVaultSeeds`: `{ address: Address }`

#### Functions
- `findTreeAuthorityPda(seeds, config?)`: Finds the PDA for a tree authority.
- `findFeeVaultPda(seeds)`: Finds the PDA for a fee vault.

#### Example
```js
import { findTreeAuthorityPda } from '@tensor-foundation/marketplace';

const pda = await findTreeAuthorityPda({ merkleTree: '...' });
```

---

### Resolvers

#### Functions
- `resolveBidIdOnCreate({ programAddress, accounts, args })`: Resolves a bid ID on creation.
- `resolveCreatorPath({ args })`: Maps creators to account metas.
- `resolveProofPath({ args })`: Maps proof addresses to account metas.
- `resolveRemainingSignerWithOwnerOrDelegate({ accounts })`: Resolves the remaining signer from owner or delegate.
- `resolveRemainingSignerWithSellerOrDelegate({ accounts })`: Resolves the remaining signer from seller or delegate.
- `resolveEdition({ accounts })`: Resolves the edition PDA.

#### Example
```js
import { resolveCreatorPath } from '@tensor-foundation/marketplace';

const metas = resolveCreatorPath({ args: { creators: [[address, 100]] } });
```

---

## Generated APIs

### Accounts

Each account type (e.g., `AssetListState`) provides:
- Type definitions: `AssetListState`, `AssetListStateArgs`
- Codec helpers: `getAssetListStateEncoder()`, `getAssetListStateDecoder()`, `getAssetListStateCodec()`
- Fetchers: `fetchAssetListState()`, `fetchMaybeAssetListState()`, `fetchAllAssetListState()`, `fetchAllMaybeAssetListState()`, `fetchAssetListStateFromSeeds()`, `fetchMaybeAssetListStateFromSeeds()`

#### Example
```js
import { fetchAssetListState } from '@tensor-foundation/marketplace';

const account = await fetchAssetListState(rpc, address);
```

---

### Errors

Error files (e.g., `tensorMarketplace.ts`) export error codes and helpers:
- Error constants: `TENSOR_MARKETPLACE_ERROR__ARITHMETIC_ERROR`, ...
- Type: `TensorMarketplaceError`
- Message helper: `getTensorMarketplaceErrorMessage(code)`
- Type guard: `isTensorMarketplaceError(error, transactionMessage, code?)`

#### Example
```js
import { getTensorMarketplaceErrorMessage } from '@tensor-foundation/marketplace';

const msg = getTensorMarketplaceErrorMessage(code);
```

---

### Instructions

Each instruction (e.g., `bid`) provides:
- Type definitions: `BidInstruction`, `BidInstructionData`, ...
- Builders: `getBidInstructionAsync(input, config?)`, `getBidInstruction(input, config?)`
- Parsers: `parseBidInstruction(instruction)`

#### Example
```js
import { getBidInstructionAsync } from '@tensor-foundation/marketplace';

const ix = await getBidInstructionAsync({
  owner: mySigner,
  bidState: myBidState,
  target: ...,
  targetId: ...,
  amount: 1000n,
});
```

---

### Types

The `types` directory provides shared types and field definitions used throughout the API. These are re-exported for convenience.

---

## Usage Examples

### Fetching an Account
```js
import { fetchAssetListState } from '@tensor-foundation/marketplace';
const account = await fetchAssetListState(rpc, address);
```

### Building and Sending an Instruction
```js
import { getBidInstructionAsync } from '@tensor-foundation/marketplace';
const ix = await getBidInstructionAsync({
  owner: mySigner,
  bidState: myBidState,
  target: ...,
  targetId: ...,
  amount: 1000n,
});
// Send ix using your preferred Solana transaction library
```

### Handling Errors
```js
import { isTensorMarketplaceError, getTensorMarketplaceErrorMessage } from '@tensor-foundation/marketplace';

try {
  // ...
} catch (e) {
  if (isTensorMarketplaceError(e, txMsg, code)) {
    console.error(getTensorMarketplaceErrorMessage(code));
  }
}
```

---

## Further Reading

- [Generated TypeDoc Documentation](https://marketplace-js-docs.vercel.app)
- [CONTRIBUTING.md](./CONTRIBUTING.md)

For more details, explore the generated TypeDoc or the source files in `src/hooked` and `src/generated`.