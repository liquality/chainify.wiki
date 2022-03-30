# Class: BitcoinFeeApiProvider

[@liquality/bitcoin](../wiki/@liquality.bitcoin).BitcoinFeeApiProvider

## Hierarchy

- [`default`](../wiki/@liquality.bitcoin.%3Cinternal%3E.default)

  ↳ **`BitcoinFeeApiProvider`**

## Implements

- [`FeeProvider`](../wiki/@liquality.bitcoin.%3Cinternal%3E.FeeProvider)

## Table of contents

### Constructors

- [constructor](../wiki/@liquality.bitcoin.BitcoinFeeApiProvider#constructor)

### Properties

- [gasUnits](../wiki/@liquality.bitcoin.BitcoinFeeApiProvider#gasunits)

### Methods

- [getFees](../wiki/@liquality.bitcoin.BitcoinFeeApiProvider#getfees)

## Constructors

### constructor

• **new BitcoinFeeApiProvider**(`endpoint?`)

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `endpoint` | `string` | `'https://mempool.space/api/v1/fees/recommended'` |

#### Overrides

[default](../wiki/@liquality.bitcoin.%3Cinternal%3E.default).[constructor](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#constructor)

#### Defined in

[bitcoin/lib/fee/BitcoinFeeApiProvider.ts:7](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/fee/BitcoinFeeApiProvider.ts#L7)

## Properties

### gasUnits

• **gasUnits**: `BigNumber`

#### Inherited from

[default](../wiki/@liquality.bitcoin.%3Cinternal%3E.default).[gasUnits](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#gasunits)

#### Defined in

client/dist/lib/Fee.d.ts:3

## Methods

### getFees

▸ **getFees**(): `Promise`<[`FeeDetails`](../wiki/@liquality.bitcoin.%3Cinternal%3E.FeeDetails)\>

#### Returns

`Promise`<[`FeeDetails`](../wiki/@liquality.bitcoin.%3Cinternal%3E.FeeDetails)\>

#### Implementation of

[FeeProvider](../wiki/@liquality.bitcoin.%3Cinternal%3E.FeeProvider).[getFees](../wiki/@liquality.bitcoin.%3Cinternal%3E.FeeProvider#getfees)

#### Overrides

[default](../wiki/@liquality.bitcoin.%3Cinternal%3E.default).[getFees](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#getfees)

#### Defined in

[bitcoin/lib/fee/BitcoinFeeApiProvider.ts:12](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/fee/BitcoinFeeApiProvider.ts#L12)
