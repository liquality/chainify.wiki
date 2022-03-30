# Class: BitcoinJsonRpcProvider

[@liquality/bitcoin](../wiki/@liquality.bitcoin).BitcoinJsonRpcProvider

## Hierarchy

- [`Chain`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Chain)<[`BitcoinJsonRpcBaseProvider`](../wiki/@liquality.bitcoin.BitcoinJsonRpcBaseProvider)\>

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
| `feeProvider?` | [`Fee`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Fee) |
| `feeOptions?` | [`FeeOptions`](../wiki/@liquality.bitcoin.BitcoinTypes.BitcoinJsonRpcTypes#feeoptions) |

#### Overrides

[Chain](../wiki/@liquality.bitcoin.%3Cinternal%3E.Chain).[constructor](../wiki/@liquality.bitcoin.%3Cinternal%3E.Chain#constructor)

#### Defined in

[bitcoin/lib/chain/jsonRpc/BitcoinJsonRpcProvider.ts:14](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/chain/jsonRpc/BitcoinJsonRpcProvider.ts#L14)

## Properties

### feeProvider

• `Protected` **feeProvider**: [`Fee`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Fee)

#### Inherited from

[Chain](../wiki/@liquality.bitcoin.%3Cinternal%3E.Chain).[feeProvider](../wiki/@liquality.bitcoin.%3Cinternal%3E.Chain#feeprovider)

#### Defined in

client/dist/lib/Chain.d.ts:11

___

### jsonRpc

• **jsonRpc**: [`JsonRpcProvider`](../wiki/@liquality.bitcoin.%3Cinternal%3E.JsonRpcProvider)

#### Defined in

[bitcoin/lib/chain/jsonRpc/BitcoinJsonRpcProvider.ts:11](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/chain/jsonRpc/BitcoinJsonRpcProvider.ts#L11)

___

### network

• `Protected` **network**: [`Network`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Network)

#### Inherited from

[Chain](../wiki/@liquality.bitcoin.%3Cinternal%3E.Chain).[network](../wiki/@liquality.bitcoin.%3Cinternal%3E.Chain#network)

#### Defined in

client/dist/lib/Chain.d.ts:12

___

### provider

• `Protected` **provider**: [`BitcoinJsonRpcBaseProvider`](../wiki/@liquality.bitcoin.BitcoinJsonRpcBaseProvider)

#### Inherited from

[Chain](../wiki/@liquality.bitcoin.%3Cinternal%3E.Chain).[provider](../wiki/@liquality.bitcoin.%3Cinternal%3E.Chain#provider)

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

[Chain](../wiki/@liquality.bitcoin.%3Cinternal%3E.Chain).[getBalance](../wiki/@liquality.bitcoin.%3Cinternal%3E.Chain#getbalance)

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

[Chain](../wiki/@liquality.bitcoin.%3Cinternal%3E.Chain).[getBlockByHash](../wiki/@liquality.bitcoin.%3Cinternal%3E.Chain#getblockbyhash)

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

[Chain](../wiki/@liquality.bitcoin.%3Cinternal%3E.Chain).[getBlockByNumber](../wiki/@liquality.bitcoin.%3Cinternal%3E.Chain#getblockbynumber)

#### Defined in

[bitcoin/lib/chain/jsonRpc/BitcoinJsonRpcProvider.ts:66](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/chain/jsonRpc/BitcoinJsonRpcProvider.ts#L66)

___

### getBlockHeight

▸ **getBlockHeight**(): `Promise`<`number`\>

#### Returns

`Promise`<`number`\>

#### Overrides

[Chain](../wiki/@liquality.bitcoin.%3Cinternal%3E.Chain).[getBlockHeight](../wiki/@liquality.bitcoin.%3Cinternal%3E.Chain#getblockheight)

#### Defined in

[bitcoin/lib/chain/jsonRpc/BitcoinJsonRpcProvider.ts:88](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/chain/jsonRpc/BitcoinJsonRpcProvider.ts#L88)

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

[bitcoin/lib/chain/jsonRpc/BitcoinJsonRpcProvider.ts:114](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/chain/jsonRpc/BitcoinJsonRpcProvider.ts#L114)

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

▸ **getProvider**(): [`BitcoinJsonRpcBaseProvider`](../wiki/@liquality.bitcoin.BitcoinJsonRpcBaseProvider)

Gets the chain specific provider

#### Returns

[`BitcoinJsonRpcBaseProvider`](../wiki/@liquality.bitcoin.BitcoinJsonRpcBaseProvider)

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

[Chain](../wiki/@liquality.bitcoin.%3Cinternal%3E.Chain).[sendRawTransaction](../wiki/@liquality.bitcoin.%3Cinternal%3E.Chain#sendrawtransaction)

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

[Chain](../wiki/@liquality.bitcoin.%3Cinternal%3E.Chain).[sendRpcRequest](../wiki/@liquality.bitcoin.%3Cinternal%3E.Chain#sendrpcrequest)

#### Defined in

[bitcoin/lib/chain/jsonRpc/BitcoinJsonRpcProvider.ts:136](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/chain/jsonRpc/BitcoinJsonRpcProvider.ts#L136)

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
| `provider` | [`BitcoinJsonRpcBaseProvider`](../wiki/@liquality.bitcoin.BitcoinJsonRpcBaseProvider) |

#### Returns

`Promise`<`void`\>

#### Inherited from

[Chain](../wiki/@liquality.bitcoin.%3Cinternal%3E.Chain).[setProvider](../wiki/@liquality.bitcoin.%3Cinternal%3E.Chain#setprovider)

#### Defined in

client/dist/lib/Chain.d.ts:30
