# Class: Fee

[@liquality/bitcoin](../wiki/@liquality.bitcoin).[<internal>](../wiki/@liquality.bitcoin.%3Cinternal%3E).Fee

## Hierarchy

- **`Fee`**

  ↳ [`BitcoinFeeApiProvider`](../wiki/@liquality.bitcoin.BitcoinFeeApiProvider)

## Implements

- [`FeeProvider`](../wiki/@liquality.bitcoin.%3Cinternal%3E.FeeProvider)

## Table of contents

### Constructors

- [constructor](../wiki/@liquality.bitcoin.%3Cinternal%3E.Fee#constructor)

### Properties

- [gasUnits](../wiki/@liquality.bitcoin.%3Cinternal%3E.Fee#gasunits)

### Methods

- [getFees](../wiki/@liquality.bitcoin.%3Cinternal%3E.Fee#getfees)

## Constructors

### constructor

• **new Fee**(`gasUnits?`)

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

▸ `Abstract` **getFees**(): `Promise`<[`FeeDetails`](../wiki/@liquality.bitcoin.%3Cinternal%3E.FeeDetails)\>

#### Returns

`Promise`<[`FeeDetails`](../wiki/@liquality.bitcoin.%3Cinternal%3E.FeeDetails)\>

#### Implementation of

[FeeProvider](../wiki/@liquality.bitcoin.%3Cinternal%3E.FeeProvider).[getFees](../wiki/@liquality.bitcoin.%3Cinternal%3E.FeeProvider#getfees)

#### Defined in

client/dist/lib/Fee.d.ts:5
