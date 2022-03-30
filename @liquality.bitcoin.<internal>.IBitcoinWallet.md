# Interface: IBitcoinWallet<T, S\>

[@liquality/bitcoin](../wiki/@liquality.bitcoin).[<internal>](../wiki/@liquality.bitcoin.%3Cinternal%3E).IBitcoinWallet

## Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `T` |
| `S` | `any` |

## Hierarchy

- [`Wallet`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Wallet)<`T`, `S`\>

  ↳ **`IBitcoinWallet`**

## Implemented by

- [`BitcoinHDWalletProvider`](../wiki/@liquality.bitcoin.BitcoinHDWalletProvider)
- [`BitcoinNodeWalletProvider`](../wiki/@liquality.bitcoin.BitcoinNodeWalletProvider)

## Table of contents

### Properties

- [chainProvider](../wiki/@liquality.bitcoin.%3Cinternal%3E.IBitcoinWallet#chainprovider)

### Methods

- [canUpdateFee](../wiki/@liquality.bitcoin.%3Cinternal%3E.IBitcoinWallet#canupdatefee)
- [exportPrivateKey](../wiki/@liquality.bitcoin.%3Cinternal%3E.IBitcoinWallet#exportprivatekey)
- [getAddress](../wiki/@liquality.bitcoin.%3Cinternal%3E.IBitcoinWallet#getaddress)
- [getAddresses](../wiki/@liquality.bitcoin.%3Cinternal%3E.IBitcoinWallet#getaddresses)
- [getBalance](../wiki/@liquality.bitcoin.%3Cinternal%3E.IBitcoinWallet#getbalance)
- [getChainProvider](../wiki/@liquality.bitcoin.%3Cinternal%3E.IBitcoinWallet#getchainprovider)
- [getConnectedNetwork](../wiki/@liquality.bitcoin.%3Cinternal%3E.IBitcoinWallet#getconnectednetwork)
- [getSigner](../wiki/@liquality.bitcoin.%3Cinternal%3E.IBitcoinWallet#getsigner)
- [getUnusedAddress](../wiki/@liquality.bitcoin.%3Cinternal%3E.IBitcoinWallet#getunusedaddress)
- [getUsedAddresses](../wiki/@liquality.bitcoin.%3Cinternal%3E.IBitcoinWallet#getusedaddresses)
- [getWalletAddress](../wiki/@liquality.bitcoin.%3Cinternal%3E.IBitcoinWallet#getwalletaddress)
- [isWalletAvailable](../wiki/@liquality.bitcoin.%3Cinternal%3E.IBitcoinWallet#iswalletavailable)
- [sendBatchTransaction](../wiki/@liquality.bitcoin.%3Cinternal%3E.IBitcoinWallet#sendbatchtransaction)
- [sendSweepTransaction](../wiki/@liquality.bitcoin.%3Cinternal%3E.IBitcoinWallet#sendsweeptransaction)
- [sendTransaction](../wiki/@liquality.bitcoin.%3Cinternal%3E.IBitcoinWallet#sendtransaction)
- [setChainProvider](../wiki/@liquality.bitcoin.%3Cinternal%3E.IBitcoinWallet#setchainprovider)
- [signMessage](../wiki/@liquality.bitcoin.%3Cinternal%3E.IBitcoinWallet#signmessage)
- [signPSBT](../wiki/@liquality.bitcoin.%3Cinternal%3E.IBitcoinWallet#signpsbt)
- [updateTransactionFee](../wiki/@liquality.bitcoin.%3Cinternal%3E.IBitcoinWallet#updatetransactionfee)

## Properties

### chainProvider

• `Protected` **chainProvider**: [`Chain`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Chain)<`T`, [`Network`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Network)\>

#### Inherited from

[Wallet](../wiki/@liquality.bitcoin.%3Cinternal%3E.Wallet).[chainProvider](../wiki/@liquality.bitcoin.%3Cinternal%3E.Wallet#chainprovider)

#### Defined in

client/dist/lib/Wallet.d.ts:4

## Methods

### canUpdateFee

▸ `Abstract` **canUpdateFee**(): `boolean`

#### Returns

`boolean`

#### Inherited from

[Wallet](../wiki/@liquality.bitcoin.%3Cinternal%3E.Wallet).[canUpdateFee](../wiki/@liquality.bitcoin.%3Cinternal%3E.Wallet#canupdatefee)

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

#### Inherited from

[Wallet](../wiki/@liquality.bitcoin.%3Cinternal%3E.Wallet).[exportPrivateKey](../wiki/@liquality.bitcoin.%3Cinternal%3E.Wallet#exportprivatekey)

#### Defined in

client/dist/lib/Wallet.d.ts:20

___

### getAddress

▸ `Abstract` **getAddress**(): `Promise`<[`AddressType`](../wiki/@liquality.bitcoin.%3Cinternal%3E#addresstype)\>

#### Returns

`Promise`<[`AddressType`](../wiki/@liquality.bitcoin.%3Cinternal%3E#addresstype)\>

#### Inherited from

[Wallet](../wiki/@liquality.bitcoin.%3Cinternal%3E.Wallet).[getAddress](../wiki/@liquality.bitcoin.%3Cinternal%3E.Wallet#getaddress)

#### Defined in

client/dist/lib/Wallet.d.ts:10

___

### getAddresses

▸ `Abstract` **getAddresses**(`start?`, `numAddresses?`, `change?`): `Promise`<[`Address`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Address)[]\>

Get addresses/accounts of the user.

#### Parameters

| Name | Type |
| :------ | :------ |
| `start?` | `number` |
| `numAddresses?` | `number` |
| `change?` | `boolean` |

#### Returns

`Promise`<[`Address`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Address)[]\>

#### Inherited from

[Wallet](../wiki/@liquality.bitcoin.%3Cinternal%3E.Wallet).[getAddresses](../wiki/@liquality.bitcoin.%3Cinternal%3E.Wallet#getaddresses)

#### Defined in

client/dist/lib/Wallet.d.ts:13

___

### getBalance

▸ `Abstract` **getBalance**(`assets`): `Promise`<`BigNumber`[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `assets` | [`Asset`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Asset)[] |

#### Returns

`Promise`<`BigNumber`[]\>

#### Inherited from

[Wallet](../wiki/@liquality.bitcoin.%3Cinternal%3E.Wallet).[getBalance](../wiki/@liquality.bitcoin.%3Cinternal%3E.Wallet#getbalance)

#### Defined in

client/dist/lib/Wallet.d.ts:19

___

### getChainProvider

▸ **getChainProvider**(): [`Chain`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Chain)<`T`, [`Network`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Network)\>

#### Returns

[`Chain`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Chain)<`T`, [`Network`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Network)\>

#### Overrides

[Wallet](../wiki/@liquality.bitcoin.%3Cinternal%3E.Wallet).[getChainProvider](../wiki/@liquality.bitcoin.%3Cinternal%3E.Wallet#getchainprovider)

#### Defined in

[bitcoin/lib/wallet/IBitcoinWallet.ts:6](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/wallet/IBitcoinWallet.ts#L6)

___

### getConnectedNetwork

▸ `Abstract` **getConnectedNetwork**(): `Promise`<[`Network`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Network)\>

Retrieve the network connected to by the wallet

#### Returns

`Promise`<[`Network`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Network)\>

#### Inherited from

[Wallet](../wiki/@liquality.bitcoin.%3Cinternal%3E.Wallet).[getConnectedNetwork](../wiki/@liquality.bitcoin.%3Cinternal%3E.Wallet#getconnectednetwork)

#### Defined in

client/dist/lib/Wallet.d.ts:8

___

### getSigner

▸ `Abstract` **getSigner**(): `S`

#### Returns

`S`

#### Inherited from

[Wallet](../wiki/@liquality.bitcoin.%3Cinternal%3E.Wallet).[getSigner](../wiki/@liquality.bitcoin.%3Cinternal%3E.Wallet#getsigner)

#### Defined in

client/dist/lib/Wallet.d.ts:9

___

### getUnusedAddress

▸ `Abstract` **getUnusedAddress**(`change?`, `numAddressPerCall?`): `Promise`<[`Address`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Address)\>

Get unused address/account of the user.

#### Parameters

| Name | Type |
| :------ | :------ |
| `change?` | `boolean` |
| `numAddressPerCall?` | `number` |

#### Returns

`Promise`<[`Address`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Address)\>

#### Inherited from

[Wallet](../wiki/@liquality.bitcoin.%3Cinternal%3E.Wallet).[getUnusedAddress](../wiki/@liquality.bitcoin.%3Cinternal%3E.Wallet#getunusedaddress)

#### Defined in

client/dist/lib/Wallet.d.ts:11

___

### getUsedAddresses

▸ `Abstract` **getUsedAddresses**(`numAddressPerCall?`): `Promise`<[`Address`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Address)[]\>

Get used addresses/accounts of the user.

#### Parameters

| Name | Type |
| :------ | :------ |
| `numAddressPerCall?` | `number` |

#### Returns

`Promise`<[`Address`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Address)[]\>

#### Inherited from

[Wallet](../wiki/@liquality.bitcoin.%3Cinternal%3E.Wallet).[getUsedAddresses](../wiki/@liquality.bitcoin.%3Cinternal%3E.Wallet#getusedaddresses)

#### Defined in

client/dist/lib/Wallet.d.ts:12

___

### getWalletAddress

▸ **getWalletAddress**(`address`): `Promise`<[`Address`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Address)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `address` | `string` |

#### Returns

`Promise`<[`Address`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Address)\>

#### Defined in

[bitcoin/lib/wallet/IBitcoinWallet.ts:12](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/wallet/IBitcoinWallet.ts#L12)

___

### isWalletAvailable

▸ `Abstract` **isWalletAvailable**(): `Promise`<`boolean`\>

Retrieve the availability status of the wallet

#### Returns

`Promise`<`boolean`\>

#### Inherited from

[Wallet](../wiki/@liquality.bitcoin.%3Cinternal%3E.Wallet).[isWalletAvailable](../wiki/@liquality.bitcoin.%3Cinternal%3E.Wallet#iswalletavailable)

#### Defined in

client/dist/lib/Wallet.d.ts:21

___

### sendBatchTransaction

▸ `Abstract` **sendBatchTransaction**(`txRequests`): `Promise`<[`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<`any`\>[]\>

Create, sign & broad a transaction with multiple outputs.

#### Parameters

| Name | Type |
| :------ | :------ |
| `txRequests` | [`TransactionRequest`](../wiki/@liquality.bitcoin.%3Cinternal%3E#transactionrequest)[] |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<`any`\>[]\>

#### Inherited from

[Wallet](../wiki/@liquality.bitcoin.%3Cinternal%3E.Wallet).[sendBatchTransaction](../wiki/@liquality.bitcoin.%3Cinternal%3E.Wallet#sendbatchtransaction)

#### Defined in

client/dist/lib/Wallet.d.ts:16

___

### sendSweepTransaction

▸ `Abstract` **sendSweepTransaction**(`address`, `asset`, `fee?`): `Promise`<[`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<`any`\>\>

Create, sign & broadcast a sweep transaction.

#### Parameters

| Name | Type |
| :------ | :------ |
| `address` | [`AddressType`](../wiki/@liquality.bitcoin.%3Cinternal%3E#addresstype) |
| `asset` | [`Asset`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Asset) |
| `fee?` | [`FeeType`](../wiki/@liquality.bitcoin.%3Cinternal%3E#feetype) |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<`any`\>\>

#### Inherited from

[Wallet](../wiki/@liquality.bitcoin.%3Cinternal%3E.Wallet).[sendSweepTransaction](../wiki/@liquality.bitcoin.%3Cinternal%3E.Wallet#sendsweeptransaction)

#### Defined in

client/dist/lib/Wallet.d.ts:17

___

### sendTransaction

▸ **sendTransaction**(`txRequest`): `Promise`<[`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<`any`\>\>

Create, sign & broadcast a transaction.

#### Parameters

| Name | Type |
| :------ | :------ |
| `txRequest` | [`TransactionRequest`](../wiki/@liquality.bitcoin.%3Cinternal%3E#transactionrequest) |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<`any`\>\>

#### Overrides

[Wallet](../wiki/@liquality.bitcoin.%3Cinternal%3E.Wallet).[sendTransaction](../wiki/@liquality.bitcoin.%3Cinternal%3E.Wallet#sendtransaction)

#### Defined in

[bitcoin/lib/wallet/IBitcoinWallet.ts:8](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/wallet/IBitcoinWallet.ts#L8)

___

### setChainProvider

▸ **setChainProvider**(`chainProvider`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `chainProvider` | [`Chain`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Chain)<`T`, [`Network`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Network)\> |

#### Returns

`void`

#### Inherited from

[Wallet](../wiki/@liquality.bitcoin.%3Cinternal%3E.Wallet).[setChainProvider](../wiki/@liquality.bitcoin.%3Cinternal%3E.Wallet#setchainprovider)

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
| `from` | [`AddressType`](../wiki/@liquality.bitcoin.%3Cinternal%3E#addresstype) |

#### Returns

`Promise`<`string`\>

#### Inherited from

[Wallet](../wiki/@liquality.bitcoin.%3Cinternal%3E.Wallet).[signMessage](../wiki/@liquality.bitcoin.%3Cinternal%3E.Wallet#signmessage)

#### Defined in

client/dist/lib/Wallet.d.ts:14

___

### signPSBT

▸ **signPSBT**(`data`, `inputs`): `Promise`<`string`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `string` |
| `inputs` | [`PsbtInputTarget`](../wiki/@liquality.bitcoin.BitcoinTypes.PsbtInputTarget)[] |

#### Returns

`Promise`<`string`\>

#### Defined in

[bitcoin/lib/wallet/IBitcoinWallet.ts:14](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/wallet/IBitcoinWallet.ts#L14)

___

### updateTransactionFee

▸ **updateTransactionFee**(`tx`, `newFee`): `Promise`<[`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<`any`\>\>

Update the fee of a transaction.

#### Parameters

| Name | Type |
| :------ | :------ |
| `tx` | `string` \| [`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<`any`\> |
| `newFee` | [`FeeType`](../wiki/@liquality.bitcoin.%3Cinternal%3E#feetype) |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<`any`\>\>

#### Overrides

[Wallet](../wiki/@liquality.bitcoin.%3Cinternal%3E.Wallet).[updateTransactionFee](../wiki/@liquality.bitcoin.%3Cinternal%3E.Wallet#updatetransactionfee)

#### Defined in

[bitcoin/lib/wallet/IBitcoinWallet.ts:10](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/wallet/IBitcoinWallet.ts#L10)
