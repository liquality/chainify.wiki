# Class: Chain<T, N\>

[@liquality/bitcoin-ledger](../wiki/@liquality.bitcoin-ledger).[<internal>](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E).Chain

Represents a connection to a specific blockchain.
Used to fetch chain specific data like blocks, transactions, balances and fees.

## Type parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `T` | `T` | type of the internal provider, e.g. [JsonRpcProvider](https://docs.ethers.io/v5/api/providers/jsonrpc-provider/) for EVM chains |
| `N` | [`Network`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Network) | type of the network. The default value of the type is [Network](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Network) |

## Implements

- [`ChainProvider`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.ChainProvider)

## Table of contents

### Constructors

- [constructor](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Chain#constructor)

### Properties

- [feeProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Chain#feeprovider)
- [network](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Chain#network)
- [provider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Chain#provider)

### Methods

- [getBalance](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Chain#getbalance)
- [getBlockByHash](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Chain#getblockbyhash)
- [getBlockByNumber](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Chain#getblockbynumber)
- [getBlockHeight](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Chain#getblockheight)
- [getFeeProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Chain#getfeeprovider)
- [getFees](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Chain#getfees)
- [getNetwork](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Chain#getnetwork)
- [getProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Chain#getprovider)
- [getTransactionByHash](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Chain#gettransactionbyhash)
- [sendRawTransaction](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Chain#sendrawtransaction)
- [sendRpcRequest](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Chain#sendrpcrequest)
- [setFeeProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Chain#setfeeprovider)
- [setNetwork](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Chain#setnetwork)
- [setProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Chain#setprovider)

## Constructors

### constructor

• **new Chain**<`T`, `N`\>(`network`, `provider?`, `feeProvider?`)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `T` |
| `N` | [`Network`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Network) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `network` | `N` |
| `provider?` | `T` |
| `feeProvider?` | [`Fee`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Fee) |

#### Defined in

client/dist/lib/Chain.d.ts:14

## Properties

### feeProvider

• `Protected` **feeProvider**: [`Fee`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Fee)

#### Defined in

client/dist/lib/Chain.d.ts:11

___

### network

• `Protected` **network**: `N`

#### Defined in

client/dist/lib/Chain.d.ts:12

___

### provider

• `Protected` **provider**: `T`

#### Defined in

client/dist/lib/Chain.d.ts:13

## Methods

### getBalance

▸ `Abstract` **getBalance**(`addresses`, `assets`): `Promise`<`BigNumber`[]\>

**`virtual`**
Get the balance for list of accounts and list of assets

#### Parameters

| Name | Type |
| :------ | :------ |
| `addresses` | [`AddressType`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E#addresstype)[] |
| `assets` | [`Asset`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Asset)[] |

#### Returns

`Promise`<`BigNumber`[]\>

#### Implementation of

[ChainProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.ChainProvider).[getBalance](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.ChainProvider#getbalance)

#### Defined in

client/dist/lib/Chain.d.ts:75

___

### getBlockByHash

▸ `Abstract` **getBlockByHash**(`blockHash`, `includeTx?`): `Promise`<[`Block`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Block)<`any`, `any`\>\>

**`virtual`**
Get a block given its hash.

**`throws`** [UnsupportedMethodError](../wiki/@liquality.errors#unsupportedmethoderror) - Thrown if the chain doesn't support the method

**`throws`** [BlockNotFoundError](../wiki/@liquality.errors#blocknotfounderror) - Thrown if the block doesn't exist

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `blockHash` | `string` | A string that represents the **hash** of the desired block. |
| `includeTx?` | `boolean` | If true, fetches transactions in the block. |

#### Returns

`Promise`<[`Block`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Block)<`any`, `any`\>\>

#### Implementation of

[ChainProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.ChainProvider).[getBlockByHash](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.ChainProvider#getblockbyhash)

#### Defined in

client/dist/lib/Chain.d.ts:48

___

### getBlockByNumber

▸ `Abstract` **getBlockByNumber**(`blockNumber?`, `includeTx?`): `Promise`<[`Block`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Block)<`any`, `any`\>\>

**`virtual`**
Get a block given its number.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `blockNumber?` | `number` | The number of the desired block. |
| `includeTx?` | `boolean` | - |

#### Returns

`Promise`<[`Block`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Block)<`any`, `any`\>\>

#### Implementation of

[ChainProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.ChainProvider).[getBlockByNumber](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.ChainProvider#getblockbynumber)

#### Defined in

client/dist/lib/Chain.d.ts:57

___

### getBlockHeight

▸ `Abstract` **getBlockHeight**(): `Promise`<`number`\>

**`virtual`**
Get current block height of the chain.

#### Returns

`Promise`<`number`\>

#### Implementation of

[ChainProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.ChainProvider).[getBlockHeight](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.ChainProvider#getblockheight)

#### Defined in

client/dist/lib/Chain.d.ts:62

___

### getFeeProvider

▸ **getFeeProvider**(): `Promise`<[`Fee`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Fee)\>

Gets the fee provider

#### Returns

`Promise`<[`Fee`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Fee)\>

#### Defined in

client/dist/lib/Chain.d.ts:38

___

### getFees

▸ `Abstract` **getFees**(): `Promise`<[`FeeDetails`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.FeeDetails)\>

**`virtual`**

#### Returns

`Promise`<[`FeeDetails`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.FeeDetails)\>

The fee details - [FeeDetails](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.FeeDetails)

#### Defined in

client/dist/lib/Chain.d.ts:80

___

### getNetwork

▸ **getNetwork**(): `N`

Gets the connected network

#### Returns

`N`

#### Defined in

client/dist/lib/Chain.d.ts:22

___

### getProvider

▸ **getProvider**(): `T`

Gets the chain specific provider

#### Returns

`T`

#### Defined in

client/dist/lib/Chain.d.ts:26

___

### getTransactionByHash

▸ `Abstract` **getTransactionByHash**(`txHash`): `Promise`<[`Transaction`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Transaction)<`any`\>\>

**`virtual`**
Get a transaction given its hash.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `txHash` | `string` | A string that represents the **hash** of the  desired transaction.  Resolves with a [Transaction](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Transaction) with the same hash as the given input. |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Transaction)<`any`\>\>

#### Implementation of

[ChainProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.ChainProvider).[getTransactionByHash](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.ChainProvider#gettransactionbyhash)

#### Defined in

client/dist/lib/Chain.d.ts:70

___

### sendRawTransaction

▸ `Abstract` **sendRawTransaction**(`rawTransaction`): `Promise`<`string`\>

**`virtual`**
Broadcast a signed transaction to the network.

**`throws`** [UnsupportedMethodError](../wiki/@liquality.errors#unsupportedmethoderror) - Thrown if the chain doesn't support sending of raw transactions

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `rawTransaction` | `string` | A raw transaction usually in the form of a hexadecimal string that represents the serialized transaction. |

#### Returns

`Promise`<`string`\>

the transaction hash

#### Defined in

client/dist/lib/Chain.d.ts:88

___

### sendRpcRequest

▸ `Abstract` **sendRpcRequest**(`method`, `params`): `Promise`<`any`\>

**`virtual`**
Used to send supported RPC requests to the RPC node

**`throws`** [UnsupportedMethodError](../wiki/@liquality.errors#unsupportedmethoderror) - Thrown if the chain provider doesn't support RPC requests

#### Parameters

| Name | Type |
| :------ | :------ |
| `method` | `string` |
| `params` | `any`[] |

#### Returns

`Promise`<`any`\>

#### Defined in

client/dist/lib/Chain.d.ts:94

___

### setFeeProvider

▸ **setFeeProvider**(`feeProvider`): `Promise`<`void`\>

Sets the fee provider

#### Parameters

| Name | Type |
| :------ | :------ |
| `feeProvider` | [`Fee`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Fee) |

#### Returns

`Promise`<`void`\>

#### Defined in

client/dist/lib/Chain.d.ts:34

___

### setNetwork

▸ **setNetwork**(`network`): `void`

Sets the network

#### Parameters

| Name | Type |
| :------ | :------ |
| `network` | `N` |

#### Returns

`void`

#### Defined in

client/dist/lib/Chain.d.ts:18

___

### setProvider

▸ **setProvider**(`provider`): `Promise`<`void`\>

Sets the chain specific provider

#### Parameters

| Name | Type |
| :------ | :------ |
| `provider` | `T` |

#### Returns

`Promise`<`void`\>

#### Defined in

client/dist/lib/Chain.d.ts:30
