# Class: Fee

[@liquality/terra](../wiki/@liquality.terra).[<internal>](../wiki/@liquality.terra.%3Cinternal%3E).Fee

## Implements

- [`FeeProvider`](../wiki/@liquality.terra.%3Cinternal%3E.FeeProvider)

## Table of contents

### Constructors

- [constructor](../wiki/@liquality.terra.%3Cinternal%3E.Fee#constructor)

### Properties

- [gasUnits](../wiki/@liquality.terra.%3Cinternal%3E.Fee#gasunits)

### Methods

- [getFees](../wiki/@liquality.terra.%3Cinternal%3E.Fee#getfees)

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

▸ `Abstract` **getFees**(): `Promise`<[`FeeDetails`](../wiki/@liquality.terra.%3Cinternal%3E.FeeDetails)\>

#### Returns

`Promise`<[`FeeDetails`](../wiki/@liquality.terra.%3Cinternal%3E.FeeDetails)\>

#### Implementation of

[FeeProvider](../wiki/@liquality.terra.%3Cinternal%3E.FeeProvider).[getFees](../wiki/@liquality.terra.%3Cinternal%3E.FeeProvider#getfees)

#### Defined in

client/dist/lib/Fee.d.ts:5
