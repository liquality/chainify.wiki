# Interface: FeeProvider

[@liquality/client](../wiki/@liquality.client).[<internal>](../wiki/@liquality.client.%3Cinternal%3E).FeeProvider

## Implemented by

- [`Fee`](../wiki/@liquality.client.Fee)

## Table of contents

### Methods

- [getFees](../wiki/@liquality.client.%3Cinternal%3E.FeeProvider#getfees)

## Methods

### getFees

▸ **getFees**(): `Promise`<[`FeeDetails`](../wiki/@liquality.client.%3Cinternal%3E.FeeDetails)\>

#### Returns

`Promise`<[`FeeDetails`](../wiki/@liquality.client.%3Cinternal%3E.FeeDetails)\>

Resolves with an
 identifier for the broadcasted transaction.
 Rejects with InvalidProviderResponseError if provider's response is invalid.

#### Defined in

types/dist/lib/Fees.d.ts:24
