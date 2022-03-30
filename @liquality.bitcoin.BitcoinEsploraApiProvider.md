# Class: BitcoinEsploraApiProvider

[@liquality/bitcoin](../wiki/@liquality.bitcoin).BitcoinEsploraApiProvider

## Hierarchy

- [`Chain`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Chain)<[`BitcoinEsploraBaseProvider`](../wiki/@liquality.bitcoin.BitcoinEsploraBaseProvider)\>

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
| `feeProvider` | [`Fee`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Fee) |
| `feeOptions?` | [`FeeOptions`](../wiki/@liquality.bitcoin.BitcoinTypes.BitcoinEsploraTypes#feeoptions) |

#### Overrides

[Chain](../wiki/@liquality.bitcoin.%3Cinternal%3E.Chain).[constructor](../wiki/@liquality.bitcoin.%3Cinternal%3E.Chain#constructor)

#### Defined in

[bitcoin/lib/chain/esplora/BitcoinEsploraApiProvider.ts:12](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/chain/esplora/BitcoinEsploraApiProvider.ts#L12)

## Properties

### feeProvider

• `Protected` **feeProvider**: [`Fee`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Fee)

#### Inherited from

[Chain](../wiki/@liquality.bitcoin.%3Cinternal%3E.Chain).[feeProvider](../wiki/@liquality.bitcoin.%3Cinternal%3E.Chain#feeprovider)

#### Defined in

client/dist/lib/Chain.d.ts:11

___

### network

• `Protected` **network**: [`Network`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Network)

#### Inherited from

[Chain](../wiki/@liquality.bitcoin.%3Cinternal%3E.Chain).[network](../wiki/@liquality.bitcoin.%3Cinternal%3E.Chain#network)

#### Defined in

client/dist/lib/Chain.d.ts:12

___

### provider

• `Protected` **provider**: [`BitcoinEsploraBaseProvider`](../wiki/@liquality.bitcoin.BitcoinEsploraBaseProvider)

#### Inherited from

[Chain](../wiki/@liquality.bitcoin.%3Cinternal%3E.Chain).[provider](../wiki/@liquality.bitcoin.%3Cinternal%3E.Chain#provider)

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

[Chain](../wiki/@liquality.bitcoin.%3Cinternal%3E.Chain).[getBalance](../wiki/@liquality.bitcoin.%3Cinternal%3E.Chain#getbalance)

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

[Chain](../wiki/@liquality.bitcoin.%3Cinternal%3E.Chain).[getBlockByHash](../wiki/@liquality.bitcoin.%3Cinternal%3E.Chain#getblockbyhash)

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

[Chain](../wiki/@liquality.bitcoin.%3Cinternal%3E.Chain).[getBlockByNumber](../wiki/@liquality.bitcoin.%3Cinternal%3E.Chain#getblockbynumber)

#### Defined in

[bitcoin/lib/chain/esplora/BitcoinEsploraApiProvider.ts:47](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/chain/esplora/BitcoinEsploraApiProvider.ts#L47)

___

### getBlockHeight

▸ **getBlockHeight**(): `Promise`<`number`\>

#### Returns

`Promise`<`number`\>

#### Overrides

[Chain](../wiki/@liquality.bitcoin.%3Cinternal%3E.Chain).[getBlockHeight](../wiki/@liquality.bitcoin.%3Cinternal%3E.Chain#getblockheight)

#### Defined in

[bitcoin/lib/chain/esplora/BitcoinEsploraApiProvider.ts:54](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/chain/esplora/BitcoinEsploraApiProvider.ts#L54)

___

### getFeeProvider

▸ **getFeeProvider**(): `Promise`<[`Fee`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Fee)\>

Gets the fee provider

#### Returns

`Promise`<[`Fee`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Fee)\>

#### Inherited from

[Chain](../wiki/@liquality.bitcoin.%3Cinternal%3E.Chain).[getFeeProvider](../wiki/@liquality.bitcoin.%3Cinternal%3E.Chain#getfeeprovider)

#### Defined in

client/dist/lib/Chain.d.ts:38

___

### getFees

▸ **getFees**(): `Promise`<[`FeeDetails`](../wiki/@liquality.bitcoin.%3Cinternal%3E.FeeDetails)\>

#### Returns

`Promise`<[`FeeDetails`](../wiki/@liquality.bitcoin.%3Cinternal%3E.FeeDetails)\>

The fee details - [FeeDetails](../wiki/@liquality.types.FeeDetails)

#### Overrides

[Chain](../wiki/@liquality.bitcoin.%3Cinternal%3E.Chain).[getFees](../wiki/@liquality.bitcoin.%3Cinternal%3E.Chain#getfees)

#### Defined in

[bitcoin/lib/chain/esplora/BitcoinEsploraApiProvider.ts:70](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/chain/esplora/BitcoinEsploraApiProvider.ts#L70)

___

### getNetwork

▸ **getNetwork**(): [`Network`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Network)

Gets the connected network

#### Returns

[`Network`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Network)

#### Inherited from

[Chain](../wiki/@liquality.bitcoin.%3Cinternal%3E.Chain).[getNetwork](../wiki/@liquality.bitcoin.%3Cinternal%3E.Chain#getnetwork)

#### Defined in

client/dist/lib/Chain.d.ts:22

___

### getProvider

▸ **getProvider**(): [`BitcoinEsploraBaseProvider`](../wiki/@liquality.bitcoin.BitcoinEsploraBaseProvider)

Gets the chain specific provider

#### Returns

[`BitcoinEsploraBaseProvider`](../wiki/@liquality.bitcoin.BitcoinEsploraBaseProvider)

#### Inherited from

[Chain](../wiki/@liquality.bitcoin.%3Cinternal%3E.Chain).[getProvider](../wiki/@liquality.bitcoin.%3Cinternal%3E.Chain#getprovider)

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

[Chain](../wiki/@liquality.bitcoin.%3Cinternal%3E.Chain).[getTransactionByHash](../wiki/@liquality.bitcoin.%3Cinternal%3E.Chain#gettransactionbyhash)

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

[Chain](../wiki/@liquality.bitcoin.%3Cinternal%3E.Chain).[sendRawTransaction](../wiki/@liquality.bitcoin.%3Cinternal%3E.Chain#sendrawtransaction)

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

[Chain](../wiki/@liquality.bitcoin.%3Cinternal%3E.Chain).[sendRpcRequest](../wiki/@liquality.bitcoin.%3Cinternal%3E.Chain#sendrpcrequest)

#### Defined in

[bitcoin/lib/chain/esplora/BitcoinEsploraApiProvider.ts:92](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/chain/esplora/BitcoinEsploraApiProvider.ts#L92)

___

### setFeeProvider

▸ **setFeeProvider**(`feeProvider`): `Promise`<`void`\>

Sets the fee provider

#### Parameters

| Name | Type |
| :------ | :------ |
| `feeProvider` | [`Fee`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Fee) |

#### Returns

`Promise`<`void`\>

#### Inherited from

[Chain](../wiki/@liquality.bitcoin.%3Cinternal%3E.Chain).[setFeeProvider](../wiki/@liquality.bitcoin.%3Cinternal%3E.Chain#setfeeprovider)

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

[Chain](../wiki/@liquality.bitcoin.%3Cinternal%3E.Chain).[setNetwork](../wiki/@liquality.bitcoin.%3Cinternal%3E.Chain#setnetwork)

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

[Chain](../wiki/@liquality.bitcoin.%3Cinternal%3E.Chain).[setProvider](../wiki/@liquality.bitcoin.%3Cinternal%3E.Chain#setprovider)

#### Defined in

client/dist/lib/Chain.d.ts:30
