# Interface: FeeProvider

[@liquality/evm-ledger](../wiki/@liquality.evm-ledger).[<internal>](../wiki/@liquality.evm-ledger.%3Cinternal%3E).FeeProvider

## Implemented by

- [`default`](../wiki/@liquality.evm-ledger.%3Cinternal%3E.default)

## Table of contents

### Methods

- [getFees](../wiki/@liquality.evm-ledger.%3Cinternal%3E.FeeProvider#getfees)

## Methods

### getFees

▸ **getFees**(): `Promise`<[`FeeDetails`](../wiki/@liquality.evm-ledger.%3Cinternal%3E.FeeDetails)\>

#### Returns

`Promise`<[`FeeDetails`](../wiki/@liquality.evm-ledger.%3Cinternal%3E.FeeDetails)\>

Resolves with an
 identifier for the broadcasted transaction.
 Rejects with InvalidProviderResponseError if provider's response is invalid.

#### Defined in

types/dist/lib/Fees.d.ts:24
