# Class: TerraChainProvider

[@liquality/terra](../wiki/@liquality.terra).TerraChainProvider

## Hierarchy

- [`default`](../wiki/@liquality.terra.%3Cinternal%3E.default)<`LCDClient`\>

  ↳ **`TerraChainProvider`**

## Table of contents

### Constructors

- [constructor](../wiki/@liquality.terra.TerraChainProvider#constructor)

### Properties

- [feeProvider](../wiki/@liquality.terra.TerraChainProvider#feeprovider)
- [network](../wiki/@liquality.terra.TerraChainProvider#network)
- [provider](../wiki/@liquality.terra.TerraChainProvider#provider)

### Methods

- [getBalance](../wiki/@liquality.terra.TerraChainProvider#getbalance)
- [getBlockByHash](../wiki/@liquality.terra.TerraChainProvider#getblockbyhash)
- [getBlockByNumber](../wiki/@liquality.terra.TerraChainProvider#getblockbynumber)
- [getBlockHeight](../wiki/@liquality.terra.TerraChainProvider#getblockheight)
- [getFeeProvider](../wiki/@liquality.terra.TerraChainProvider#getfeeprovider)
- [getFees](../wiki/@liquality.terra.TerraChainProvider#getfees)
- [getNetwork](../wiki/@liquality.terra.TerraChainProvider#getnetwork)
- [getProvider](../wiki/@liquality.terra.TerraChainProvider#getprovider)
- [getTransactionByHash](../wiki/@liquality.terra.TerraChainProvider#gettransactionbyhash)
- [sendRawTransaction](../wiki/@liquality.terra.TerraChainProvider#sendrawtransaction)
- [sendRpcRequest](../wiki/@liquality.terra.TerraChainProvider#sendrpcrequest)
- [setFeeProvider](../wiki/@liquality.terra.TerraChainProvider#setfeeprovider)
- [setNetwork](../wiki/@liquality.terra.TerraChainProvider#setnetwork)
- [setProvider](../wiki/@liquality.terra.TerraChainProvider#setprovider)

## Constructors

### constructor

• **new TerraChainProvider**(`network`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `network` | [`TerraNetwork`](../wiki/@liquality.terra.TerraTypes.TerraNetwork) |

#### Overrides

[default](../wiki/@liquality.terra.%3Cinternal%3E.default).[constructor](../wiki/@liquality.terra.%3Cinternal%3E.default#constructor)

#### Defined in

[terra/lib/chain/TerraChainProvider.ts:10](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/terra/lib/chain/TerraChainProvider.ts#L10)

## Properties

### feeProvider

• `Protected` **feeProvider**: [`default`](../wiki/@liquality.terra.%3Cinternal%3E.default)

#### Inherited from

[default](../wiki/@liquality.terra.%3Cinternal%3E.default).[feeProvider](../wiki/@liquality.terra.%3Cinternal%3E.default#feeprovider)

#### Defined in

client/dist/lib/Chain.d.ts:11

___

### network

• `Protected` **network**: [`Network`](../wiki/@liquality.terra.%3Cinternal%3E.Network)

#### Inherited from

[default](../wiki/@liquality.terra.%3Cinternal%3E.default).[network](../wiki/@liquality.terra.%3Cinternal%3E.default#network)

#### Defined in

client/dist/lib/Chain.d.ts:12

___

### provider

• `Protected` **provider**: `LCDClient`

#### Inherited from

[default](../wiki/@liquality.terra.%3Cinternal%3E.default).[provider](../wiki/@liquality.terra.%3Cinternal%3E.default#provider)

#### Defined in

client/dist/lib/Chain.d.ts:13

## Methods

### getBalance

▸ **getBalance**(`addresses`, `assets`): `Promise`<`BigNumber`[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `addresses` | [`AddressType`](../wiki/@liquality.terra.%3Cinternal%3E#addresstype)[] |
| `assets` | [`Asset`](../wiki/@liquality.terra.%3Cinternal%3E.Asset)[] |

#### Returns

`Promise`<`BigNumber`[]\>

#### Overrides

[default](../wiki/@liquality.terra.%3Cinternal%3E.default).[getBalance](../wiki/@liquality.terra.%3Cinternal%3E.default#getbalance)

#### Defined in

[terra/lib/chain/TerraChainProvider.ts:44](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/terra/lib/chain/TerraChainProvider.ts#L44)

___

### getBlockByHash

▸ **getBlockByHash**(`_blockHash`, `_includeTx?`): `Promise`<[`Block`](../wiki/@liquality.terra.%3Cinternal%3E.Block)<`BlockInfo`, [`TerraTxInfo`](../wiki/@liquality.terra.TerraTypes.TerraTxInfo)\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `_blockHash` | `string` |
| `_includeTx?` | `boolean` |

#### Returns

`Promise`<[`Block`](../wiki/@liquality.terra.%3Cinternal%3E.Block)<`BlockInfo`, [`TerraTxInfo`](../wiki/@liquality.terra.TerraTypes.TerraTxInfo)\>\>

#### Overrides

[default](../wiki/@liquality.terra.%3Cinternal%3E.default).[getBlockByHash](../wiki/@liquality.terra.%3Cinternal%3E.default#getblockbyhash)

#### Defined in

[terra/lib/chain/TerraChainProvider.ts:83](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/terra/lib/chain/TerraChainProvider.ts#L83)

___

### getBlockByNumber

▸ **getBlockByNumber**(`blockNumber?`, `includeTx?`): `Promise`<[`Block`](../wiki/@liquality.terra.%3Cinternal%3E.Block)<`BlockInfo`, [`TerraTxInfo`](../wiki/@liquality.terra.TerraTypes.TerraTxInfo)\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `blockNumber?` | `number` |
| `includeTx?` | `boolean` |

#### Returns

`Promise`<[`Block`](../wiki/@liquality.terra.%3Cinternal%3E.Block)<`BlockInfo`, [`TerraTxInfo`](../wiki/@liquality.terra.TerraTypes.TerraTxInfo)\>\>

#### Overrides

[default](../wiki/@liquality.terra.%3Cinternal%3E.default).[getBlockByNumber](../wiki/@liquality.terra.%3Cinternal%3E.default#getblockbynumber)

#### Defined in

[terra/lib/chain/TerraChainProvider.ts:15](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/terra/lib/chain/TerraChainProvider.ts#L15)

___

### getBlockHeight

▸ **getBlockHeight**(): `Promise`<`number`\>

#### Returns

`Promise`<`number`\>

#### Overrides

[default](../wiki/@liquality.terra.%3Cinternal%3E.default).[getBlockHeight](../wiki/@liquality.terra.%3Cinternal%3E.default#getblockheight)

#### Defined in

[terra/lib/chain/TerraChainProvider.ts:28](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/terra/lib/chain/TerraChainProvider.ts#L28)

___

### getFeeProvider

▸ **getFeeProvider**(): `Promise`<[`default`](../wiki/@liquality.terra.%3Cinternal%3E.default)\>

Gets the fee provider

#### Returns

`Promise`<[`default`](../wiki/@liquality.terra.%3Cinternal%3E.default)\>

#### Inherited from

[default](../wiki/@liquality.terra.%3Cinternal%3E.default).[getFeeProvider](../wiki/@liquality.terra.%3Cinternal%3E.default#getfeeprovider)

#### Defined in

client/dist/lib/Chain.d.ts:38

___

### getFees

▸ **getFees**(): `Promise`<[`FeeDetails`](../wiki/@liquality.terra.%3Cinternal%3E.FeeDetails)\>

#### Returns

`Promise`<[`FeeDetails`](../wiki/@liquality.terra.%3Cinternal%3E.FeeDetails)\>

The fee details - [FeeDetails](../wiki/@liquality.types.FeeDetails)

#### Overrides

[default](../wiki/@liquality.terra.%3Cinternal%3E.default).[getFees](../wiki/@liquality.terra.%3Cinternal%3E.default#getfees)

#### Defined in

[terra/lib/chain/TerraChainProvider.ts:74](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/terra/lib/chain/TerraChainProvider.ts#L74)

___

### getNetwork

▸ **getNetwork**(): [`Network`](../wiki/@liquality.terra.%3Cinternal%3E.Network)

Gets the connected network

#### Returns

[`Network`](../wiki/@liquality.terra.%3Cinternal%3E.Network)

#### Inherited from

[default](../wiki/@liquality.terra.%3Cinternal%3E.default).[getNetwork](../wiki/@liquality.terra.%3Cinternal%3E.default#getnetwork)

#### Defined in

client/dist/lib/Chain.d.ts:22

___

### getProvider

▸ **getProvider**(): `LCDClient`

Gets the chain specific provider

#### Returns

`LCDClient`

#### Inherited from

[default](../wiki/@liquality.terra.%3Cinternal%3E.default).[getProvider](../wiki/@liquality.terra.%3Cinternal%3E.default#getprovider)

#### Defined in

client/dist/lib/Chain.d.ts:26

___

### getTransactionByHash

▸ **getTransactionByHash**(`txHash`): `Promise`<[`Transaction`](../wiki/@liquality.terra.%3Cinternal%3E.Transaction)<[`TerraTxInfo`](../wiki/@liquality.terra.TerraTypes.TerraTxInfo)\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `txHash` | `string` |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.terra.%3Cinternal%3E.Transaction)<[`TerraTxInfo`](../wiki/@liquality.terra.TerraTypes.TerraTxInfo)\>\>

#### Overrides

[default](../wiki/@liquality.terra.%3Cinternal%3E.default).[getTransactionByHash](../wiki/@liquality.terra.%3Cinternal%3E.default#gettransactionbyhash)

#### Defined in

[terra/lib/chain/TerraChainProvider.ts:33](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/terra/lib/chain/TerraChainProvider.ts#L33)

___

### sendRawTransaction

▸ **sendRawTransaction**(`_rawTransaction`): `Promise`<`string`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `_rawTransaction` | `string` |

#### Returns

`Promise`<`string`\>

the transaction hash

#### Overrides

[default](../wiki/@liquality.terra.%3Cinternal%3E.default).[sendRawTransaction](../wiki/@liquality.terra.%3Cinternal%3E.default#sendrawtransaction)

#### Defined in

[terra/lib/chain/TerraChainProvider.ts:87](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/terra/lib/chain/TerraChainProvider.ts#L87)

___

### sendRpcRequest

▸ **sendRpcRequest**(`method`, `params`): `Promise`<`any`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `method` | keyof [`APIRequester`](../wiki/@liquality.terra.%3Cinternal%3E.APIRequester) |
| `params` | `any`[] |

#### Returns

`Promise`<`any`\>

#### Overrides

[default](../wiki/@liquality.terra.%3Cinternal%3E.default).[sendRpcRequest](../wiki/@liquality.terra.%3Cinternal%3E.default#sendrpcrequest)

#### Defined in

[terra/lib/chain/TerraChainProvider.ts:78](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/terra/lib/chain/TerraChainProvider.ts#L78)

___

### setFeeProvider

▸ **setFeeProvider**(`feeProvider`): `Promise`<`void`\>

Sets the fee provider

#### Parameters

| Name | Type |
| :------ | :------ |
| `feeProvider` | [`default`](../wiki/@liquality.terra.%3Cinternal%3E.default) |

#### Returns

`Promise`<`void`\>

#### Inherited from

[default](../wiki/@liquality.terra.%3Cinternal%3E.default).[setFeeProvider](../wiki/@liquality.terra.%3Cinternal%3E.default#setfeeprovider)

#### Defined in

client/dist/lib/Chain.d.ts:34

___

### setNetwork

▸ **setNetwork**(`network`): `void`

Sets the network

#### Parameters

| Name | Type |
| :------ | :------ |
| `network` | [`Network`](../wiki/@liquality.terra.%3Cinternal%3E.Network) |

#### Returns

`void`

#### Inherited from

[default](../wiki/@liquality.terra.%3Cinternal%3E.default).[setNetwork](../wiki/@liquality.terra.%3Cinternal%3E.default#setnetwork)

#### Defined in

client/dist/lib/Chain.d.ts:18

___

### setProvider

▸ **setProvider**(`provider`): `Promise`<`void`\>

Sets the chain specific provider

#### Parameters

| Name | Type |
| :------ | :------ |
| `provider` | `LCDClient` |

#### Returns

`Promise`<`void`\>

#### Inherited from

[default](../wiki/@liquality.terra.%3Cinternal%3E.default).[setProvider](../wiki/@liquality.terra.%3Cinternal%3E.default#setprovider)

#### Defined in

client/dist/lib/Chain.d.ts:30
