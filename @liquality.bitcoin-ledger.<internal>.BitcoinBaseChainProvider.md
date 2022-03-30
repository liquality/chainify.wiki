# Class: BitcoinBaseChainProvider

[@liquality/bitcoin-ledger](../wiki/@liquality.bitcoin-ledger).[<internal>](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E).BitcoinBaseChainProvider

## Table of contents

### Constructors

- [constructor](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseChainProvider#constructor)

### Methods

- [formatTransaction](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseChainProvider#formattransaction)
- [getAddressTransactionCounts](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseChainProvider#getaddresstransactioncounts)
- [getFeePerByte](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseChainProvider#getfeeperbyte)
- [getMinRelayFee](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseChainProvider#getminrelayfee)
- [getRawTransactionByHash](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseChainProvider#getrawtransactionbyhash)
- [getTransactionHex](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseChainProvider#gettransactionhex)
- [getUnspentTransactions](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseChainProvider#getunspenttransactions)

## Constructors

### constructor

• **new BitcoinBaseChainProvider**()

## Methods

### formatTransaction

▸ `Abstract` **formatTransaction**(`tx`, `currentHeight`): `Promise`<[`Transaction`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Transaction)<`any`\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `tx` | `any` |
| `currentHeight` | `number` |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Transaction)<`any`\>\>

#### Defined in

bitcoin/dist/lib/chain/BitcoinBaseChainProvider.d.ts:4

___

### getAddressTransactionCounts

▸ `Abstract` **getAddressTransactionCounts**(`_addresses`): `Promise`<[`AddressTxCounts`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E#addresstxcounts)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `_addresses` | [`AddressType`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E#addresstype)[] |

#### Returns

`Promise`<[`AddressTxCounts`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E#addresstxcounts)\>

#### Defined in

bitcoin/dist/lib/chain/BitcoinBaseChainProvider.d.ts:9

___

### getFeePerByte

▸ `Abstract` **getFeePerByte**(`numberOfBlocks?`): `Promise`<`number`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `numberOfBlocks?` | `number` |

#### Returns

`Promise`<`number`\>

#### Defined in

bitcoin/dist/lib/chain/BitcoinBaseChainProvider.d.ts:7

___

### getMinRelayFee

▸ `Abstract` **getMinRelayFee**(): `Promise`<`number`\>

#### Returns

`Promise`<`number`\>

#### Defined in

bitcoin/dist/lib/chain/BitcoinBaseChainProvider.d.ts:10

___

### getRawTransactionByHash

▸ `Abstract` **getRawTransactionByHash**(`transactionHash`): `Promise`<`string`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `transactionHash` | `string` |

#### Returns

`Promise`<`string`\>

#### Defined in

bitcoin/dist/lib/chain/BitcoinBaseChainProvider.d.ts:5

___

### getTransactionHex

▸ `Abstract` **getTransactionHex**(`transactionHash`): `Promise`<`string`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `transactionHash` | `string` |

#### Returns

`Promise`<`string`\>

#### Defined in

bitcoin/dist/lib/chain/BitcoinBaseChainProvider.d.ts:6

___

### getUnspentTransactions

▸ `Abstract` **getUnspentTransactions**(`addresses`): `Promise`<[`UTXO`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.UTXO)[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `addresses` | [`AddressType`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E#addresstype)[] |

#### Returns

`Promise`<[`UTXO`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.UTXO)[]\>

#### Defined in

bitcoin/dist/lib/chain/BitcoinBaseChainProvider.d.ts:8
