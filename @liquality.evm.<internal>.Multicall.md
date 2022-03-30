# Interface: Multicall

[@liquality/evm](../wiki/@liquality.evm).[<internal>](../wiki/@liquality.evm.%3Cinternal%3E).Multicall

## Hierarchy

- `BaseContract`

  ↳ **`Multicall`**

## Table of contents

### Properties

- [callStatic](../wiki/@liquality.evm.%3Cinternal%3E.Multicall#callstatic)
- [contractName](../wiki/@liquality.evm.%3Cinternal%3E.Multicall#contractname)
- [estimateGas](../wiki/@liquality.evm.%3Cinternal%3E.Multicall#estimategas)
- [filters](../wiki/@liquality.evm.%3Cinternal%3E.Multicall#filters)
- [functions](../wiki/@liquality.evm.%3Cinternal%3E.Multicall#functions)
- [interface](../wiki/@liquality.evm.%3Cinternal%3E.Multicall#interface)
- [off](../wiki/@liquality.evm.%3Cinternal%3E.Multicall#off)
- [on](../wiki/@liquality.evm.%3Cinternal%3E.Multicall#on)
- [once](../wiki/@liquality.evm.%3Cinternal%3E.Multicall#once)
- [populateTransaction](../wiki/@liquality.evm.%3Cinternal%3E.Multicall#populatetransaction)
- [removeListener](../wiki/@liquality.evm.%3Cinternal%3E.Multicall#removelistener)

### Methods

- [aggregate](../wiki/@liquality.evm.%3Cinternal%3E.Multicall#aggregate)
- [attach](../wiki/@liquality.evm.%3Cinternal%3E.Multicall#attach)
- [connect](../wiki/@liquality.evm.%3Cinternal%3E.Multicall#connect)
- [deployed](../wiki/@liquality.evm.%3Cinternal%3E.Multicall#deployed)
- [getBlockHash](../wiki/@liquality.evm.%3Cinternal%3E.Multicall#getblockhash)
- [getCurrentBlockCoinbase](../wiki/@liquality.evm.%3Cinternal%3E.Multicall#getcurrentblockcoinbase)
- [getCurrentBlockDifficulty](../wiki/@liquality.evm.%3Cinternal%3E.Multicall#getcurrentblockdifficulty)
- [getCurrentBlockGasLimit](../wiki/@liquality.evm.%3Cinternal%3E.Multicall#getcurrentblockgaslimit)
- [getCurrentBlockTimestamp](../wiki/@liquality.evm.%3Cinternal%3E.Multicall#getcurrentblocktimestamp)
- [getEthBalance](../wiki/@liquality.evm.%3Cinternal%3E.Multicall#getethbalance)
- [getLastBlockHash](../wiki/@liquality.evm.%3Cinternal%3E.Multicall#getlastblockhash)
- [listeners](../wiki/@liquality.evm.%3Cinternal%3E.Multicall#listeners)
- [queryFilter](../wiki/@liquality.evm.%3Cinternal%3E.Multicall#queryfilter)
- [removeAllListeners](../wiki/@liquality.evm.%3Cinternal%3E.Multicall#removealllisteners)

## Properties

### callStatic

• **callStatic**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `aggregate` | (`calls`: [`CallStruct`](../wiki/@liquality.evm.%3Cinternal%3E.Multicall#callstruct)[], `overrides?`: `CallOverrides`) => `Promise`<[`BigNumber`, `string`[]] & { `blockNumber`: `BigNumber` ; `returnData`: `string`[]  }\> |
| `getBlockHash` | (`blockNumber`: `BigNumberish`, `overrides?`: `CallOverrides`) => `Promise`<`string`\> |
| `getCurrentBlockCoinbase` | (`overrides?`: `CallOverrides`) => `Promise`<`string`\> |
| `getCurrentBlockDifficulty` | (`overrides?`: `CallOverrides`) => `Promise`<`BigNumber`\> |
| `getCurrentBlockGasLimit` | (`overrides?`: `CallOverrides`) => `Promise`<`BigNumber`\> |
| `getCurrentBlockTimestamp` | (`overrides?`: `CallOverrides`) => `Promise`<`BigNumber`\> |
| `getEthBalance` | (`addr`: `string`, `overrides?`: `CallOverrides`) => `Promise`<`BigNumber`\> |
| `getLastBlockHash` | (`overrides?`: `CallOverrides`) => `Promise`<`string`\> |

#### Overrides

BaseContract.callStatic

#### Defined in

evm/lib/typechain/Multicall.ts:194

___

### contractName

• **contractName**: ``"Multicall"``

#### Defined in

evm/lib/typechain/Multicall.ts:109

___

### estimateGas

• **estimateGas**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `aggregate` | (`calls`: [`CallStruct`](../wiki/@liquality.evm.%3Cinternal%3E.Multicall#callstruct)[], `overrides?`: `Overrides` & { `from?`: `string` \| `Promise`<`string`\>  }) => `Promise`<`BigNumber`\> |
| `getBlockHash` | (`blockNumber`: `BigNumberish`, `overrides?`: `CallOverrides`) => `Promise`<`BigNumber`\> |
| `getCurrentBlockCoinbase` | (`overrides?`: `CallOverrides`) => `Promise`<`BigNumber`\> |
| `getCurrentBlockDifficulty` | (`overrides?`: `CallOverrides`) => `Promise`<`BigNumber`\> |
| `getCurrentBlockGasLimit` | (`overrides?`: `CallOverrides`) => `Promise`<`BigNumber`\> |
| `getCurrentBlockTimestamp` | (`overrides?`: `CallOverrides`) => `Promise`<`BigNumber`\> |
| `getEthBalance` | (`addr`: `string`, `overrides?`: `CallOverrides`) => `Promise`<`BigNumber`\> |
| `getLastBlockHash` | (`overrides?`: `CallOverrides`) => `Promise`<`BigNumber`\> |

#### Overrides

BaseContract.estimateGas

#### Defined in

evm/lib/typechain/Multicall.ts:222

___

### filters

• **filters**: `Object`

#### Overrides

BaseContract.filters

#### Defined in

evm/lib/typechain/Multicall.ts:220

___

### functions

• **functions**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `aggregate` | (`calls`: [`CallStruct`](../wiki/@liquality.evm.%3Cinternal%3E.Multicall#callstruct)[], `overrides?`: `Overrides` & { `from?`: `string` \| `Promise`<`string`\>  }) => `Promise`<`ContractTransaction`\> |
| `getBlockHash` | (`blockNumber`: `BigNumberish`, `overrides?`: `CallOverrides`) => `Promise`<[`string`] & { `blockHash`: `string`  }\> |
| `getCurrentBlockCoinbase` | (`overrides?`: `CallOverrides`) => `Promise`<[`string`] & { `coinbase`: `string`  }\> |
| `getCurrentBlockDifficulty` | (`overrides?`: `CallOverrides`) => `Promise`<[`BigNumber`] & { `difficulty`: `BigNumber`  }\> |
| `getCurrentBlockGasLimit` | (`overrides?`: `CallOverrides`) => `Promise`<[`BigNumber`] & { `gaslimit`: `BigNumber`  }\> |
| `getCurrentBlockTimestamp` | (`overrides?`: `CallOverrides`) => `Promise`<[`BigNumber`] & { `timestamp`: `BigNumber`  }\> |
| `getEthBalance` | (`addr`: `string`, `overrides?`: `CallOverrides`) => `Promise`<[`BigNumber`] & { `balance`: `BigNumber`  }\> |
| `getLastBlockHash` | (`overrides?`: `CallOverrides`) => `Promise`<[`string`] & { `blockHash`: `string`  }\> |

#### Overrides

BaseContract.functions

#### Defined in

evm/lib/typechain/Multicall.ts:135

___

### interface

• **interface**: [`MulticallInterface`](../wiki/@liquality.evm.%3Cinternal%3E.MulticallInterface)

#### Overrides

BaseContract.interface

#### Defined in

evm/lib/typechain/Multicall.ts:114

___

### off

• **off**: [`OnEvent`](../wiki/@liquality.evm.%3Cinternal%3E.OnEvent)<[`Multicall`](../wiki/@liquality.evm.%3Cinternal%3E.Multicall)\>

#### Overrides

BaseContract.off

#### Defined in

evm/lib/typechain/Multicall.ts:130

___

### on

• **on**: [`OnEvent`](../wiki/@liquality.evm.%3Cinternal%3E.OnEvent)<[`Multicall`](../wiki/@liquality.evm.%3Cinternal%3E.Multicall)\>

#### Overrides

BaseContract.on

#### Defined in

evm/lib/typechain/Multicall.ts:131

___

### once

• **once**: [`OnEvent`](../wiki/@liquality.evm.%3Cinternal%3E.OnEvent)<[`Multicall`](../wiki/@liquality.evm.%3Cinternal%3E.Multicall)\>

#### Overrides

BaseContract.once

#### Defined in

evm/lib/typechain/Multicall.ts:132

___

### populateTransaction

• **populateTransaction**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `aggregate` | (`calls`: [`CallStruct`](../wiki/@liquality.evm.%3Cinternal%3E.Multicall#callstruct)[], `overrides?`: `Overrides` & { `from?`: `string` \| `Promise`<`string`\>  }) => `Promise`<`PopulatedTransaction`\> |
| `getBlockHash` | (`blockNumber`: `BigNumberish`, `overrides?`: `CallOverrides`) => `Promise`<`PopulatedTransaction`\> |
| `getCurrentBlockCoinbase` | (`overrides?`: `CallOverrides`) => `Promise`<`PopulatedTransaction`\> |
| `getCurrentBlockDifficulty` | (`overrides?`: `CallOverrides`) => `Promise`<`PopulatedTransaction`\> |
| `getCurrentBlockGasLimit` | (`overrides?`: `CallOverrides`) => `Promise`<`PopulatedTransaction`\> |
| `getCurrentBlockTimestamp` | (`overrides?`: `CallOverrides`) => `Promise`<`PopulatedTransaction`\> |
| `getEthBalance` | (`addr`: `string`, `overrides?`: `CallOverrides`) => `Promise`<`PopulatedTransaction`\> |
| `getLastBlockHash` | (`overrides?`: `CallOverrides`) => `Promise`<`PopulatedTransaction`\> |

#### Overrides

BaseContract.populateTransaction

#### Defined in

evm/lib/typechain/Multicall.ts:246

___

### removeListener

• **removeListener**: [`OnEvent`](../wiki/@liquality.evm.%3Cinternal%3E.OnEvent)<[`Multicall`](../wiki/@liquality.evm.%3Cinternal%3E.Multicall)\>

#### Overrides

BaseContract.removeListener

#### Defined in

evm/lib/typechain/Multicall.ts:133

## Methods

### aggregate

▸ **aggregate**(`calls`, `overrides?`): `Promise`<`ContractTransaction`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `calls` | [`CallStruct`](../wiki/@liquality.evm.%3Cinternal%3E.Multicall#callstruct)[] |
| `overrides?` | `Overrides` & { `from?`: `string` \| `Promise`<`string`\>  } |

#### Returns

`Promise`<`ContractTransaction`\>

#### Defined in

evm/lib/typechain/Multicall.ts:172

___

### attach

▸ **attach**(`addressOrName`): [`Multicall`](../wiki/@liquality.evm.%3Cinternal%3E.Multicall)

#### Parameters

| Name | Type |
| :------ | :------ |
| `addressOrName` | `string` |

#### Returns

[`Multicall`](../wiki/@liquality.evm.%3Cinternal%3E.Multicall)

#### Overrides

BaseContract.attach

#### Defined in

evm/lib/typechain/Multicall.ts:111

___

### connect

▸ **connect**(`signerOrProvider`): [`Multicall`](../wiki/@liquality.evm.%3Cinternal%3E.Multicall)

#### Parameters

| Name | Type |
| :------ | :------ |
| `signerOrProvider` | `string` \| `Provider` \| `Signer` |

#### Returns

[`Multicall`](../wiki/@liquality.evm.%3Cinternal%3E.Multicall)

#### Overrides

BaseContract.connect

#### Defined in

evm/lib/typechain/Multicall.ts:110

___

### deployed

▸ **deployed**(): `Promise`<[`Multicall`](../wiki/@liquality.evm.%3Cinternal%3E.Multicall)\>

#### Returns

`Promise`<[`Multicall`](../wiki/@liquality.evm.%3Cinternal%3E.Multicall)\>

#### Overrides

BaseContract.deployed

#### Defined in

evm/lib/typechain/Multicall.ts:112

___

### getBlockHash

▸ **getBlockHash**(`blockNumber`, `overrides?`): `Promise`<`string`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `blockNumber` | `BigNumberish` |
| `overrides?` | `CallOverrides` |

#### Returns

`Promise`<`string`\>

#### Defined in

evm/lib/typechain/Multicall.ts:177

___

### getCurrentBlockCoinbase

▸ **getCurrentBlockCoinbase**(`overrides?`): `Promise`<`string`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `overrides?` | `CallOverrides` |

#### Returns

`Promise`<`string`\>

#### Defined in

evm/lib/typechain/Multicall.ts:182

___

### getCurrentBlockDifficulty

▸ **getCurrentBlockDifficulty**(`overrides?`): `Promise`<`BigNumber`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `overrides?` | `CallOverrides` |

#### Returns

`Promise`<`BigNumber`\>

#### Defined in

evm/lib/typechain/Multicall.ts:184

___

### getCurrentBlockGasLimit

▸ **getCurrentBlockGasLimit**(`overrides?`): `Promise`<`BigNumber`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `overrides?` | `CallOverrides` |

#### Returns

`Promise`<`BigNumber`\>

#### Defined in

evm/lib/typechain/Multicall.ts:186

___

### getCurrentBlockTimestamp

▸ **getCurrentBlockTimestamp**(`overrides?`): `Promise`<`BigNumber`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `overrides?` | `CallOverrides` |

#### Returns

`Promise`<`BigNumber`\>

#### Defined in

evm/lib/typechain/Multicall.ts:188

___

### getEthBalance

▸ **getEthBalance**(`addr`, `overrides?`): `Promise`<`BigNumber`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `addr` | `string` |
| `overrides?` | `CallOverrides` |

#### Returns

`Promise`<`BigNumber`\>

#### Defined in

evm/lib/typechain/Multicall.ts:190

___

### getLastBlockHash

▸ **getLastBlockHash**(`overrides?`): `Promise`<`string`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `overrides?` | `CallOverrides` |

#### Returns

`Promise`<`string`\>

#### Defined in

evm/lib/typechain/Multicall.ts:192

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

evm/lib/typechain/Multicall.ts:122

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

evm/lib/typechain/Multicall.ts:125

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

evm/lib/typechain/Multicall.ts:116

___

### removeAllListeners

▸ **removeAllListeners**<`TEvent`\>(`eventFilter`): [`Multicall`](../wiki/@liquality.evm.%3Cinternal%3E.Multicall)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `TEvent` | extends [`TypedEvent`](../wiki/@liquality.evm.%3Cinternal%3E.TypedEvent)<`any`, `any`, `TEvent`\> |

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventFilter` | [`TypedEventFilter`](../wiki/@liquality.evm.%3Cinternal%3E.TypedEventFilter)<`TEvent`\> |

#### Returns

[`Multicall`](../wiki/@liquality.evm.%3Cinternal%3E.Multicall)

#### Overrides

BaseContract.removeAllListeners

#### Defined in

evm/lib/typechain/Multicall.ts:126

▸ **removeAllListeners**(`eventName?`): [`Multicall`](../wiki/@liquality.evm.%3Cinternal%3E.Multicall)

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName?` | `string` |

#### Returns

[`Multicall`](../wiki/@liquality.evm.%3Cinternal%3E.Multicall)

#### Overrides

BaseContract.removeAllListeners

#### Defined in

evm/lib/typechain/Multicall.ts:129
