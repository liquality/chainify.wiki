# Interface: LiqualityHTLCInterface

[@liquality/evm](../wiki/@liquality.evm).[<internal>](../wiki/@liquality.evm.%3Cinternal%3E).LiqualityHTLCInterface

## Hierarchy

- `Interface`

  ↳ **`LiqualityHTLCInterface`**

## Table of contents

### Properties

- [contractName](../wiki/@liquality.evm.%3Cinternal%3E.LiqualityHTLCInterface#contractname)
- [events](../wiki/@liquality.evm.%3Cinternal%3E.LiqualityHTLCInterface#events)
- [functions](../wiki/@liquality.evm.%3Cinternal%3E.LiqualityHTLCInterface#functions)

### Methods

- [decodeFunctionResult](../wiki/@liquality.evm.%3Cinternal%3E.LiqualityHTLCInterface#decodefunctionresult)
- [encodeFunctionData](../wiki/@liquality.evm.%3Cinternal%3E.LiqualityHTLCInterface#encodefunctiondata)
- [getEvent](../wiki/@liquality.evm.%3Cinternal%3E.LiqualityHTLCInterface#getevent)

## Properties

### contractName

• **contractName**: ``"LiqualityHTLC"``

#### Defined in

evm/lib/typechain/LiqualityHTLC.ts:49

___

### events

• **events**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `Claim(bytes32,bytes32)` | `EventFragment` |
| `Initiate(bytes32,tuple)` | `EventFragment` |
| `Refund(bytes32)` | `EventFragment` |

#### Overrides

utils.Interface.events

#### Defined in

evm/lib/typechain/LiqualityHTLC.ts:73

___

### functions

• **functions**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `claim(bytes32,bytes32)` | `FunctionFragment` |
| `htlcs(bytes32)` | `FunctionFragment` |
| `initiate((uint256,uint256,bytes32,address,address,address))` | `FunctionFragment` |
| `refund(bytes32)` | `FunctionFragment` |

#### Overrides

utils.Interface.functions

#### Defined in

evm/lib/typechain/LiqualityHTLC.ts:50

## Methods

### decodeFunctionResult

▸ **decodeFunctionResult**(`functionFragment`, `data`): `Result`

#### Parameters

| Name | Type |
| :------ | :------ |
| `functionFragment` | ``"claim"`` |
| `data` | `BytesLike` |

#### Returns

`Result`

#### Overrides

utils.Interface.decodeFunctionResult

#### Defined in

evm/lib/typechain/LiqualityHTLC.ts:68

▸ **decodeFunctionResult**(`functionFragment`, `data`): `Result`

#### Parameters

| Name | Type |
| :------ | :------ |
| `functionFragment` | ``"htlcs"`` |
| `data` | `BytesLike` |

#### Returns

`Result`

#### Overrides

utils.Interface.decodeFunctionResult

#### Defined in

evm/lib/typechain/LiqualityHTLC.ts:69

▸ **decodeFunctionResult**(`functionFragment`, `data`): `Result`

#### Parameters

| Name | Type |
| :------ | :------ |
| `functionFragment` | ``"initiate"`` |
| `data` | `BytesLike` |

#### Returns

`Result`

#### Overrides

utils.Interface.decodeFunctionResult

#### Defined in

evm/lib/typechain/LiqualityHTLC.ts:70

▸ **decodeFunctionResult**(`functionFragment`, `data`): `Result`

#### Parameters

| Name | Type |
| :------ | :------ |
| `functionFragment` | ``"refund"`` |
| `data` | `BytesLike` |

#### Returns

`Result`

#### Overrides

utils.Interface.decodeFunctionResult

#### Defined in

evm/lib/typechain/LiqualityHTLC.ts:71

___

### encodeFunctionData

▸ **encodeFunctionData**(`functionFragment`, `values`): `string`

#### Parameters

| Name | Type |
| :------ | :------ |
| `functionFragment` | ``"claim"`` |
| `values` | [`BytesLike`, `BytesLike`] |

#### Returns

`string`

#### Overrides

utils.Interface.encodeFunctionData

#### Defined in

evm/lib/typechain/LiqualityHTLC.ts:57

▸ **encodeFunctionData**(`functionFragment`, `values`): `string`

#### Parameters

| Name | Type |
| :------ | :------ |
| `functionFragment` | ``"htlcs"`` |
| `values` | [`BytesLike`] |

#### Returns

`string`

#### Overrides

utils.Interface.encodeFunctionData

#### Defined in

evm/lib/typechain/LiqualityHTLC.ts:61

▸ **encodeFunctionData**(`functionFragment`, `values`): `string`

#### Parameters

| Name | Type |
| :------ | :------ |
| `functionFragment` | ``"initiate"`` |
| `values` | [[`HTLCDataStruct`](../wiki/@liquality.evm.%3Cinternal%3E#htlcdatastruct)] |

#### Returns

`string`

#### Overrides

utils.Interface.encodeFunctionData

#### Defined in

evm/lib/typechain/LiqualityHTLC.ts:62

▸ **encodeFunctionData**(`functionFragment`, `values`): `string`

#### Parameters

| Name | Type |
| :------ | :------ |
| `functionFragment` | ``"refund"`` |
| `values` | [`BytesLike`] |

#### Returns

`string`

#### Overrides

utils.Interface.encodeFunctionData

#### Defined in

evm/lib/typechain/LiqualityHTLC.ts:66

___

### getEvent

▸ **getEvent**(`nameOrSignatureOrTopic`): `EventFragment`

#### Parameters

| Name | Type |
| :------ | :------ |
| `nameOrSignatureOrTopic` | ``"Claim"`` |

#### Returns

`EventFragment`

#### Overrides

utils.Interface.getEvent

#### Defined in

evm/lib/typechain/LiqualityHTLC.ts:79

▸ **getEvent**(`nameOrSignatureOrTopic`): `EventFragment`

#### Parameters

| Name | Type |
| :------ | :------ |
| `nameOrSignatureOrTopic` | ``"Initiate"`` |

#### Returns

`EventFragment`

#### Overrides

utils.Interface.getEvent

#### Defined in

evm/lib/typechain/LiqualityHTLC.ts:80

▸ **getEvent**(`nameOrSignatureOrTopic`): `EventFragment`

#### Parameters

| Name | Type |
| :------ | :------ |
| `nameOrSignatureOrTopic` | ``"Refund"`` |

#### Returns

`EventFragment`

#### Overrides

utils.Interface.getEvent

#### Defined in

evm/lib/typechain/LiqualityHTLC.ts:81
