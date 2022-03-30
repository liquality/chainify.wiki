# Interface: LiqualityHTLC

[@liquality/evm](../wiki/@liquality.evm).[<internal>](../wiki/@liquality.evm.%3Cinternal%3E).LiqualityHTLC

## Hierarchy

- `BaseContract`

  ↳ **`LiqualityHTLC`**

## Table of contents

### Properties

- [callStatic](../wiki/@liquality.evm.%3Cinternal%3E.LiqualityHTLC#callstatic)
- [contractName](../wiki/@liquality.evm.%3Cinternal%3E.LiqualityHTLC#contractname)
- [estimateGas](../wiki/@liquality.evm.%3Cinternal%3E.LiqualityHTLC#estimategas)
- [filters](../wiki/@liquality.evm.%3Cinternal%3E.LiqualityHTLC#filters)
- [functions](../wiki/@liquality.evm.%3Cinternal%3E.LiqualityHTLC#functions)
- [interface](../wiki/@liquality.evm.%3Cinternal%3E.LiqualityHTLC#interface)
- [off](../wiki/@liquality.evm.%3Cinternal%3E.LiqualityHTLC#off)
- [on](../wiki/@liquality.evm.%3Cinternal%3E.LiqualityHTLC#on)
- [once](../wiki/@liquality.evm.%3Cinternal%3E.LiqualityHTLC#once)
- [populateTransaction](../wiki/@liquality.evm.%3Cinternal%3E.LiqualityHTLC#populatetransaction)
- [removeListener](../wiki/@liquality.evm.%3Cinternal%3E.LiqualityHTLC#removelistener)

### Methods

- [attach](../wiki/@liquality.evm.%3Cinternal%3E.LiqualityHTLC#attach)
- [claim](../wiki/@liquality.evm.%3Cinternal%3E.LiqualityHTLC#claim)
- [connect](../wiki/@liquality.evm.%3Cinternal%3E.LiqualityHTLC#connect)
- [deployed](../wiki/@liquality.evm.%3Cinternal%3E.LiqualityHTLC#deployed)
- [htlcs](../wiki/@liquality.evm.%3Cinternal%3E.LiqualityHTLC#htlcs)
- [initiate](../wiki/@liquality.evm.%3Cinternal%3E.LiqualityHTLC#initiate)
- [listeners](../wiki/@liquality.evm.%3Cinternal%3E.LiqualityHTLC#listeners)
- [queryFilter](../wiki/@liquality.evm.%3Cinternal%3E.LiqualityHTLC#queryfilter)
- [refund](../wiki/@liquality.evm.%3Cinternal%3E.LiqualityHTLC#refund)
- [removeAllListeners](../wiki/@liquality.evm.%3Cinternal%3E.LiqualityHTLC#removealllisteners)

## Properties

### callStatic

• **callStatic**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `claim` | (`id`: `BytesLike`, `secret`: `BytesLike`, `overrides?`: `CallOverrides`) => `Promise`<`void`\> |
| `htlcs` | (`arg0`: `BytesLike`, `overrides?`: `CallOverrides`) => `Promise`<[`BigNumber`, `BigNumber`, `string`, `string`, `string`, `string`] & { `amount`: `BigNumber` ; `expiration`: `BigNumber` ; `recipientAddress`: `string` ; `refundAddress`: `string` ; `secretHash`: `string` ; `tokenAddress`: `string`  }\> |
| `initiate` | (`htlc`: [`HTLCDataStruct`](../wiki/@liquality.evm.%3Cinternal%3E#htlcdatastruct), `overrides?`: `CallOverrides`) => `Promise`<`string`\> |
| `refund` | (`id`: `BytesLike`, `overrides?`: `CallOverrides`) => `Promise`<`void`\> |

#### Overrides

BaseContract.callStatic

#### Defined in

evm/lib/typechain/LiqualityHTLC.ts:191

___

### contractName

• **contractName**: ``"LiqualityHTLC"``

#### Defined in

evm/lib/typechain/LiqualityHTLC.ts:103

___

### estimateGas

• **estimateGas**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `claim` | (`id`: `BytesLike`, `secret`: `BytesLike`, `overrides?`: `Overrides` & { `from?`: `string` \| `Promise`<`string`\>  }) => `Promise`<`BigNumber`\> |
| `htlcs` | (`arg0`: `BytesLike`, `overrides?`: `CallOverrides`) => `Promise`<`BigNumber`\> |
| `initiate` | (`htlc`: [`HTLCDataStruct`](../wiki/@liquality.evm.%3Cinternal%3E#htlcdatastruct), `overrides?`: `PayableOverrides` & { `from?`: `string` \| `Promise`<`string`\>  }) => `Promise`<`BigNumber`\> |
| `refund` | (`id`: `BytesLike`, `overrides?`: `Overrides` & { `from?`: `string` \| `Promise`<`string`\>  }) => `Promise`<`BigNumber`\> |

#### Overrides

BaseContract.estimateGas

#### Defined in

evm/lib/typechain/LiqualityHTLC.ts:234

___

### filters

• **filters**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `Claim` | (`id?`: `BytesLike`, `secret?`: ``null``) => [`ClaimEventFilter`](../wiki/@liquality.evm.%3Cinternal%3E#claimeventfilter) |
| `Claim(bytes32,bytes32)` | (`id?`: `BytesLike`, `secret?`: ``null``) => [`ClaimEventFilter`](../wiki/@liquality.evm.%3Cinternal%3E#claimeventfilter) |
| `Initiate` | (`id?`: ``null``, `htlc?`: ``null``) => [`InitiateEventFilter`](../wiki/@liquality.evm.%3Cinternal%3E#initiateeventfilter) |
| `Initiate(bytes32,tuple)` | (`id?`: ``null``, `htlc?`: ``null``) => [`InitiateEventFilter`](../wiki/@liquality.evm.%3Cinternal%3E#initiateeventfilter) |
| `Refund` | (`id?`: `BytesLike`) => [`RefundEventFilter`](../wiki/@liquality.evm.%3Cinternal%3E#refundeventfilter) |
| `Refund(bytes32)` | (`id?`: `BytesLike`) => [`RefundEventFilter`](../wiki/@liquality.evm.%3Cinternal%3E#refundeventfilter) |

#### Overrides

BaseContract.filters

#### Defined in

evm/lib/typechain/LiqualityHTLC.ts:220

___

### functions

• **functions**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `claim` | (`id`: `BytesLike`, `secret`: `BytesLike`, `overrides?`: `Overrides` & { `from?`: `string` \| `Promise`<`string`\>  }) => `Promise`<`ContractTransaction`\> |
| `htlcs` | (`arg0`: `BytesLike`, `overrides?`: `CallOverrides`) => `Promise`<[`BigNumber`, `BigNumber`, `string`, `string`, `string`, `string`] & { `amount`: `BigNumber` ; `expiration`: `BigNumber` ; `recipientAddress`: `string` ; `refundAddress`: `string` ; `secretHash`: `string` ; `tokenAddress`: `string`  }\> |
| `initiate` | (`htlc`: [`HTLCDataStruct`](../wiki/@liquality.evm.%3Cinternal%3E#htlcdatastruct), `overrides?`: `PayableOverrides` & { `from?`: `string` \| `Promise`<`string`\>  }) => `Promise`<`ContractTransaction`\> |
| `refund` | (`id`: `BytesLike`, `overrides?`: `Overrides` & { `from?`: `string` \| `Promise`<`string`\>  }) => `Promise`<`ContractTransaction`\> |

#### Overrides

BaseContract.functions

#### Defined in

evm/lib/typechain/LiqualityHTLC.ts:129

___

### interface

• **interface**: [`LiqualityHTLCInterface`](../wiki/@liquality.evm.%3Cinternal%3E.LiqualityHTLCInterface)

#### Overrides

BaseContract.interface

#### Defined in

evm/lib/typechain/LiqualityHTLC.ts:108

___

### off

• **off**: [`OnEvent`](../wiki/@liquality.evm.%3Cinternal%3E.OnEvent)<[`LiqualityHTLC`](../wiki/@liquality.evm.%3Cinternal%3E.LiqualityHTLC)\>

#### Overrides

BaseContract.off

#### Defined in

evm/lib/typechain/LiqualityHTLC.ts:124

___

### on

• **on**: [`OnEvent`](../wiki/@liquality.evm.%3Cinternal%3E.OnEvent)<[`LiqualityHTLC`](../wiki/@liquality.evm.%3Cinternal%3E.LiqualityHTLC)\>

#### Overrides

BaseContract.on

#### Defined in

evm/lib/typechain/LiqualityHTLC.ts:125

___

### once

• **once**: [`OnEvent`](../wiki/@liquality.evm.%3Cinternal%3E.OnEvent)<[`LiqualityHTLC`](../wiki/@liquality.evm.%3Cinternal%3E.LiqualityHTLC)\>

#### Overrides

BaseContract.once

#### Defined in

evm/lib/typechain/LiqualityHTLC.ts:126

___

### populateTransaction

• **populateTransaction**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `claim` | (`id`: `BytesLike`, `secret`: `BytesLike`, `overrides?`: `Overrides` & { `from?`: `string` \| `Promise`<`string`\>  }) => `Promise`<`PopulatedTransaction`\> |
| `htlcs` | (`arg0`: `BytesLike`, `overrides?`: `CallOverrides`) => `Promise`<`PopulatedTransaction`\> |
| `initiate` | (`htlc`: [`HTLCDataStruct`](../wiki/@liquality.evm.%3Cinternal%3E#htlcdatastruct), `overrides?`: `PayableOverrides` & { `from?`: `string` \| `Promise`<`string`\>  }) => `Promise`<`PopulatedTransaction`\> |
| `refund` | (`id`: `BytesLike`, `overrides?`: `Overrides` & { `from?`: `string` \| `Promise`<`string`\>  }) => `Promise`<`PopulatedTransaction`\> |

#### Overrides

BaseContract.populateTransaction

#### Defined in

evm/lib/typechain/LiqualityHTLC.ts:254

___

### removeListener

• **removeListener**: [`OnEvent`](../wiki/@liquality.evm.%3Cinternal%3E.OnEvent)<[`LiqualityHTLC`](../wiki/@liquality.evm.%3Cinternal%3E.LiqualityHTLC)\>

#### Overrides

BaseContract.removeListener

#### Defined in

evm/lib/typechain/LiqualityHTLC.ts:127

## Methods

### attach

▸ **attach**(`addressOrName`): [`LiqualityHTLC`](../wiki/@liquality.evm.%3Cinternal%3E.LiqualityHTLC)

#### Parameters

| Name | Type |
| :------ | :------ |
| `addressOrName` | `string` |

#### Returns

[`LiqualityHTLC`](../wiki/@liquality.evm.%3Cinternal%3E.LiqualityHTLC)

#### Overrides

BaseContract.attach

#### Defined in

evm/lib/typechain/LiqualityHTLC.ts:105

___

### claim

▸ **claim**(`id`, `secret`, `overrides?`): `Promise`<`ContractTransaction`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `id` | `BytesLike` |
| `secret` | `BytesLike` |
| `overrides?` | `Overrides` & { `from?`: `string` \| `Promise`<`string`\>  } |

#### Returns

`Promise`<`ContractTransaction`\>

#### Defined in

evm/lib/typechain/LiqualityHTLC.ts:161

___

### connect

▸ **connect**(`signerOrProvider`): [`LiqualityHTLC`](../wiki/@liquality.evm.%3Cinternal%3E.LiqualityHTLC)

#### Parameters

| Name | Type |
| :------ | :------ |
| `signerOrProvider` | `string` \| `Provider` \| `Signer` |

#### Returns

[`LiqualityHTLC`](../wiki/@liquality.evm.%3Cinternal%3E.LiqualityHTLC)

#### Overrides

BaseContract.connect

#### Defined in

evm/lib/typechain/LiqualityHTLC.ts:104

___

### deployed

▸ **deployed**(): `Promise`<[`LiqualityHTLC`](../wiki/@liquality.evm.%3Cinternal%3E.LiqualityHTLC)\>

#### Returns

`Promise`<[`LiqualityHTLC`](../wiki/@liquality.evm.%3Cinternal%3E.LiqualityHTLC)\>

#### Overrides

BaseContract.deployed

#### Defined in

evm/lib/typechain/LiqualityHTLC.ts:106

___

### htlcs

▸ **htlcs**(`arg0`, `overrides?`): `Promise`<[`BigNumber`, `BigNumber`, `string`, `string`, `string`, `string`] & { `amount`: `BigNumber` ; `expiration`: `BigNumber` ; `recipientAddress`: `string` ; `refundAddress`: `string` ; `secretHash`: `string` ; `tokenAddress`: `string`  }\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `arg0` | `BytesLike` |
| `overrides?` | `CallOverrides` |

#### Returns

`Promise`<[`BigNumber`, `BigNumber`, `string`, `string`, `string`, `string`] & { `amount`: `BigNumber` ; `expiration`: `BigNumber` ; `recipientAddress`: `string` ; `refundAddress`: `string` ; `secretHash`: `string` ; `tokenAddress`: `string`  }\>

#### Defined in

evm/lib/typechain/LiqualityHTLC.ts:167

___

### initiate

▸ **initiate**(`htlc`, `overrides?`): `Promise`<`ContractTransaction`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `htlc` | [`HTLCDataStruct`](../wiki/@liquality.evm.%3Cinternal%3E#htlcdatastruct) |
| `overrides?` | `PayableOverrides` & { `from?`: `string` \| `Promise`<`string`\>  } |

#### Returns

`Promise`<`ContractTransaction`\>

#### Defined in

evm/lib/typechain/LiqualityHTLC.ts:181

___

### listeners

▸ **listeners**<`TEvent`\>(`eventFilter?`): [`TypedListener`](../wiki/@liquality.evm.%3Cinternal%3E.TypedListener)<`TEvent`\>[]

#### Type parameters

| Name | Type |
| :------ | :------ |
| `TEvent` | extends [`TypedEvent`](../wiki/@liquality.evm.%3Cinternal%3E.TypedEvent)<`any`, `any`, `TEvent`\> |

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventFilter?` | [`TypedEventFilter`](../wiki/@liquality.evm.%3Cinternal%3E.TypedEventFilter)<`TEvent`\> |

#### Returns

[`TypedListener`](../wiki/@liquality.evm.%3Cinternal%3E.TypedListener)<`TEvent`\>[]

#### Overrides

BaseContract.listeners

#### Defined in

evm/lib/typechain/LiqualityHTLC.ts:116

▸ **listeners**(`eventName?`): `Listener`[]

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName?` | `string` |

#### Returns

`Listener`[]

#### Overrides

BaseContract.listeners

#### Defined in

evm/lib/typechain/LiqualityHTLC.ts:119

___

### queryFilter

▸ **queryFilter**<`TEvent`\>(`event`, `fromBlockOrBlockhash?`, `toBlock?`): `Promise`<`TEvent`[]\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `TEvent` | extends [`TypedEvent`](../wiki/@liquality.evm.%3Cinternal%3E.TypedEvent)<`any`, `any`, `TEvent`\> |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | [`TypedEventFilter`](../wiki/@liquality.evm.%3Cinternal%3E.TypedEventFilter)<`TEvent`\> |
| `fromBlockOrBlockhash?` | `string` \| `number` |
| `toBlock?` | `string` \| `number` |

#### Returns

`Promise`<`TEvent`[]\>

#### Overrides

BaseContract.queryFilter

#### Defined in

evm/lib/typechain/LiqualityHTLC.ts:110

___

### refund

▸ **refund**(`id`, `overrides?`): `Promise`<`ContractTransaction`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `id` | `BytesLike` |
| `overrides?` | `Overrides` & { `from?`: `string` \| `Promise`<`string`\>  } |

#### Returns

`Promise`<`ContractTransaction`\>

#### Defined in

evm/lib/typechain/LiqualityHTLC.ts:186

___

### removeAllListeners

▸ **removeAllListeners**<`TEvent`\>(`eventFilter`): [`LiqualityHTLC`](../wiki/@liquality.evm.%3Cinternal%3E.LiqualityHTLC)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `TEvent` | extends [`TypedEvent`](../wiki/@liquality.evm.%3Cinternal%3E.TypedEvent)<`any`, `any`, `TEvent`\> |

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventFilter` | [`TypedEventFilter`](../wiki/@liquality.evm.%3Cinternal%3E.TypedEventFilter)<`TEvent`\> |

#### Returns

[`LiqualityHTLC`](../wiki/@liquality.evm.%3Cinternal%3E.LiqualityHTLC)

#### Overrides

BaseContract.removeAllListeners

#### Defined in

evm/lib/typechain/LiqualityHTLC.ts:120

▸ **removeAllListeners**(`eventName?`): [`LiqualityHTLC`](../wiki/@liquality.evm.%3Cinternal%3E.LiqualityHTLC)

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName?` | `string` |

#### Returns

[`LiqualityHTLC`](../wiki/@liquality.evm.%3Cinternal%3E.LiqualityHTLC)

#### Overrides

BaseContract.removeAllListeners

#### Defined in

evm/lib/typechain/LiqualityHTLC.ts:123
