# Class: Wallet<T, S\>

[@liquality/bitcoin-ledger](../wiki/@liquality.bitcoin-ledger).[<internal>](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E).Wallet

## Type parameters

| Name |
| :------ |
| `T` |
| `S` |

## Hierarchy

- **`Wallet`**

  ↳ [`BitcoinBaseWalletProvider`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider)

## Implements

- [`WalletProvider`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.WalletProvider)

## Table of contents

### Constructors

- [constructor](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Wallet#constructor)

### Properties

- [chainProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Wallet#chainprovider)

### Methods

- [canUpdateFee](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Wallet#canupdatefee)
- [exportPrivateKey](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Wallet#exportprivatekey)
- [getAddress](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Wallet#getaddress)
- [getAddresses](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Wallet#getaddresses)
- [getBalance](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Wallet#getbalance)
- [getChainProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Wallet#getchainprovider)
- [getConnectedNetwork](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Wallet#getconnectednetwork)
- [getSigner](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Wallet#getsigner)
- [getUnusedAddress](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Wallet#getunusedaddress)
- [getUsedAddresses](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Wallet#getusedaddresses)
- [isWalletAvailable](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Wallet#iswalletavailable)
- [sendBatchTransaction](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Wallet#sendbatchtransaction)
- [sendSweepTransaction](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Wallet#sendsweeptransaction)
- [sendTransaction](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Wallet#sendtransaction)
- [setChainProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Wallet#setchainprovider)
- [signMessage](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Wallet#signmessage)
- [updateTransactionFee](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Wallet#updatetransactionfee)

## Constructors

### constructor

• **new Wallet**<`T`, `S`\>(`chainProvider?`)

#### Type parameters

| Name |
| :------ |
| `T` |
| `S` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `chainProvider?` | [`Chain`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Chain)<`T`, [`Network`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Network)\> |

#### Defined in

client/dist/lib/Wallet.d.ts:5

## Properties

### chainProvider

• `Protected` **chainProvider**: [`Chain`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Chain)<`T`, [`Network`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Network)\>

#### Defined in

client/dist/lib/Wallet.d.ts:4

## Methods

### canUpdateFee

▸ `Abstract` **canUpdateFee**(): `boolean`

#### Returns

`boolean`

#### Implementation of

WalletProvider.canUpdateFee

#### Defined in

client/dist/lib/Wallet.d.ts:22

___

### exportPrivateKey

▸ `Abstract` **exportPrivateKey**(): `Promise`<`string`\>

Exports the private key for the account
for BTC, https://en.bitcoin.it/wiki/Wallet_import_format
for ETH, the privateKey
for NEAR, the secretKey

#### Returns

`Promise`<`string`\>

#### Implementation of

[WalletProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.WalletProvider).[exportPrivateKey](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.WalletProvider#exportprivatekey)

#### Defined in

client/dist/lib/Wallet.d.ts:20

___

### getAddress

▸ `Abstract` **getAddress**(): `Promise`<[`AddressType`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E#addresstype)\>

#### Returns

`Promise`<[`AddressType`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E#addresstype)\>

#### Defined in

client/dist/lib/Wallet.d.ts:10

___

### getAddresses

▸ `Abstract` **getAddresses**(`start?`, `numAddresses?`, `change?`): `Promise`<[`Address`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Address)[]\>

Get addresses/accounts of the user.

#### Parameters

| Name | Type |
| :------ | :------ |
| `start?` | `number` |
| `numAddresses?` | `number` |
| `change?` | `boolean` |

#### Returns

`Promise`<[`Address`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Address)[]\>

#### Implementation of

[WalletProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.WalletProvider).[getAddresses](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.WalletProvider#getaddresses)

#### Defined in

client/dist/lib/Wallet.d.ts:13

___

### getBalance

▸ `Abstract` **getBalance**(`assets`): `Promise`<`BigNumber`[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `assets` | [`Asset`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Asset)[] |

#### Returns

`Promise`<`BigNumber`[]\>

#### Defined in

client/dist/lib/Wallet.d.ts:19

___

### getChainProvider

▸ **getChainProvider**(): [`Chain`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Chain)<`T`, [`Network`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Network)\>

#### Returns

[`Chain`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Chain)<`T`, [`Network`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Network)\>

#### Defined in

client/dist/lib/Wallet.d.ts:7

___

### getConnectedNetwork

▸ `Abstract` **getConnectedNetwork**(): `Promise`<[`Network`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Network)\>

Retrieve the network connected to by the wallet

#### Returns

`Promise`<[`Network`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Network)\>

#### Implementation of

[WalletProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.WalletProvider).[getConnectedNetwork](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.WalletProvider#getconnectednetwork)

#### Defined in

client/dist/lib/Wallet.d.ts:8

___

### getSigner

▸ `Abstract` **getSigner**(): `S`

#### Returns

`S`

#### Defined in

client/dist/lib/Wallet.d.ts:9

___

### getUnusedAddress

▸ `Abstract` **getUnusedAddress**(`change?`, `numAddressPerCall?`): `Promise`<[`Address`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Address)\>

Get unused address/account of the user.

#### Parameters

| Name | Type |
| :------ | :------ |
| `change?` | `boolean` |
| `numAddressPerCall?` | `number` |

#### Returns

`Promise`<[`Address`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Address)\>

#### Implementation of

[WalletProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.WalletProvider).[getUnusedAddress](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.WalletProvider#getunusedaddress)

#### Defined in

client/dist/lib/Wallet.d.ts:11

___

### getUsedAddresses

▸ `Abstract` **getUsedAddresses**(`numAddressPerCall?`): `Promise`<[`Address`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Address)[]\>

Get used addresses/accounts of the user.

#### Parameters

| Name | Type |
| :------ | :------ |
| `numAddressPerCall?` | `number` |

#### Returns

`Promise`<[`Address`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Address)[]\>

#### Implementation of

[WalletProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.WalletProvider).[getUsedAddresses](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.WalletProvider#getusedaddresses)

#### Defined in

client/dist/lib/Wallet.d.ts:12

___

### isWalletAvailable

▸ `Abstract` **isWalletAvailable**(): `Promise`<`boolean`\>

Retrieve the availability status of the wallet

#### Returns

`Promise`<`boolean`\>

#### Implementation of

[WalletProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.WalletProvider).[isWalletAvailable](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.WalletProvider#iswalletavailable)

#### Defined in

client/dist/lib/Wallet.d.ts:21

___

### sendBatchTransaction

▸ `Abstract` **sendBatchTransaction**(`txRequests`): `Promise`<[`Transaction`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Transaction)<`any`\>[]\>

Create, sign & broad a transaction with multiple outputs.

#### Parameters

| Name | Type |
| :------ | :------ |
| `txRequests` | [`TransactionRequest`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E#transactionrequest)[] |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Transaction)<`any`\>[]\>

#### Implementation of

[WalletProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.WalletProvider).[sendBatchTransaction](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.WalletProvider#sendbatchtransaction)

#### Defined in

client/dist/lib/Wallet.d.ts:16

___

### sendSweepTransaction

▸ `Abstract` **sendSweepTransaction**(`address`, `asset`, `fee?`): `Promise`<[`Transaction`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Transaction)<`any`\>\>

Create, sign & broadcast a sweep transaction.

#### Parameters

| Name | Type |
| :------ | :------ |
| `address` | [`AddressType`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E#addresstype) |
| `asset` | [`Asset`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Asset) |
| `fee?` | [`FeeType`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E#feetype) |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Transaction)<`any`\>\>

#### Implementation of

[WalletProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.WalletProvider).[sendSweepTransaction](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.WalletProvider#sendsweeptransaction)

#### Defined in

client/dist/lib/Wallet.d.ts:17

___

### sendTransaction

▸ `Abstract` **sendTransaction**(`txRequest`): `Promise`<[`Transaction`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Transaction)<`any`\>\>

Create, sign & broadcast a transaction.

#### Parameters

| Name | Type |
| :------ | :------ |
| `txRequest` | [`TransactionRequest`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E#transactionrequest) |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Transaction)<`any`\>\>

#### Implementation of

[WalletProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.WalletProvider).[sendTransaction](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.WalletProvider#sendtransaction)

#### Defined in

client/dist/lib/Wallet.d.ts:15

___

### setChainProvider

▸ **setChainProvider**(`chainProvider`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `chainProvider` | [`Chain`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Chain)<`T`, [`Network`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Network)\> |

#### Returns

`void`

#### Defined in

client/dist/lib/Wallet.d.ts:6

___

### signMessage

▸ `Abstract` **signMessage**(`message`, `from`): `Promise`<`string`\>

Sign a message.

#### Parameters

| Name | Type |
| :------ | :------ |
| `message` | `string` |
| `from` | [`AddressType`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E#addresstype) |

#### Returns

`Promise`<`string`\>

#### Implementation of

[WalletProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.WalletProvider).[signMessage](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.WalletProvider#signmessage)

#### Defined in

client/dist/lib/Wallet.d.ts:14

___

### updateTransactionFee

▸ `Abstract` **updateTransactionFee**(`tx`, `newFee`): `Promise`<[`Transaction`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Transaction)<`any`\>\>

Update the fee of a transaction.

#### Parameters

| Name | Type |
| :------ | :------ |
| `tx` | `string` \| [`Transaction`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Transaction)<`any`\> |
| `newFee` | [`FeeType`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E#feetype) |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Transaction)<`any`\>\>

#### Implementation of

[WalletProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.WalletProvider).[updateTransactionFee](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.WalletProvider#updatetransactionfee)

#### Defined in

client/dist/lib/Wallet.d.ts:18
