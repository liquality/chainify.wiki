# Class: EvmChainProvider

[@liquality/evm](../wiki/@liquality.evm).EvmChainProvider

Represents a connection to any EVM network.
Used to fetch chain specific data like blocks, transactions, balances and fees. It uses [ethersjs](https://docs.ethers.io/v5/api)

Example:
```typescript
import { providers } from 'ethers';
import { EvmNetworks, EvmChainProvider } from '@liquality/evm';

const provider = new providers.StaticJsonRpcProvider(EvmNetworks.ganache.rpcUrl);
const chainProvider = new EvmChainProvider(EvmNetworks.ganache, provider, null);
```

## Hierarchy

- [`Chain`](../wiki/@liquality.evm.%3Cinternal%3E.Chain)<`StaticJsonRpcProvider`\>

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
| `feeProvider?` | [`Fee`](../wiki/@liquality.evm.%3Cinternal%3E.Fee) | Instance of [Fee](../wiki/@liquality.client.Fee). If not passed, it uses [getFeeData](https://docs.ethers.io/v5/api/providers/provider/#Provider-getFeeData) from the ethers provider. |

#### Overrides

[Chain](../wiki/@liquality.evm.%3Cinternal%3E.Chain).[constructor](../wiki/@liquality.evm.%3Cinternal%3E.Chain#constructor)

#### Defined in

[evm/lib/chain/EvmChainProvider.ts:34](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/evm/lib/chain/EvmChainProvider.ts#L34)

## Properties

### feeProvider

• `Protected` **feeProvider**: [`Fee`](../wiki/@liquality.evm.%3Cinternal%3E.Fee)

#### Inherited from

[Chain](../wiki/@liquality.evm.%3Cinternal%3E.Chain).[feeProvider](../wiki/@liquality.evm.%3Cinternal%3E.Chain#feeprovider)

#### Defined in

client/dist/lib/Chain.d.ts:11

___

### multicall

• `Protected` **multicall**: [`EvmMulticallProvider`](../wiki/@liquality.evm.EvmMulticallProvider)

#### Defined in

[evm/lib/chain/EvmChainProvider.ts:25](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/evm/lib/chain/EvmChainProvider.ts#L25)

___

### network

• `Protected` **network**: [`Network`](../wiki/@liquality.evm.%3Cinternal%3E.Network)

#### Inherited from

[Chain](../wiki/@liquality.evm.%3Cinternal%3E.Chain).[network](../wiki/@liquality.evm.%3Cinternal%3E.Chain#network)

#### Defined in

client/dist/lib/Chain.d.ts:12

___

### provider

• `Protected` **provider**: `StaticJsonRpcProvider`

#### Inherited from

[Chain](../wiki/@liquality.evm.%3Cinternal%3E.Chain).[provider](../wiki/@liquality.evm.%3Cinternal%3E.Chain#provider)

#### Defined in

client/dist/lib/Chain.d.ts:13

## Methods

### getBalance

▸ **getBalance**(`addresses`, `assets`): `Promise`<`BigNumber`[]\>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `addresses` | [`AddressType`](../wiki/@liquality.evm.%3Cinternal%3E#addresstype)[] | currently fetches the balances only for `addresses[0]` |
| `assets` | [`Asset`](../wiki/@liquality.evm.%3Cinternal%3E.Asset)[] | the list of assets |

#### Returns

`Promise`<`BigNumber`[]\>

- the balances of `assets` in the passed order

#### Overrides

[Chain](../wiki/@liquality.evm.%3Cinternal%3E.Chain).[getBalance](../wiki/@liquality.evm.%3Cinternal%3E.Chain#getbalance)

#### Defined in

[evm/lib/chain/EvmChainProvider.ts:106](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/evm/lib/chain/EvmChainProvider.ts#L106)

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

If `includeTx` is `false` the `_raw` object type is [EthersBlock](https://docs.ethers.io/v5/api/providers/types/#providers-Block).

If `includeTx` is `true`  the `_raw` object type [BlockWithTransactions](https://docs.ethers.io/v5/api/providers/types/#providers-BlockWithTransactions)
and `transactions` array with type [EthersTransactionResponse](https://docs.ethers.io/v5/api/providers/types/#providers-TransactionResponse)

#### Overrides

[Chain](../wiki/@liquality.evm.%3Cinternal%3E.Chain).[getBlockByHash](../wiki/@liquality.evm.%3Cinternal%3E.Chain#getblockbyhash)

#### Defined in

[evm/lib/chain/EvmChainProvider.ts:52](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/evm/lib/chain/EvmChainProvider.ts#L52)

___

### getBlockByNumber

▸ **getBlockByNumber**(`blockNumber?`, `includeTx?`): `Promise`<[`Block`](../wiki/@liquality.evm.%3Cinternal%3E.Block)<`Block` \| `BlockWithTransactions`, `TransactionResponse`\>\>

#### Parameters

| Name | Type | Default value | Description |
| :------ | :------ | :------ | :------ |
| `blockNumber?` | `number` | `undefined` | the number of the block. If not passed, it fetches the latest block |
| `includeTx` | `boolean` | `false` | - |

#### Returns

`Promise`<[`Block`](../wiki/@liquality.evm.%3Cinternal%3E.Block)<`Block` \| `BlockWithTransactions`, `TransactionResponse`\>\>

If `includeTx` is `false` the `_raw` object type is [EthersBlock](https://docs.ethers.io/v5/api/providers/types/#providers-Block).

If `includeTx` is `true`  the `_raw` object type [BlockWithTransactions](https://docs.ethers.io/v5/api/providers/types/#providers-BlockWithTransactions)
and `transactions` array with type [EthersTransactionResponse](https://docs.ethers.io/v5/api/providers/types/#providers-TransactionResponse)

#### Overrides

[Chain](../wiki/@liquality.evm.%3Cinternal%3E.Chain).[getBlockByNumber](../wiki/@liquality.evm.%3Cinternal%3E.Chain#getblockbynumber)

#### Defined in

[evm/lib/chain/EvmChainProvider.ts:67](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/evm/lib/chain/EvmChainProvider.ts#L67)

___

### getBlockHeight

▸ **getBlockHeight**(): `Promise`<`number`\>

#### Returns

`Promise`<`number`\>

resolves with the latest block number

#### Overrides

[Chain](../wiki/@liquality.evm.%3Cinternal%3E.Chain).[getBlockHeight](../wiki/@liquality.evm.%3Cinternal%3E.Chain#getblockheight)

#### Defined in

[evm/lib/chain/EvmChainProvider.ts:80](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/evm/lib/chain/EvmChainProvider.ts#L80)

___

### getFeeProvider

▸ **getFeeProvider**(): `Promise`<[`Fee`](../wiki/@liquality.evm.%3Cinternal%3E.Fee)\>

Gets the fee provider

#### Returns

`Promise`<[`Fee`](../wiki/@liquality.evm.%3Cinternal%3E.Fee)\>

#### Inherited from

[Chain](../wiki/@liquality.evm.%3Cinternal%3E.Chain).[getFeeProvider](../wiki/@liquality.evm.%3Cinternal%3E.Chain#getfeeprovider)

#### Defined in

client/dist/lib/Chain.d.ts:38

___

### getFees

▸ **getFees**(): `Promise`<[`FeeDetails`](../wiki/@liquality.evm.%3Cinternal%3E.FeeDetails)\>

If the `feeProvider` is not defined, it fetches the fees from [getFeeData](https://docs.ethers.io/v5/api/providers/provider/#Provider-getFeeData)

#### Returns

`Promise`<[`FeeDetails`](../wiki/@liquality.evm.%3Cinternal%3E.FeeDetails)\>

#### Overrides

[Chain](../wiki/@liquality.evm.%3Cinternal%3E.Chain).[getFees](../wiki/@liquality.evm.%3Cinternal%3E.Chain#getfees)

#### Defined in

[evm/lib/chain/EvmChainProvider.ts:123](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/evm/lib/chain/EvmChainProvider.ts#L123)

___

### getNetwork

▸ **getNetwork**(): [`Network`](../wiki/@liquality.evm.%3Cinternal%3E.Network)

Gets the connected network

#### Returns

[`Network`](../wiki/@liquality.evm.%3Cinternal%3E.Network)

#### Inherited from

[Chain](../wiki/@liquality.evm.%3Cinternal%3E.Chain).[getNetwork](../wiki/@liquality.evm.%3Cinternal%3E.Chain#getnetwork)

#### Defined in

client/dist/lib/Chain.d.ts:22

___

### getProvider

▸ **getProvider**(): `StaticJsonRpcProvider`

Gets the chain specific provider

#### Returns

`StaticJsonRpcProvider`

#### Inherited from

[Chain](../wiki/@liquality.evm.%3Cinternal%3E.Chain).[getProvider](../wiki/@liquality.evm.%3Cinternal%3E.Chain#getprovider)

#### Defined in

client/dist/lib/Chain.d.ts:26

___

### getTransactionByHash

▸ **getTransactionByHash**(`txHash`): `Promise`<[`Transaction`](../wiki/@liquality.evm.%3Cinternal%3E.Transaction)<`TransactionResponse`\>\>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `txHash` | `string` | the transaction hash prefixed with `0x` |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.evm.%3Cinternal%3E.Transaction)<`TransactionResponse`\>\>

a transaction object with _raw object type
of [EthersTransactionResponse](https://docs.ethers.io/v5/api/providers/types/#providers-TransactionResponse)

#### Overrides

[Chain](../wiki/@liquality.evm.%3Cinternal%3E.Chain).[getTransactionByHash](../wiki/@liquality.evm.%3Cinternal%3E.Chain#gettransactionbyhash)

#### Defined in

[evm/lib/chain/EvmChainProvider.ts:89](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/evm/lib/chain/EvmChainProvider.ts#L89)

___

### sendRawTransaction

▸ **sendRawTransaction**(`rawTransaction`): `Promise`<`string`\>

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `rawTransaction` | `string` | the signed transaction |

#### Returns

`Promise`<`string`\>

the hash of the transaction

#### Overrides

[Chain](../wiki/@liquality.evm.%3Cinternal%3E.Chain).[sendRawTransaction](../wiki/@liquality.evm.%3Cinternal%3E.Chain#sendrawtransaction)

#### Defined in

[evm/lib/chain/EvmChainProvider.ts:115](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/evm/lib/chain/EvmChainProvider.ts#L115)

___

### sendRpcRequest

▸ **sendRpcRequest**(`method`, `params`): `Promise`<`any`\>

**`throws`** [UnsupportedMethodError](../wiki/@liquality.errors#unsupportedmethoderror) if the ethers provider doesn't support rpc calls

#### Parameters

| Name | Type |
| :------ | :------ |
| `method` | `string` |
| `params` | `any`[] |

#### Returns

`Promise`<`any`\>

#### Overrides

[Chain](../wiki/@liquality.evm.%3Cinternal%3E.Chain).[sendRpcRequest](../wiki/@liquality.evm.%3Cinternal%3E.Chain#sendrpcrequest)

#### Defined in

[evm/lib/chain/EvmChainProvider.ts:140](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/evm/lib/chain/EvmChainProvider.ts#L140)

___

### setFeeProvider

▸ **setFeeProvider**(`feeProvider`): `Promise`<`void`\>

Sets the fee provider

#### Parameters

| Name | Type |
| :------ | :------ |
| `feeProvider` | [`Fee`](../wiki/@liquality.evm.%3Cinternal%3E.Fee) |

#### Returns

`Promise`<`void`\>

#### Inherited from

[Chain](../wiki/@liquality.evm.%3Cinternal%3E.Chain).[setFeeProvider](../wiki/@liquality.evm.%3Cinternal%3E.Chain#setfeeprovider)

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

[Chain](../wiki/@liquality.evm.%3Cinternal%3E.Chain).[setNetwork](../wiki/@liquality.evm.%3Cinternal%3E.Chain#setnetwork)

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

[Chain](../wiki/@liquality.evm.%3Cinternal%3E.Chain).[setProvider](../wiki/@liquality.evm.%3Cinternal%3E.Chain#setprovider)

#### Defined in

client/dist/lib/Chain.d.ts:30
