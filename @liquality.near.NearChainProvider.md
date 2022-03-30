# Class: NearChainProvider

[@liquality/near](../wiki/@liquality.near).NearChainProvider

## Hierarchy

- [`default`](../wiki/@liquality.near.%3Cinternal%3E.default)<`providers.JsonRpcProvider`\>

  ↳ **`NearChainProvider`**

## Table of contents

### Constructors

- [constructor](../wiki/@liquality.near.NearChainProvider#constructor)

### Properties

- [feeProvider](../wiki/@liquality.near.NearChainProvider#feeprovider)
- [network](../wiki/@liquality.near.NearChainProvider#network)
- [provider](../wiki/@liquality.near.NearChainProvider#provider)

### Methods

- [\_getBlockById](../wiki/@liquality.near.NearChainProvider#_getblockbyid)
- [getBalance](../wiki/@liquality.near.NearChainProvider#getbalance)
- [getBlockByHash](../wiki/@liquality.near.NearChainProvider#getblockbyhash)
- [getBlockByNumber](../wiki/@liquality.near.NearChainProvider#getblockbynumber)
- [getBlockHeight](../wiki/@liquality.near.NearChainProvider#getblockheight)
- [getFeeProvider](../wiki/@liquality.near.NearChainProvider#getfeeprovider)
- [getFees](../wiki/@liquality.near.NearChainProvider#getfees)
- [getNetwork](../wiki/@liquality.near.NearChainProvider#getnetwork)
- [getProvider](../wiki/@liquality.near.NearChainProvider#getprovider)
- [getTransactionByHash](../wiki/@liquality.near.NearChainProvider#gettransactionbyhash)
- [sendRawTransaction](../wiki/@liquality.near.NearChainProvider#sendrawtransaction)
- [sendRpcRequest](../wiki/@liquality.near.NearChainProvider#sendrpcrequest)
- [setFeeProvider](../wiki/@liquality.near.NearChainProvider#setfeeprovider)
- [setNetwork](../wiki/@liquality.near.NearChainProvider#setnetwork)
- [setProvider](../wiki/@liquality.near.NearChainProvider#setprovider)

## Constructors

### constructor

• **new NearChainProvider**(`network`, `provider?`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `network` | [`NearNetwork`](../wiki/@liquality.near.NearTypes.NearNetwork) |
| `provider?` | `JsonRpcProvider` |

#### Overrides

[default](../wiki/@liquality.near.%3Cinternal%3E.default).[constructor](../wiki/@liquality.near.%3Cinternal%3E.default#constructor)

#### Defined in

[near/lib/chain/NearChainProvider.ts:8](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/near/lib/chain/NearChainProvider.ts#L8)

## Properties

### feeProvider

• `Protected` **feeProvider**: [`default`](../wiki/@liquality.near.%3Cinternal%3E.default)

#### Inherited from

[default](../wiki/@liquality.near.%3Cinternal%3E.default).[feeProvider](../wiki/@liquality.near.%3Cinternal%3E.default#feeprovider)

#### Defined in

client/dist/lib/Chain.d.ts:11

___

### network

• `Protected` **network**: [`Network`](../wiki/@liquality.near.%3Cinternal%3E.Network)

#### Inherited from

[default](../wiki/@liquality.near.%3Cinternal%3E.default).[network](../wiki/@liquality.near.%3Cinternal%3E.default#network)

#### Defined in

client/dist/lib/Chain.d.ts:12

___

### provider

• `Protected` **provider**: `JsonRpcProvider`

#### Inherited from

[default](../wiki/@liquality.near.%3Cinternal%3E.default).[provider](../wiki/@liquality.near.%3Cinternal%3E.default#provider)

#### Defined in

client/dist/lib/Chain.d.ts:13

## Methods

### \_getBlockById

▸ **_getBlockById**(`blockId`, `includeTx`): `Promise`<[`Block`](../wiki/@liquality.near.%3Cinternal%3E.Block)<`BlockResult`, `any`\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `blockId` | `string` \| `number` |
| `includeTx` | `boolean` |

#### Returns

`Promise`<[`Block`](../wiki/@liquality.near.%3Cinternal%3E.Block)<`BlockResult`, `any`\>\>

#### Defined in

[near/lib/chain/NearChainProvider.ts:73](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/near/lib/chain/NearChainProvider.ts#L73)

___

### getBalance

▸ **getBalance**(`addresses`, `_assets`): `Promise`<`BigNumber`[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `addresses` | [`AddressType`](../wiki/@liquality.near.%3Cinternal%3E#addresstype)[] |
| `_assets` | [`Asset`](../wiki/@liquality.near.%3Cinternal%3E.Asset)[] |

#### Returns

`Promise`<`BigNumber`[]\>

#### Overrides

[default](../wiki/@liquality.near.%3Cinternal%3E.default).[getBalance](../wiki/@liquality.near.%3Cinternal%3E.default#getbalance)

#### Defined in

[near/lib/chain/NearChainProvider.ts:41](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/near/lib/chain/NearChainProvider.ts#L41)

___

### getBlockByHash

▸ **getBlockByHash**(`blockHash`, `includeTx?`): `Promise`<[`Block`](../wiki/@liquality.near.%3Cinternal%3E.Block)<`BlockResult`, [`Transaction`](../wiki/@liquality.near.%3Cinternal%3E.Transaction)<`any`\>\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `blockHash` | `string` |
| `includeTx?` | `boolean` |

#### Returns

`Promise`<[`Block`](../wiki/@liquality.near.%3Cinternal%3E.Block)<`BlockResult`, [`Transaction`](../wiki/@liquality.near.%3Cinternal%3E.Transaction)<`any`\>\>\>

#### Overrides

[default](../wiki/@liquality.near.%3Cinternal%3E.default).[getBlockByHash](../wiki/@liquality.near.%3Cinternal%3E.default#getblockbyhash)

#### Defined in

[near/lib/chain/NearChainProvider.ts:16](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/near/lib/chain/NearChainProvider.ts#L16)

___

### getBlockByNumber

▸ **getBlockByNumber**(`blockNumber?`, `includeTx?`): `Promise`<[`Block`](../wiki/@liquality.near.%3Cinternal%3E.Block)<`BlockResult`, [`Transaction`](../wiki/@liquality.near.%3Cinternal%3E.Transaction)<`any`\>\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `blockNumber?` | `number` |
| `includeTx?` | `boolean` |

#### Returns

`Promise`<[`Block`](../wiki/@liquality.near.%3Cinternal%3E.Block)<`BlockResult`, [`Transaction`](../wiki/@liquality.near.%3Cinternal%3E.Transaction)<`any`\>\>\>

#### Overrides

[default](../wiki/@liquality.near.%3Cinternal%3E.default).[getBlockByNumber](../wiki/@liquality.near.%3Cinternal%3E.default#getblockbynumber)

#### Defined in

[near/lib/chain/NearChainProvider.ts:20](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/near/lib/chain/NearChainProvider.ts#L20)

___

### getBlockHeight

▸ **getBlockHeight**(): `Promise`<`number`\>

#### Returns

`Promise`<`number`\>

#### Overrides

[default](../wiki/@liquality.near.%3Cinternal%3E.default).[getBlockHeight](../wiki/@liquality.near.%3Cinternal%3E.default#getblockheight)

#### Defined in

[near/lib/chain/NearChainProvider.ts:27](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/near/lib/chain/NearChainProvider.ts#L27)

___

### getFeeProvider

▸ **getFeeProvider**(): `Promise`<[`default`](../wiki/@liquality.near.%3Cinternal%3E.default)\>

Gets the fee provider

#### Returns

`Promise`<[`default`](../wiki/@liquality.near.%3Cinternal%3E.default)\>

#### Inherited from

[default](../wiki/@liquality.near.%3Cinternal%3E.default).[getFeeProvider](../wiki/@liquality.near.%3Cinternal%3E.default#getfeeprovider)

#### Defined in

client/dist/lib/Chain.d.ts:38

___

### getFees

▸ **getFees**(): `Promise`<[`FeeDetails`](../wiki/@liquality.near.%3Cinternal%3E.FeeDetails)\>

#### Returns

`Promise`<[`FeeDetails`](../wiki/@liquality.near.%3Cinternal%3E.FeeDetails)\>

The fee details - [FeeDetails](../wiki/@liquality.types.FeeDetails)

#### Overrides

[default](../wiki/@liquality.near.%3Cinternal%3E.default).[getFees](../wiki/@liquality.near.%3Cinternal%3E.default#getfees)

#### Defined in

[near/lib/chain/NearChainProvider.ts:59](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/near/lib/chain/NearChainProvider.ts#L59)

___

### getNetwork

▸ **getNetwork**(): [`Network`](../wiki/@liquality.near.%3Cinternal%3E.Network)

Gets the connected network

#### Returns

[`Network`](../wiki/@liquality.near.%3Cinternal%3E.Network)

#### Inherited from

[default](../wiki/@liquality.near.%3Cinternal%3E.default).[getNetwork](../wiki/@liquality.near.%3Cinternal%3E.default#getnetwork)

#### Defined in

client/dist/lib/Chain.d.ts:22

___

### getProvider

▸ **getProvider**(): `JsonRpcProvider`

Gets the chain specific provider

#### Returns

`JsonRpcProvider`

#### Inherited from

[default](../wiki/@liquality.near.%3Cinternal%3E.default).[getProvider](../wiki/@liquality.near.%3Cinternal%3E.default#getprovider)

#### Defined in

client/dist/lib/Chain.d.ts:26

___

### getTransactionByHash

▸ **getTransactionByHash**(`txHash`): `Promise`<[`Transaction`](../wiki/@liquality.near.%3Cinternal%3E.Transaction)<[`NearTxLog`](../wiki/@liquality.near.NearTypes.NearTxLog)\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `txHash` | `string` |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.near.%3Cinternal%3E.Transaction)<[`NearTxLog`](../wiki/@liquality.near.NearTypes.NearTxLog)\>\>

#### Overrides

[default](../wiki/@liquality.near.%3Cinternal%3E.default).[getTransactionByHash](../wiki/@liquality.near.%3Cinternal%3E.default#gettransactionbyhash)

#### Defined in

[near/lib/chain/NearChainProvider.ts:32](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/near/lib/chain/NearChainProvider.ts#L32)

___

### sendRawTransaction

▸ **sendRawTransaction**(`rawTransaction`): `Promise`<`string`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `rawTransaction` | `string` |

#### Returns

`Promise`<`string`\>

the transaction hash

#### Overrides

[default](../wiki/@liquality.near.%3Cinternal%3E.default).[sendRawTransaction](../wiki/@liquality.near.%3Cinternal%3E.default#sendrawtransaction)

#### Defined in

[near/lib/chain/NearChainProvider.ts:65](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/near/lib/chain/NearChainProvider.ts#L65)

___

### sendRpcRequest

▸ **sendRpcRequest**(`method`, `params`): `Promise`<`any`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `method` | `string` |
| `params` | `any`[] |

#### Returns

`Promise`<`any`\>

#### Overrides

[default](../wiki/@liquality.near.%3Cinternal%3E.default).[sendRpcRequest](../wiki/@liquality.near.%3Cinternal%3E.default#sendrpcrequest)

#### Defined in

[near/lib/chain/NearChainProvider.ts:69](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/near/lib/chain/NearChainProvider.ts#L69)

___

### setFeeProvider

▸ **setFeeProvider**(`feeProvider`): `Promise`<`void`\>

Sets the fee provider

#### Parameters

| Name | Type |
| :------ | :------ |
| `feeProvider` | [`default`](../wiki/@liquality.near.%3Cinternal%3E.default) |

#### Returns

`Promise`<`void`\>

#### Inherited from

[default](../wiki/@liquality.near.%3Cinternal%3E.default).[setFeeProvider](../wiki/@liquality.near.%3Cinternal%3E.default#setfeeprovider)

#### Defined in

client/dist/lib/Chain.d.ts:34

___

### setNetwork

▸ **setNetwork**(`network`): `void`

Sets the network

#### Parameters

| Name | Type |
| :------ | :------ |
| `network` | [`Network`](../wiki/@liquality.near.%3Cinternal%3E.Network) |

#### Returns

`void`

#### Inherited from

[default](../wiki/@liquality.near.%3Cinternal%3E.default).[setNetwork](../wiki/@liquality.near.%3Cinternal%3E.default#setnetwork)

#### Defined in

client/dist/lib/Chain.d.ts:18

___

### setProvider

▸ **setProvider**(`provider`): `Promise`<`void`\>

Sets the chain specific provider

#### Parameters

| Name | Type |
| :------ | :------ |
| `provider` | `JsonRpcProvider` |

#### Returns

`Promise`<`void`\>

#### Inherited from

[default](../wiki/@liquality.near.%3Cinternal%3E.default).[setProvider](../wiki/@liquality.near.%3Cinternal%3E.default#setprovider)

#### Defined in

client/dist/lib/Chain.d.ts:30
