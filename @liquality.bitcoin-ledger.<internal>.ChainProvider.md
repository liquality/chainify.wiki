# Interface: ChainProvider

[@liquality/bitcoin-ledger](../wiki/@liquality.bitcoin-ledger).[<internal>](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E).ChainProvider

## Implemented by

- [`default`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.default)

## Table of contents

### Methods

- [getBalance](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.ChainProvider#getbalance)
- [getBlockByHash](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.ChainProvider#getblockbyhash)
- [getBlockByNumber](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.ChainProvider#getblockbynumber)
- [getBlockHeight](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.ChainProvider#getblockheight)
- [getTransactionByHash](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.ChainProvider#gettransactionbyhash)

## Methods

### getBalance

▸ **getBalance**(`addresses`, `assets`): `Promise`<`BigNumber`[]\>

Get the balance of an account given its addresses.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `addresses` | [`AddressType`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E#addresstype)[] | A list of addresses. |
| `assets` | [`Asset`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Asset)[] | - |

#### Returns

`Promise`<`BigNumber`[]\>

If addresses is given,
 returns the cumulative balance of the given addresses. Otherwise returns the balance
 of the addresses that the signing provider controls.
 Rejects with InvalidProviderResponseError if provider's response is invalid.

#### Defined in

types/dist/lib/Chain.d.ts:56

___

### getBlockByHash

▸ **getBlockByHash**(`blockHash`, `includeTx?`): `Promise`<[`Block`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Block)<`any`, `any`\>\>

Get a block given its hash.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `blockHash` | `string` | A hexadecimal string that represents the  *hash* of the desired block. |
| `includeTx?` | `boolean` | - |

#### Returns

`Promise`<[`Block`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Block)<`any`, `any`\>\>

 Resolves with a Block with the same hash as the given input.
 If `includeTx` is true, the transaction property is an array of Transactions;
 otherwise, it is a list of transaction hashes.
 Rejects with TypeError if input is invalid.
 Rejects with InvalidProviderResponseError if provider's response is invalid.

#### Defined in

types/dist/lib/Chain.d.ts:18

___

### getBlockByNumber

▸ **getBlockByNumber**(`blockNumber`, `includeTx?`): `Promise`<[`Block`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Block)<`any`, `any`\>\>

Get a block given its number.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `blockNumber` | `number` | The number of the desired block. |
| `includeTx?` | `boolean` | - |

#### Returns

`Promise`<[`Block`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Block)<`any`, `any`\>\>

 Resolves with a Block with the same number as the given input.
 If `includeTx` is true, the transaction property is an array of Transactions;
 otherwise, it is a list of transaction hashes.
 Rejects with TypeError if input is invalid.
 Rejects with InvalidProviderResponseError if provider's response is invalid.

#### Defined in

types/dist/lib/Chain.d.ts:30

___

### getBlockHeight

▸ **getBlockHeight**(): `Promise`<`number`\>

Get current block height of the chain.

#### Returns

`Promise`<`number`\>

Resolves with
 chain height.
 Rejects with InvalidProviderResponseError if provider's response is invalid.

#### Defined in

types/dist/lib/Chain.d.ts:37

___

### getTransactionByHash

▸ **getTransactionByHash**(`txHash`): `Promise`<[`Transaction`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Transaction)<`any`\>\>

Get a transaction given its hash.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `txHash` | `string` | A hexadecimal string that represents the *hash* of the  desired transaction. |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Transaction)<`any`\>\>

 Resolves with a Transaction with the same hash as the given input.
 Rejects with TypeError if input is invalid.
 Rejects with InvalidProviderResponseError if provider's response is invalid.

#### Defined in

types/dist/lib/Chain.d.ts:47
