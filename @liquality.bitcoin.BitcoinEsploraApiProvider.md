# Class: BitcoinEsploraApiProvider

[@liquality/bitcoin](../wiki/@liquality.bitcoin).BitcoinEsploraApiProvider

## Hierarchy

- [`default`](../wiki/@liquality.bitcoin.%3Cinternal%3E.default)<[`BitcoinEsploraBaseProvider`](../wiki/@liquality.bitcoin.BitcoinEsploraBaseProvider)\>

  ↳ **`BitcoinEsploraApiProvider`**

## Table of contents

### Constructors

- [constructor](../wiki/@liquality.bitcoin.BitcoinEsploraApiProvider#constructor)

### Properties

- [feeProvider](../wiki/@liquality.bitcoin.BitcoinEsploraApiProvider#feeprovider)
- [network](../wiki/@liquality.bitcoin.BitcoinEsploraApiProvider#network)
- [provider](../wiki/@liquality.bitcoin.BitcoinEsploraApiProvider#provider)

### Methods

- [getBalance](../wiki/@liquality.bitcoin.BitcoinEsploraApiProvider#getbalance)
- [getBlockByHash](../wiki/@liquality.bitcoin.BitcoinEsploraApiProvider#getblockbyhash)
- [getBlockByNumber](../wiki/@liquality.bitcoin.BitcoinEsploraApiProvider#getblockbynumber)
- [getBlockHeight](../wiki/@liquality.bitcoin.BitcoinEsploraApiProvider#getblockheight)
- [getFeeProvider](../wiki/@liquality.bitcoin.BitcoinEsploraApiProvider#getfeeprovider)
- [getFees](../wiki/@liquality.bitcoin.BitcoinEsploraApiProvider#getfees)
- [getNetwork](../wiki/@liquality.bitcoin.BitcoinEsploraApiProvider#getnetwork)
- [getProvider](../wiki/@liquality.bitcoin.BitcoinEsploraApiProvider#getprovider)
- [getTransactionByHash](../wiki/@liquality.bitcoin.BitcoinEsploraApiProvider#gettransactionbyhash)
- [sendRawTransaction](../wiki/@liquality.bitcoin.BitcoinEsploraApiProvider#sendrawtransaction)
- [sendRpcRequest](../wiki/@liquality.bitcoin.BitcoinEsploraApiProvider#sendrpcrequest)
- [setFeeProvider](../wiki/@liquality.bitcoin.BitcoinEsploraApiProvider#setfeeprovider)
- [setNetwork](../wiki/@liquality.bitcoin.BitcoinEsploraApiProvider#setnetwork)
- [setProvider](../wiki/@liquality.bitcoin.BitcoinEsploraApiProvider#setprovider)

## Constructors

### constructor

• **new BitcoinEsploraApiProvider**(`options`, `feeProvider`, `feeOptions?`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`EsploraApiProviderOptions`](../wiki/@liquality.bitcoin.BitcoinTypes.BitcoinEsploraTypes.EsploraApiProviderOptions) |
| `feeProvider` | [`default`](../wiki/@liquality.bitcoin.%3Cinternal%3E.default) |
| `feeOptions?` | [`FeeOptions`](../wiki/@liquality.bitcoin.BitcoinTypes.BitcoinEsploraTypes#feeoptions) |

#### Overrides

[default](../wiki/@liquality.bitcoin.%3Cinternal%3E.default).[constructor](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#constructor)

#### Defined in

[bitcoin/lib/chain/esplora/BitcoinEsploraApiProvider.ts:12](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/chain/esplora/BitcoinEsploraApiProvider.ts#L12)

## Properties

### feeProvider

• `Protected` **feeProvider**: [`default`](../wiki/@liquality.bitcoin.%3Cinternal%3E.default)

#### Inherited from

[default](../wiki/@liquality.bitcoin.%3Cinternal%3E.default).[feeProvider](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#feeprovider)

#### Defined in

client/dist/lib/Chain.d.ts:11

___

### network

• `Protected` **network**: [`Network`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Network)

#### Inherited from

[default](../wiki/@liquality.bitcoin.%3Cinternal%3E.default).[network](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#network)

#### Defined in

client/dist/lib/Chain.d.ts:12

___

### provider

• `Protected` **provider**: [`BitcoinEsploraBaseProvider`](../wiki/@liquality.bitcoin.BitcoinEsploraBaseProvider)

#### Inherited from

[default](../wiki/@liquality.bitcoin.%3Cinternal%3E.default).[provider](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#provider)

#### Defined in

client/dist/lib/Chain.d.ts:13

## Methods

### getBalance

▸ **getBalance**(`_addresses`): `Promise`<`BigNumber`[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `_addresses` | [`AddressType`](../wiki/@liquality.bitcoin.%3Cinternal%3E#addresstype)[] |

#### Returns

`Promise`<`BigNumber`[]\>

#### Overrides

[default](../wiki/@liquality.bitcoin.%3Cinternal%3E.default).[getBalance](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#getbalance)

#### Defined in

[bitcoin/lib/chain/esplora/BitcoinEsploraApiProvider.ts:63](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/chain/esplora/BitcoinEsploraApiProvider.ts#L63)

___

### getBlockByHash

▸ **getBlockByHash**(`blockHash`): `Promise`<[`Block`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Block)<`any`, `any`\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `blockHash` | `string` |

#### Returns

`Promise`<[`Block`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Block)<`any`, `any`\>\>

#### Overrides

[default](../wiki/@liquality.bitcoin.%3Cinternal%3E.default).[getBlockByHash](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#getblockbyhash)

#### Defined in

[bitcoin/lib/chain/esplora/BitcoinEsploraApiProvider.ts:18](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/chain/esplora/BitcoinEsploraApiProvider.ts#L18)

___

### getBlockByNumber

▸ **getBlockByNumber**(`blockNumber?`): `Promise`<[`Block`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Block)<`any`, `any`\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `blockNumber?` | `number` |

#### Returns

`Promise`<[`Block`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Block)<`any`, `any`\>\>

#### Overrides

[default](../wiki/@liquality.bitcoin.%3Cinternal%3E.default).[getBlockByNumber](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#getblockbynumber)

#### Defined in

[bitcoin/lib/chain/esplora/BitcoinEsploraApiProvider.ts:47](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/chain/esplora/BitcoinEsploraApiProvider.ts#L47)

___

### getBlockHeight

▸ **getBlockHeight**(): `Promise`<`number`\>

#### Returns

`Promise`<`number`\>

#### Overrides

[default](../wiki/@liquality.bitcoin.%3Cinternal%3E.default).[getBlockHeight](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#getblockheight)

#### Defined in

[bitcoin/lib/chain/esplora/BitcoinEsploraApiProvider.ts:54](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/chain/esplora/BitcoinEsploraApiProvider.ts#L54)

___

### getFeeProvider

▸ **getFeeProvider**(): `Promise`<[`default`](../wiki/@liquality.bitcoin.%3Cinternal%3E.default)\>

Gets the fee provider

#### Returns

`Promise`<[`default`](../wiki/@liquality.bitcoin.%3Cinternal%3E.default)\>

#### Inherited from

[default](../wiki/@liquality.bitcoin.%3Cinternal%3E.default).[getFeeProvider](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#getfeeprovider)

#### Defined in

client/dist/lib/Chain.d.ts:38

___

### getFees

▸ **getFees**(): `Promise`<[`FeeDetails`](../wiki/@liquality.bitcoin.%3Cinternal%3E.FeeDetails)\>

#### Returns

`Promise`<[`FeeDetails`](../wiki/@liquality.bitcoin.%3Cinternal%3E.FeeDetails)\>

The fee details - [FeeDetails](../wiki/@liquality.types.FeeDetails)

#### Overrides

[default](../wiki/@liquality.bitcoin.%3Cinternal%3E.default).[getFees](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#getfees)

#### Defined in

[bitcoin/lib/chain/esplora/BitcoinEsploraApiProvider.ts:70](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/chain/esplora/BitcoinEsploraApiProvider.ts#L70)

___

### getNetwork

▸ **getNetwork**(): [`Network`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Network)

Gets the connected network

#### Returns

[`Network`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Network)

#### Inherited from

[default](../wiki/@liquality.bitcoin.%3Cinternal%3E.default).[getNetwork](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#getnetwork)

#### Defined in

client/dist/lib/Chain.d.ts:22

___

### getProvider

▸ **getProvider**(): [`BitcoinEsploraBaseProvider`](../wiki/@liquality.bitcoin.BitcoinEsploraBaseProvider)

Gets the chain specific provider

#### Returns

[`BitcoinEsploraBaseProvider`](../wiki/@liquality.bitcoin.BitcoinEsploraBaseProvider)

#### Inherited from

[default](../wiki/@liquality.bitcoin.%3Cinternal%3E.default).[getProvider](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#getprovider)

#### Defined in

client/dist/lib/Chain.d.ts:26

___

### getTransactionByHash

▸ **getTransactionByHash**(`txHash`): `Promise`<[`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<`any`\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `txHash` | `string` |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<`any`\>\>

#### Overrides

[default](../wiki/@liquality.bitcoin.%3Cinternal%3E.default).[getTransactionByHash](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#gettransactionbyhash)

#### Defined in

[bitcoin/lib/chain/esplora/BitcoinEsploraApiProvider.ts:59](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/chain/esplora/BitcoinEsploraApiProvider.ts#L59)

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

[default](../wiki/@liquality.bitcoin.%3Cinternal%3E.default).[sendRawTransaction](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#sendrawtransaction)

#### Defined in

[bitcoin/lib/chain/esplora/BitcoinEsploraApiProvider.ts:88](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/chain/esplora/BitcoinEsploraApiProvider.ts#L88)

___

### sendRpcRequest

▸ **sendRpcRequest**(`_method`, `_params`): `Promise`<`any`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `_method` | `string` |
| `_params` | `any`[] |

#### Returns

`Promise`<`any`\>

#### Overrides

[default](../wiki/@liquality.bitcoin.%3Cinternal%3E.default).[sendRpcRequest](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#sendrpcrequest)

#### Defined in

[bitcoin/lib/chain/esplora/BitcoinEsploraApiProvider.ts:92](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/chain/esplora/BitcoinEsploraApiProvider.ts#L92)

___

### setFeeProvider

▸ **setFeeProvider**(`feeProvider`): `Promise`<`void`\>

Sets the fee provider

#### Parameters

| Name | Type |
| :------ | :------ |
| `feeProvider` | [`default`](../wiki/@liquality.bitcoin.%3Cinternal%3E.default) |

#### Returns

`Promise`<`void`\>

#### Inherited from

[default](../wiki/@liquality.bitcoin.%3Cinternal%3E.default).[setFeeProvider](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#setfeeprovider)

#### Defined in

client/dist/lib/Chain.d.ts:34

___

### setNetwork

▸ **setNetwork**(`network`): `void`

Sets the network

#### Parameters

| Name | Type |
| :------ | :------ |
| `network` | [`Network`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Network) |

#### Returns

`void`

#### Inherited from

[default](../wiki/@liquality.bitcoin.%3Cinternal%3E.default).[setNetwork](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#setnetwork)

#### Defined in

client/dist/lib/Chain.d.ts:18

___

### setProvider

▸ **setProvider**(`provider`): `Promise`<`void`\>

Sets the chain specific provider

#### Parameters

| Name | Type |
| :------ | :------ |
| `provider` | [`BitcoinEsploraBaseProvider`](../wiki/@liquality.bitcoin.BitcoinEsploraBaseProvider) |

#### Returns

`Promise`<`void`\>

#### Inherited from

[default](../wiki/@liquality.bitcoin.%3Cinternal%3E.default).[setProvider](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#setprovider)

#### Defined in

client/dist/lib/Chain.d.ts:30
