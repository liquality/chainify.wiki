# Class: EvmChainProvider

[@liquality/evm](../wiki/@liquality.evm).EvmChainProvider

Represents a connection to any EVM network.
Used to fetch chain specific data like blocks, transactions, balances and fees. It uses [ethersjs](https://docs.ethers.io/v5/api)

## Hierarchy

- [`default`](../wiki/@liquality.evm.%3Cinternal%3E.default)<`StaticJsonRpcProvider`\>

  ↳ **`EvmChainProvider`**

## Table of contents

### Constructors

- [constructor](../wiki/@liquality.evm.EvmChainProvider#constructor)

### Properties

- [feeProvider](../wiki/@liquality.evm.EvmChainProvider#feeprovider)
- [multicall](../wiki/@liquality.evm.EvmChainProvider#multicall)
- [network](../wiki/@liquality.evm.EvmChainProvider#network)
- [provider](../wiki/@liquality.evm.EvmChainProvider#provider)

### Methods

- [getBalance](../wiki/@liquality.evm.EvmChainProvider#getbalance)
- [getBlockByHash](../wiki/@liquality.evm.EvmChainProvider#getblockbyhash)
- [getBlockByNumber](../wiki/@liquality.evm.EvmChainProvider#getblockbynumber)
- [getBlockHeight](../wiki/@liquality.evm.EvmChainProvider#getblockheight)
- [getFeeProvider](../wiki/@liquality.evm.EvmChainProvider#getfeeprovider)
- [getFees](../wiki/@liquality.evm.EvmChainProvider#getfees)
- [getNetwork](../wiki/@liquality.evm.EvmChainProvider#getnetwork)
- [getProvider](../wiki/@liquality.evm.EvmChainProvider#getprovider)
- [getTransactionByHash](../wiki/@liquality.evm.EvmChainProvider#gettransactionbyhash)
- [sendRawTransaction](../wiki/@liquality.evm.EvmChainProvider#sendrawtransaction)
- [sendRpcRequest](../wiki/@liquality.evm.EvmChainProvider#sendrpcrequest)
- [setFeeProvider](../wiki/@liquality.evm.EvmChainProvider#setfeeprovider)
- [setNetwork](../wiki/@liquality.evm.EvmChainProvider#setnetwork)
- [setProvider](../wiki/@liquality.evm.EvmChainProvider#setprovider)

## Constructors

### constructor

• **new EvmChainProvider**(`network`, `provider?`, `feeProvider?`)

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `network` | [`Network`](../wiki/@liquality.evm.%3Cinternal%3E.Network) | See [EvmNetworks](../wiki/@liquality.evm#evmnetworks) |
| `provider?` | `StaticJsonRpcProvider` | Instance of [StaticJsonRpcProvider](https://docs.ethers.io/v5/api/providers/jsonrpc-provider/#StaticJsonRpcProvider) If not passed, it's created internally based on the `rpcUrl` from the network parameter. |
| `feeProvider?` | [`default`](../wiki/@liquality.evm.%3Cinternal%3E.default) | Instance of [Fee](../wiki/@liquality.client.Fee). If not passed, it uses [getFeeData](https://docs.ethers.io/v5/api/providers/provider/#Provider-getFeeData) from the ethers provider. |

#### Overrides

[default](../wiki/@liquality.evm.%3Cinternal%3E.default).[constructor](../wiki/@liquality.evm.%3Cinternal%3E.default#constructor)

#### Defined in

[evm/lib/chain/EvmChainProvider.ts:24](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/evm/lib/chain/EvmChainProvider.ts#L24)

## Properties

### feeProvider

• `Protected` **feeProvider**: [`default`](../wiki/@liquality.evm.%3Cinternal%3E.default)

#### Inherited from

[default](../wiki/@liquality.evm.%3Cinternal%3E.default).[feeProvider](../wiki/@liquality.evm.%3Cinternal%3E.default#feeprovider)

#### Defined in

client/dist/lib/Chain.d.ts:11

___

### multicall

• `Protected` **multicall**: [`EvmMulticallProvider`](../wiki/@liquality.evm.EvmMulticallProvider)

#### Defined in

[evm/lib/chain/EvmChainProvider.ts:15](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/evm/lib/chain/EvmChainProvider.ts#L15)

___

### network

• `Protected` **network**: [`Network`](../wiki/@liquality.evm.%3Cinternal%3E.Network)

#### Inherited from

[default](../wiki/@liquality.evm.%3Cinternal%3E.default).[network](../wiki/@liquality.evm.%3Cinternal%3E.default#network)

#### Defined in

client/dist/lib/Chain.d.ts:12

___

### provider

• `Protected` **provider**: `StaticJsonRpcProvider`

#### Inherited from

[default](../wiki/@liquality.evm.%3Cinternal%3E.default).[provider](../wiki/@liquality.evm.%3Cinternal%3E.default#provider)

#### Defined in

client/dist/lib/Chain.d.ts:13

## Methods

### getBalance

▸ **getBalance**(`addresses`, `assets`): `Promise`<`BigNumber`[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `addresses` | [`AddressType`](../wiki/@liquality.evm.%3Cinternal%3E#addresstype)[] |
| `assets` | [`Asset`](../wiki/@liquality.evm.%3Cinternal%3E.Asset)[] |

#### Returns

`Promise`<`BigNumber`[]\>

#### Overrides

[default](../wiki/@liquality.evm.%3Cinternal%3E.default).[getBalance](../wiki/@liquality.evm.%3Cinternal%3E.default#getbalance)

#### Defined in

[evm/lib/chain/EvmChainProvider.ts:74](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/evm/lib/chain/EvmChainProvider.ts#L74)

___

### getBlockByHash

▸ **getBlockByHash**(`blockHash`, `includeTx?`): `Promise`<[`Block`](../wiki/@liquality.evm.%3Cinternal%3E.Block)<`Block` \| `BlockWithTransactions`, `TransactionResponse`\>\>

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `blockHash` | `string` | `undefined` | the hash of the block |
| `includeTx` | `boolean` | `false` | - |

#### Returns

`Promise`<[`Block`](../wiki/@liquality.evm.%3Cinternal%3E.Block)<`Block` \| `BlockWithTransactions`, `TransactionResponse`\>\>

If `includeTx` is `false` resolves with instance of [Block](../wiki/@liquality.bitcoin.BitcoinTypes.BitcoinEsploraTypes#block) with `_raw` object type [EthersBlock](https://docs.ethers.io/v5/api/providers/types/#providers-Block).

If `includeTx` is `true` resolves with instance of [Block](../wiki/@liquality.bitcoin.BitcoinTypes.BitcoinEsploraTypes#block) with `_raw` object type [BlockWithTransactions](https://docs.ethers.io/v5/api/providers/types/#providers-BlockWithTransactions) and `transactions` array with type [EthersTransactionResponse](https://docs.ethers.io/v5/api/providers/types/#providers-TransactionResponse)

#### Overrides

[default](../wiki/@liquality.evm.%3Cinternal%3E.default).[getBlockByHash](../wiki/@liquality.evm.%3Cinternal%3E.default#getblockbyhash)

#### Defined in

[evm/lib/chain/EvmChainProvider.ts:41](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/evm/lib/chain/EvmChainProvider.ts#L41)

___

### getBlockByNumber

▸ **getBlockByNumber**(`blockNumber?`, `includeTx?`): `Promise`<[`Block`](../wiki/@liquality.evm.%3Cinternal%3E.Block)<`Block` \| `BlockWithTransactions`, `TransactionResponse`\>\>

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `blockNumber?` | `number` | `undefined` |
| `includeTx` | `boolean` | `false` |

#### Returns

`Promise`<[`Block`](../wiki/@liquality.evm.%3Cinternal%3E.Block)<`Block` \| `BlockWithTransactions`, `TransactionResponse`\>\>

#### Overrides

[default](../wiki/@liquality.evm.%3Cinternal%3E.default).[getBlockByNumber](../wiki/@liquality.evm.%3Cinternal%3E.default#getblockbynumber)

#### Defined in

[evm/lib/chain/EvmChainProvider.ts:48](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/evm/lib/chain/EvmChainProvider.ts#L48)

___

### getBlockHeight

▸ **getBlockHeight**(): `Promise`<`number`\>

#### Returns

`Promise`<`number`\>

#### Overrides

[default](../wiki/@liquality.evm.%3Cinternal%3E.default).[getBlockHeight](../wiki/@liquality.evm.%3Cinternal%3E.default#getblockheight)

#### Defined in

[evm/lib/chain/EvmChainProvider.ts:58](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/evm/lib/chain/EvmChainProvider.ts#L58)

___

### getFeeProvider

▸ **getFeeProvider**(): `Promise`<[`default`](../wiki/@liquality.evm.%3Cinternal%3E.default)\>

Gets the fee provider

#### Returns

`Promise`<[`default`](../wiki/@liquality.evm.%3Cinternal%3E.default)\>

#### Inherited from

[default](../wiki/@liquality.evm.%3Cinternal%3E.default).[getFeeProvider](../wiki/@liquality.evm.%3Cinternal%3E.default#getfeeprovider)

#### Defined in

client/dist/lib/Chain.d.ts:38

___

### getFees

▸ **getFees**(): `Promise`<[`FeeDetails`](../wiki/@liquality.evm.%3Cinternal%3E.FeeDetails)\>

#### Returns

`Promise`<[`FeeDetails`](../wiki/@liquality.evm.%3Cinternal%3E.FeeDetails)\>

The fee details - [FeeDetails](../wiki/@liquality.types.FeeDetails)

#### Overrides

[default](../wiki/@liquality.evm.%3Cinternal%3E.default).[getFees](../wiki/@liquality.evm.%3Cinternal%3E.default#getfees)

#### Defined in

[evm/lib/chain/EvmChainProvider.ts:84](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/evm/lib/chain/EvmChainProvider.ts#L84)

___

### getNetwork

▸ **getNetwork**(): [`Network`](../wiki/@liquality.evm.%3Cinternal%3E.Network)

Gets the connected network

#### Returns

[`Network`](../wiki/@liquality.evm.%3Cinternal%3E.Network)

#### Inherited from

[default](../wiki/@liquality.evm.%3Cinternal%3E.default).[getNetwork](../wiki/@liquality.evm.%3Cinternal%3E.default#getnetwork)

#### Defined in

client/dist/lib/Chain.d.ts:22

___

### getProvider

▸ **getProvider**(): `StaticJsonRpcProvider`

Gets the chain specific provider

#### Returns

`StaticJsonRpcProvider`

#### Inherited from

[default](../wiki/@liquality.evm.%3Cinternal%3E.default).[getProvider](../wiki/@liquality.evm.%3Cinternal%3E.default#getprovider)

#### Defined in

client/dist/lib/Chain.d.ts:26

___

### getTransactionByHash

▸ **getTransactionByHash**(`txHash`): `Promise`<[`Transaction`](../wiki/@liquality.evm.%3Cinternal%3E.Transaction)<`TransactionResponse`\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `txHash` | `string` |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.evm.%3Cinternal%3E.Transaction)<`TransactionResponse`\>\>

#### Overrides

[default](../wiki/@liquality.evm.%3Cinternal%3E.default).[getTransactionByHash](../wiki/@liquality.evm.%3Cinternal%3E.default#gettransactionbyhash)

#### Defined in

[evm/lib/chain/EvmChainProvider.ts:62](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/evm/lib/chain/EvmChainProvider.ts#L62)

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

[default](../wiki/@liquality.evm.%3Cinternal%3E.default).[sendRawTransaction](../wiki/@liquality.evm.%3Cinternal%3E.default#sendrawtransaction)

#### Defined in

[evm/lib/chain/EvmChainProvider.ts:79](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/evm/lib/chain/EvmChainProvider.ts#L79)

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

[default](../wiki/@liquality.evm.%3Cinternal%3E.default).[sendRpcRequest](../wiki/@liquality.evm.%3Cinternal%3E.default#sendrpcrequest)

#### Defined in

[evm/lib/chain/EvmChainProvider.ts:98](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/evm/lib/chain/EvmChainProvider.ts#L98)

___

### setFeeProvider

▸ **setFeeProvider**(`feeProvider`): `Promise`<`void`\>

Sets the fee provider

#### Parameters

| Name | Type |
| :------ | :------ |
| `feeProvider` | [`default`](../wiki/@liquality.evm.%3Cinternal%3E.default) |

#### Returns

`Promise`<`void`\>

#### Inherited from

[default](../wiki/@liquality.evm.%3Cinternal%3E.default).[setFeeProvider](../wiki/@liquality.evm.%3Cinternal%3E.default#setfeeprovider)

#### Defined in

client/dist/lib/Chain.d.ts:34

___

### setNetwork

▸ **setNetwork**(`network`): `void`

Sets the network

#### Parameters

| Name | Type |
| :------ | :------ |
| `network` | [`Network`](../wiki/@liquality.evm.%3Cinternal%3E.Network) |

#### Returns

`void`

#### Inherited from

[default](../wiki/@liquality.evm.%3Cinternal%3E.default).[setNetwork](../wiki/@liquality.evm.%3Cinternal%3E.default#setnetwork)

#### Defined in

client/dist/lib/Chain.d.ts:18

___

### setProvider

▸ **setProvider**(`provider`): `Promise`<`void`\>

Sets the chain specific provider

#### Parameters

| Name | Type |
| :------ | :------ |
| `provider` | `StaticJsonRpcProvider` |

#### Returns

`Promise`<`void`\>

#### Inherited from

[default](../wiki/@liquality.evm.%3Cinternal%3E.default).[setProvider](../wiki/@liquality.evm.%3Cinternal%3E.default#setprovider)

#### Defined in

client/dist/lib/Chain.d.ts:30
