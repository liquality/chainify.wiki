# Class: BitcoinJsonRpcProvider

[@liquality/bitcoin](../wiki/@liquality.bitcoin).BitcoinJsonRpcProvider

## Hierarchy

- [`default`](../wiki/@liquality.bitcoin.%3Cinternal%3E.default)<[`BitcoinJsonRpcBaseProvider`](../wiki/@liquality.bitcoin.BitcoinJsonRpcBaseProvider)\>

  ↳ **`BitcoinJsonRpcProvider`**

## Table of contents

### Constructors

- [constructor](../wiki/@liquality.bitcoin.BitcoinJsonRpcProvider#constructor)

### Properties

- [feeProvider](../wiki/@liquality.bitcoin.BitcoinJsonRpcProvider#feeprovider)
- [jsonRpc](../wiki/@liquality.bitcoin.BitcoinJsonRpcProvider#jsonrpc)
- [network](../wiki/@liquality.bitcoin.BitcoinJsonRpcProvider#network)
- [provider](../wiki/@liquality.bitcoin.BitcoinJsonRpcProvider#provider)

### Methods

- [getBalance](../wiki/@liquality.bitcoin.BitcoinJsonRpcProvider#getbalance)
- [getBlockByHash](../wiki/@liquality.bitcoin.BitcoinJsonRpcProvider#getblockbyhash)
- [getBlockByNumber](../wiki/@liquality.bitcoin.BitcoinJsonRpcProvider#getblockbynumber)
- [getBlockHeight](../wiki/@liquality.bitcoin.BitcoinJsonRpcProvider#getblockheight)
- [getFeeProvider](../wiki/@liquality.bitcoin.BitcoinJsonRpcProvider#getfeeprovider)
- [getFees](../wiki/@liquality.bitcoin.BitcoinJsonRpcProvider#getfees)
- [getNetwork](../wiki/@liquality.bitcoin.BitcoinJsonRpcProvider#getnetwork)
- [getProvider](../wiki/@liquality.bitcoin.BitcoinJsonRpcProvider#getprovider)
- [getTransactionByHash](../wiki/@liquality.bitcoin.BitcoinJsonRpcProvider#gettransactionbyhash)
- [sendRawTransaction](../wiki/@liquality.bitcoin.BitcoinJsonRpcProvider#sendrawtransaction)
- [sendRpcRequest](../wiki/@liquality.bitcoin.BitcoinJsonRpcProvider#sendrpcrequest)
- [setFeeProvider](../wiki/@liquality.bitcoin.BitcoinJsonRpcProvider#setfeeprovider)
- [setNetwork](../wiki/@liquality.bitcoin.BitcoinJsonRpcProvider#setnetwork)
- [setProvider](../wiki/@liquality.bitcoin.BitcoinJsonRpcProvider#setprovider)

## Constructors

### constructor

• **new BitcoinJsonRpcProvider**(`options`, `feeProvider?`, `feeOptions?`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`ProviderOptions`](../wiki/@liquality.bitcoin.BitcoinTypes.BitcoinJsonRpcTypes.ProviderOptions) |
| `feeProvider?` | [`default`](../wiki/@liquality.bitcoin.%3Cinternal%3E.default) |
| `feeOptions?` | [`FeeOptions`](../wiki/@liquality.bitcoin.BitcoinTypes.BitcoinJsonRpcTypes#feeoptions) |

#### Overrides

[default](../wiki/@liquality.bitcoin.%3Cinternal%3E.default).[constructor](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#constructor)

#### Defined in

[bitcoin/lib/chain/jsonRpc/BitcoinJsonRpcProvider.ts:14](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/chain/jsonRpc/BitcoinJsonRpcProvider.ts#L14)

## Properties

### feeProvider

• `Protected` **feeProvider**: [`default`](../wiki/@liquality.bitcoin.%3Cinternal%3E.default)

#### Inherited from

[default](../wiki/@liquality.bitcoin.%3Cinternal%3E.default).[feeProvider](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#feeprovider)

#### Defined in

client/dist/lib/Chain.d.ts:11

___

### jsonRpc

• **jsonRpc**: [`default`](../wiki/@liquality.bitcoin.%3Cinternal%3E.default)

#### Defined in

[bitcoin/lib/chain/jsonRpc/BitcoinJsonRpcProvider.ts:11](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/chain/jsonRpc/BitcoinJsonRpcProvider.ts#L11)

___

### network

• `Protected` **network**: [`Network`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Network)

#### Inherited from

[default](../wiki/@liquality.bitcoin.%3Cinternal%3E.default).[network](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#network)

#### Defined in

client/dist/lib/Chain.d.ts:12

___

### provider

• `Protected` **provider**: [`BitcoinJsonRpcBaseProvider`](../wiki/@liquality.bitcoin.BitcoinJsonRpcBaseProvider)

#### Inherited from

[default](../wiki/@liquality.bitcoin.%3Cinternal%3E.default).[provider](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#provider)

#### Defined in

client/dist/lib/Chain.d.ts:13

## Methods

### getBalance

▸ **getBalance**(`_addresses`, `_assets`): `Promise`<`BigNumber`[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `_addresses` | [`AddressType`](../wiki/@liquality.bitcoin.%3Cinternal%3E#addresstype)[] |
| `_assets` | [`Asset`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Asset)[] |

#### Returns

`Promise`<`BigNumber`[]\>

#### Overrides

[default](../wiki/@liquality.bitcoin.%3Cinternal%3E.default).[getBalance](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#getbalance)

#### Defined in

[bitcoin/lib/chain/jsonRpc/BitcoinJsonRpcProvider.ts:107](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/chain/jsonRpc/BitcoinJsonRpcProvider.ts#L107)

___

### getBlockByHash

▸ **getBlockByHash**(`blockHash`, `includeTx?`): `Promise`<[`Block`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Block)<`any`, `any`\>\>

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `blockHash` | `string` | `undefined` |
| `includeTx` | `boolean` | `false` |

#### Returns

`Promise`<[`Block`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Block)<`any`, `any`\>\>

#### Overrides

[default](../wiki/@liquality.bitcoin.%3Cinternal%3E.default).[getBlockByHash](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#getblockbyhash)

#### Defined in

[bitcoin/lib/chain/jsonRpc/BitcoinJsonRpcProvider.ts:20](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/chain/jsonRpc/BitcoinJsonRpcProvider.ts#L20)

___

### getBlockByNumber

▸ **getBlockByNumber**(`blockNumber?`, `includeTx?`): `Promise`<[`Block`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Block)<`any`, `any`\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `blockNumber?` | `number` |
| `includeTx?` | `boolean` |

#### Returns

`Promise`<[`Block`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Block)<`any`, `any`\>\>

#### Overrides

[default](../wiki/@liquality.bitcoin.%3Cinternal%3E.default).[getBlockByNumber](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#getblockbynumber)

#### Defined in

[bitcoin/lib/chain/jsonRpc/BitcoinJsonRpcProvider.ts:66](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/chain/jsonRpc/BitcoinJsonRpcProvider.ts#L66)

___

### getBlockHeight

▸ **getBlockHeight**(): `Promise`<`number`\>

#### Returns

`Promise`<`number`\>

#### Overrides

[default](../wiki/@liquality.bitcoin.%3Cinternal%3E.default).[getBlockHeight](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#getblockheight)

#### Defined in

[bitcoin/lib/chain/jsonRpc/BitcoinJsonRpcProvider.ts:88](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/chain/jsonRpc/BitcoinJsonRpcProvider.ts#L88)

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

[bitcoin/lib/chain/jsonRpc/BitcoinJsonRpcProvider.ts:114](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/chain/jsonRpc/BitcoinJsonRpcProvider.ts#L114)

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

▸ **getProvider**(): [`BitcoinJsonRpcBaseProvider`](../wiki/@liquality.bitcoin.BitcoinJsonRpcBaseProvider)

Gets the chain specific provider

#### Returns

[`BitcoinJsonRpcBaseProvider`](../wiki/@liquality.bitcoin.BitcoinJsonRpcBaseProvider)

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

[bitcoin/lib/chain/jsonRpc/BitcoinJsonRpcProvider.ts:92](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/chain/jsonRpc/BitcoinJsonRpcProvider.ts#L92)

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

[bitcoin/lib/chain/jsonRpc/BitcoinJsonRpcProvider.ts:132](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/chain/jsonRpc/BitcoinJsonRpcProvider.ts#L132)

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

[default](../wiki/@liquality.bitcoin.%3Cinternal%3E.default).[sendRpcRequest](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#sendrpcrequest)

#### Defined in

[bitcoin/lib/chain/jsonRpc/BitcoinJsonRpcProvider.ts:136](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/chain/jsonRpc/BitcoinJsonRpcProvider.ts#L136)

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
| `provider` | [`BitcoinJsonRpcBaseProvider`](../wiki/@liquality.bitcoin.BitcoinJsonRpcBaseProvider) |

#### Returns

`Promise`<`void`\>

#### Inherited from

[default](../wiki/@liquality.bitcoin.%3Cinternal%3E.default).[setProvider](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#setprovider)

#### Defined in

client/dist/lib/Chain.d.ts:30
