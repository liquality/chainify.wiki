# Interface: WalletProvider

[@liquality/bitcoin-ledger](../wiki/@liquality.bitcoin-ledger).[<internal>](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E).WalletProvider

## Implemented by

- [`default`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.default)

## Table of contents

### Properties

- [canUpdateFee](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.WalletProvider#canupdatefee)

### Methods

- [exportPrivateKey](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.WalletProvider#exportprivatekey)
- [getAddresses](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.WalletProvider#getaddresses)
- [getConnectedNetwork](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.WalletProvider#getconnectednetwork)
- [getUnusedAddress](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.WalletProvider#getunusedaddress)
- [getUsedAddresses](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.WalletProvider#getusedaddresses)
- [isWalletAvailable](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.WalletProvider#iswalletavailable)
- [sendBatchTransaction](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.WalletProvider#sendbatchtransaction)
- [sendSweepTransaction](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.WalletProvider#sendsweeptransaction)
- [sendTransaction](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.WalletProvider#sendtransaction)
- [signMessage](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.WalletProvider#signmessage)
- [updateTransactionFee](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.WalletProvider#updatetransactionfee)

## Properties

### canUpdateFee

• `Optional` **canUpdateFee**: `boolean` \| () => `boolean`

Flag indicating if the wallet allows apps to update transaction fees

**`returns`** True if wallet accepts fee updating

#### Defined in

types/dist/lib/Wallet.d.ts:89

## Methods

### exportPrivateKey

▸ `Optional` **exportPrivateKey**(): `Promise`<`string`\>

Exports the private key for the account
for BTC, https://en.bitcoin.it/wiki/Wallet_import_format
for ETH, the privateKey
for NEAR, the secretKey

#### Returns

`Promise`<`string`\>

Resolves with the key as a string

#### Defined in

types/dist/lib/Wallet.d.ts:97

___

### getAddresses

▸ **getAddresses**(`startingIndex?`, `numAddresses?`, `change?`): `Promise`<[`Address`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Address)[]\>

Get addresses/accounts of the user.

#### Parameters

| Name | Type |
| :------ | :------ |
| `startingIndex?` | `number` |
| `numAddresses?` | `number` |
| `change?` | `boolean` |

#### Returns

`Promise`<[`Address`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Address)[]\>

Resolves with a list
 of addresses.
 Rejects with InvalidProviderResponseError if provider's response is invalid.

#### Defined in

types/dist/lib/Wallet.d.ts:21

___

### getConnectedNetwork

▸ **getConnectedNetwork**(): `Promise`<`any`\>

Retrieve the network connected to by the wallet

#### Returns

`Promise`<`any`\>

Resolves with the network object

#### Defined in

types/dist/lib/Wallet.d.ts:79

___

### getUnusedAddress

▸ **getUnusedAddress**(`change?`, `numAddressPerCall?`): `Promise`<[`Address`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Address)\>

Get unused address/account of the user.

#### Parameters

| Name | Type |
| :------ | :------ |
| `change?` | `boolean` |
| `numAddressPerCall?` | `number` |

#### Returns

`Promise`<[`Address`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Address)\>

Resolves with a address
 object.
 Rejects with InvalidProviderResponseError if provider's response is invalid.

#### Defined in

types/dist/lib/Wallet.d.ts:67

___

### getUsedAddresses

▸ **getUsedAddresses**(`numAddressPerCall?`): `Promise`<[`Address`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Address)[]\>

Get used addresses/accounts of the user.

#### Parameters

| Name | Type |
| :------ | :------ |
| `numAddressPerCall?` | `number` |

#### Returns

`Promise`<[`Address`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Address)[]\>

Resolves with a list
 of addresses.
 Rejects with InvalidProviderResponseError if provider's response is invalid.

#### Defined in

types/dist/lib/Wallet.d.ts:29

___

### isWalletAvailable

▸ **isWalletAvailable**(): `Promise`<`boolean`\>

Retrieve the availability status of the wallet

#### Returns

`Promise`<`boolean`\>

True if the wallet is available to use

#### Defined in

types/dist/lib/Wallet.d.ts:84

___

### sendBatchTransaction

▸ **sendBatchTransaction**(`transactions`): `Promise`<[`Transaction`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Transaction)<`any`\>[]\>

Create, sign & broad a transaction with multiple outputs.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `transactions` | [`TransactionRequest`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E#transactionrequest)[] | to, value, data |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Transaction)<`any`\>[]\>

Resolves with a signed transaction.

#### Defined in

types/dist/lib/Wallet.d.ts:58

___

### sendSweepTransaction

▸ **sendSweepTransaction**(`address`, `asset`, `fee?`): `Promise`<[`Transaction`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Transaction)<`any`\>\>

Create, sign & broadcast a sweep transaction.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `address` | [`AddressType`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E#addresstype) | External address. |
| `asset` | [`Asset`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Asset) | - |
| `fee?` | [`FeeType`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E#feetype) | - |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Transaction)<`any`\>\>

Resolves with a signed transaction.

#### Defined in

types/dist/lib/Wallet.d.ts:45

___

### sendTransaction

▸ **sendTransaction**(`options`): `Promise`<[`Transaction`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Transaction)<`any`\>\>

Create, sign & broadcast a transaction.

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`TransactionRequest`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E#transactionrequest) |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Transaction)<`any`\>\>

Resolves with a signed transaction.

#### Defined in

types/dist/lib/Wallet.d.ts:38

___

### signMessage

▸ **signMessage**(`message`, `from`): `Promise`<`string`\>

Sign a message.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `message` | `string` | Message to be signed. |
| `from` | `string` | The address from which the message is signed. |

#### Returns

`Promise`<`string`\>

Resolves with a signed message.

#### Defined in

types/dist/lib/Wallet.d.ts:74

___

### updateTransactionFee

▸ **updateTransactionFee**(`tx`, `newFee`): `Promise`<[`Transaction`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Transaction)<`any`\>\>

Update the fee of a transaction.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `tx` | `string` \| [`Transaction`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Transaction)<`any`\> | Transaction object or hash of the transaction to update |
| `newFee` | [`FeeType`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E#feetype) | New fee price in native unit (e.g. sat/b, wei) |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Transaction)<`any`\>\>

Resolves with the new transaction

#### Defined in

types/dist/lib/Wallet.d.ts:52
