# Class: default

[@liquality/bitcoin-ledger](../wiki/@liquality.bitcoin-ledger).[<internal>](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E).default

## Implements

- [`FeeProvider`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.FeeProvider)

## Table of contents

### Constructors

- [constructor](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.default#constructor)

### Properties

- [gasUnits](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.default#gasunits)

### Methods

- [getFees](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.default#getfees)

## Constructors

### constructor

• **new default**(`gasUnits?`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `gasUnits?` | `BigNumber` |

#### Defined in

client/dist/lib/Fee.d.ts:4

## Properties

### gasUnits

• **gasUnits**: `BigNumber`

#### Defined in

client/dist/lib/Fee.d.ts:3

## Methods

### getFees

▸ `Abstract` **getFees**(): `Promise`<[`FeeDetails`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.FeeDetails)\>

#### Returns

`Promise`<[`FeeDetails`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.FeeDetails)\>

#### Implementation of

[FeeProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.FeeProvider).[getFees](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.FeeProvider#getfees)

#### Defined in

client/dist/lib/Fee.d.ts:5
