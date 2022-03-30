# Class: Fee

[@liquality/evm](../wiki/@liquality.evm).[<internal>](../wiki/@liquality.evm.%3Cinternal%3E).Fee

## Hierarchy

- **`Fee`**

  ↳ [`EIP1559FeeProvider`](../wiki/@liquality.evm.EIP1559FeeProvider)

## Implements

- [`FeeProvider`](../wiki/@liquality.evm.%3Cinternal%3E.FeeProvider)

## Table of contents

### Constructors

- [constructor](../wiki/@liquality.evm.%3Cinternal%3E.Fee#constructor)

### Properties

- [gasUnits](../wiki/@liquality.evm.%3Cinternal%3E.Fee#gasunits)

### Methods

- [getFees](../wiki/@liquality.evm.%3Cinternal%3E.Fee#getfees)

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

▸ `Abstract` **getFees**(): `Promise`<[`FeeDetails`](../wiki/@liquality.evm.%3Cinternal%3E.FeeDetails)\>

#### Returns

`Promise`<[`FeeDetails`](../wiki/@liquality.evm.%3Cinternal%3E.FeeDetails)\>

#### Implementation of

[FeeProvider](../wiki/@liquality.evm.%3Cinternal%3E.FeeProvider).[getFees](../wiki/@liquality.evm.%3Cinternal%3E.FeeProvider#getfees)

#### Defined in

client/dist/lib/Fee.d.ts:5
