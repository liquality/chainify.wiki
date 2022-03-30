# Interface: FeeProvider

[@liquality/bitcoin](../wiki/@liquality.bitcoin).[<internal>](../wiki/@liquality.bitcoin.%3Cinternal%3E).FeeProvider

## Implemented by

- [`BitcoinFeeApiProvider`](../wiki/@liquality.bitcoin.BitcoinFeeApiProvider)
- [`default`](../wiki/@liquality.bitcoin.%3Cinternal%3E.default)

## Table of contents

### Methods

- [getFees](../wiki/@liquality.bitcoin.%3Cinternal%3E.FeeProvider#getfees)

## Methods

### getFees

▸ **getFees**(): `Promise`<[`FeeDetails`](../wiki/@liquality.bitcoin.%3Cinternal%3E.FeeDetails)\>

#### Returns

`Promise`<[`FeeDetails`](../wiki/@liquality.bitcoin.%3Cinternal%3E.FeeDetails)\>

Resolves with an
 identifier for the broadcasted transaction.
 Rejects with InvalidProviderResponseError if provider's response is invalid.

#### Defined in

types/dist/lib/Fees.d.ts:24
