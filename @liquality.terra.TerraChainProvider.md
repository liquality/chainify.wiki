# Class: TerraChainProvider

[@liquality/terra](../wiki/@liquality.terra).TerraChainProvider

## Hierarchy

- [`Chain`](../wiki/@liquality.terra.%3Cinternal%3E.Chain)<`LCDClient`\>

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

[Chain](../wiki/@liquality.terra.%3Cinternal%3E.Chain).[constructor](../wiki/@liquality.terra.%3Cinternal%3E.Chain#constructor)

#### Defined in

[terra/lib/chain/TerraChainProvider.ts:10](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/terra/lib/chain/TerraChainProvider.ts#L10)

## Properties

### feeProvider

• `Protected` **feeProvider**: [`Fee`](../wiki/@liquality.terra.%3Cinternal%3E.Fee)

#### Inherited from

[Chain](../wiki/@liquality.terra.%3Cinternal%3E.Chain).[feeProvider](../wiki/@liquality.terra.%3Cinternal%3E.Chain#feeprovider)

#### Defined in

client/dist/lib/Chain.d.ts:11

___

### network

• `Protected` **network**: [`Network`](../wiki/@liquality.terra.%3Cinternal%3E.Network)

#### Inherited from

[Chain](../wiki/@liquality.terra.%3Cinternal%3E.Chain).[network](../wiki/@liquality.terra.%3Cinternal%3E.Chain#network)

#### Defined in

client/dist/lib/Chain.d.ts:12

___

### provider

• `Protected` **provider**: `LCDClient`

#### Inherited from

[Chain](../wiki/@liquality.terra.%3Cinternal%3E.Chain).[provider](../wiki/@liquality.terra.%3Cinternal%3E.Chain#provider)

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

[Chain](../wiki/@liquality.terra.%3Cinternal%3E.Chain).[getBalance](../wiki/@liquality.terra.%3Cinternal%3E.Chain#getbalance)

#### Defined in

[terra/lib/chain/TerraChainProvider.ts:44](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/terra/lib/chain/TerraChainProvider.ts#L44)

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

[Chain](../wiki/@liquality.terra.%3Cinternal%3E.Chain).[getBlockByHash](../wiki/@liquality.terra.%3Cinternal%3E.Chain#getblockbyhash)

#### Defined in

[terra/lib/chain/TerraChainProvider.ts:83](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/terra/lib/chain/TerraChainProvider.ts#L83)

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

[Chain](../wiki/@liquality.terra.%3Cinternal%3E.Chain).[getBlockByNumber](../wiki/@liquality.terra.%3Cinternal%3E.Chain#getblockbynumber)

#### Defined in

[terra/lib/chain/TerraChainProvider.ts:15](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/terra/lib/chain/TerraChainProvider.ts#L15)

___

### getBlockHeight

▸ **getBlockHeight**(): `Promise`<`number`\>

#### Returns

`Promise`<`number`\>

#### Overrides

[Chain](../wiki/@liquality.terra.%3Cinternal%3E.Chain).[getBlockHeight](../wiki/@liquality.terra.%3Cinternal%3E.Chain#getblockheight)

#### Defined in

[terra/lib/chain/TerraChainProvider.ts:28](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/terra/lib/chain/TerraChainProvider.ts#L28)

___

### getFeeProvider

▸ **getFeeProvider**(): `Promise`<[`Fee`](../wiki/@liquality.terra.%3Cinternal%3E.Fee)\>

Gets the fee provider

#### Returns

`Promise`<[`Fee`](../wiki/@liquality.terra.%3Cinternal%3E.Fee)\>

#### Inherited from

[Chain](../wiki/@liquality.terra.%3Cinternal%3E.Chain).[getFeeProvider](../wiki/@liquality.terra.%3Cinternal%3E.Chain#getfeeprovider)

#### Defined in

client/dist/lib/Chain.d.ts:38

___

### getFees

▸ **getFees**(): `Promise`<[`FeeDetails`](../wiki/@liquality.terra.%3Cinternal%3E.FeeDetails)\>

#### Returns

`Promise`<[`FeeDetails`](../wiki/@liquality.terra.%3Cinternal%3E.FeeDetails)\>

The fee details - [FeeDetails](../wiki/@liquality.types.FeeDetails)

#### Overrides

[Chain](../wiki/@liquality.terra.%3Cinternal%3E.Chain).[getFees](../wiki/@liquality.terra.%3Cinternal%3E.Chain#getfees)

#### Defined in

[terra/lib/chain/TerraChainProvider.ts:74](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/terra/lib/chain/TerraChainProvider.ts#L74)

___

### getNetwork

▸ **getNetwork**(): [`Network`](../wiki/@liquality.terra.%3Cinternal%3E.Network)

Gets the connected network

#### Returns

[`Network`](../wiki/@liquality.terra.%3Cinternal%3E.Network)

#### Inherited from

[Chain](../wiki/@liquality.terra.%3Cinternal%3E.Chain).[getNetwork](../wiki/@liquality.terra.%3Cinternal%3E.Chain#getnetwork)

#### Defined in

client/dist/lib/Chain.d.ts:22

___

### getProvider

▸ **getProvider**(): `LCDClient`

Gets the chain specific provider

#### Returns

`LCDClient`

#### Inherited from

[Chain](../wiki/@liquality.terra.%3Cinternal%3E.Chain).[getProvider](../wiki/@liquality.terra.%3Cinternal%3E.Chain#getprovider)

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

[Chain](../wiki/@liquality.terra.%3Cinternal%3E.Chain).[getTransactionByHash](../wiki/@liquality.terra.%3Cinternal%3E.Chain#gettransactionbyhash)

#### Defined in

[terra/lib/chain/TerraChainProvider.ts:33](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/terra/lib/chain/TerraChainProvider.ts#L33)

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

[Chain](../wiki/@liquality.terra.%3Cinternal%3E.Chain).[sendRawTransaction](../wiki/@liquality.terra.%3Cinternal%3E.Chain#sendrawtransaction)

#### Defined in

[terra/lib/chain/TerraChainProvider.ts:87](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/terra/lib/chain/TerraChainProvider.ts#L87)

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

[Chain](../wiki/@liquality.terra.%3Cinternal%3E.Chain).[sendRpcRequest](../wiki/@liquality.terra.%3Cinternal%3E.Chain#sendrpcrequest)

#### Defined in

[terra/lib/chain/TerraChainProvider.ts:78](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/terra/lib/chain/TerraChainProvider.ts#L78)

___

### setFeeProvider

▸ **setFeeProvider**(`feeProvider`): `Promise`<`void`\>

Sets the fee provider

#### Parameters

| Name | Type |
| :------ | :------ |
| `feeProvider` | [`Fee`](../wiki/@liquality.terra.%3Cinternal%3E.Fee) |

#### Returns

`Promise`<`void`\>

#### Inherited from

[Chain](../wiki/@liquality.terra.%3Cinternal%3E.Chain).[setFeeProvider](../wiki/@liquality.terra.%3Cinternal%3E.Chain#setfeeprovider)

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

[Chain](../wiki/@liquality.terra.%3Cinternal%3E.Chain).[setNetwork](../wiki/@liquality.terra.%3Cinternal%3E.Chain#setnetwork)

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

[Chain](../wiki/@liquality.terra.%3Cinternal%3E.Chain).[setProvider](../wiki/@liquality.terra.%3Cinternal%3E.Chain#setprovider)

#### Defined in

client/dist/lib/Chain.d.ts:30
