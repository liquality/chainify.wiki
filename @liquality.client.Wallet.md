# Class: Wallet<T, S\>

[@liquality/client](../wiki/@liquality.client).Wallet

## Type parameters

| Name |
| :------ |
| `T` |
| `S` |

## Implements

- [`WalletProvider`](../wiki/@liquality.client.%3Cinternal%3E.WalletProvider)

## Table of contents

### Constructors

- [constructor](../wiki/@liquality.client.Wallet#constructor)

### Properties

- [chainProvider](../wiki/@liquality.client.Wallet#chainprovider)

### Methods

- [canUpdateFee](../wiki/@liquality.client.Wallet#canupdatefee)
- [exportPrivateKey](../wiki/@liquality.client.Wallet#exportprivatekey)
- [getAddress](../wiki/@liquality.client.Wallet#getaddress)
- [getAddresses](../wiki/@liquality.client.Wallet#getaddresses)
- [getBalance](../wiki/@liquality.client.Wallet#getbalance)
- [getChainProvider](../wiki/@liquality.client.Wallet#getchainprovider)
- [getConnectedNetwork](../wiki/@liquality.client.Wallet#getconnectednetwork)
- [getSigner](../wiki/@liquality.client.Wallet#getsigner)
- [getUnusedAddress](../wiki/@liquality.client.Wallet#getunusedaddress)
- [getUsedAddresses](../wiki/@liquality.client.Wallet#getusedaddresses)
- [isWalletAvailable](../wiki/@liquality.client.Wallet#iswalletavailable)
- [sendBatchTransaction](../wiki/@liquality.client.Wallet#sendbatchtransaction)
- [sendSweepTransaction](../wiki/@liquality.client.Wallet#sendsweeptransaction)
- [sendTransaction](../wiki/@liquality.client.Wallet#sendtransaction)
- [setChainProvider](../wiki/@liquality.client.Wallet#setchainprovider)
- [signMessage](../wiki/@liquality.client.Wallet#signmessage)
- [updateTransactionFee](../wiki/@liquality.client.Wallet#updatetransactionfee)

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
| `chainProvider?` | [`Chain`](../wiki/@liquality.client.Chain)<`T`, [`Network`](../wiki/@liquality.client.%3Cinternal%3E.Network)\> |

#### Defined in

[client/lib/Wallet.ts:17](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/client/lib/Wallet.ts#L17)

## Properties

### chainProvider

• `Protected` **chainProvider**: [`Chain`](../wiki/@liquality.client.Chain)<`T`, [`Network`](../wiki/@liquality.client.%3Cinternal%3E.Network)\>

#### Defined in

[client/lib/Wallet.ts:15](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/client/lib/Wallet.ts#L15)

## Methods

### canUpdateFee

▸ `Abstract` **canUpdateFee**(): `boolean`

#### Returns

`boolean`

#### Implementation of

WalletProvider.canUpdateFee

#### Defined in

[client/lib/Wallet.ts:57](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/client/lib/Wallet.ts#L57)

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

[WalletProvider](../wiki/@liquality.client.%3Cinternal%3E.WalletProvider).[exportPrivateKey](../wiki/@liquality.client.%3Cinternal%3E.WalletProvider#exportprivatekey)

#### Defined in

[client/lib/Wallet.ts:53](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/client/lib/Wallet.ts#L53)

___

### getAddress

▸ `Abstract` **getAddress**(): `Promise`<[`AddressType`](../wiki/@liquality.client.%3Cinternal%3E#addresstype)\>

#### Returns

`Promise`<[`AddressType`](../wiki/@liquality.client.%3Cinternal%3E#addresstype)\>

#### Defined in

[client/lib/Wallet.ts:33](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/client/lib/Wallet.ts#L33)

___

### getAddresses

▸ `Abstract` **getAddresses**(`start?`, `numAddresses?`, `change?`): `Promise`<[`Address`](../wiki/@liquality.client.%3Cinternal%3E.Address)[]\>

Get addresses/accounts of the user.

#### Parameters

| Name | Type |
| :------ | :------ |
| `start?` | `number` |
| `numAddresses?` | `number` |
| `change?` | `boolean` |

#### Returns

`Promise`<[`Address`](../wiki/@liquality.client.%3Cinternal%3E.Address)[]\>

#### Implementation of

[WalletProvider](../wiki/@liquality.client.%3Cinternal%3E.WalletProvider).[getAddresses](../wiki/@liquality.client.%3Cinternal%3E.WalletProvider#getaddresses)

#### Defined in

[client/lib/Wallet.ts:39](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/client/lib/Wallet.ts#L39)

___

### getBalance

▸ `Abstract` **getBalance**(`assets`): `Promise`<`BigNumber`[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `assets` | [`Asset`](../wiki/@liquality.client.%3Cinternal%3E.Asset)[] |

#### Returns

`Promise`<`BigNumber`[]\>

#### Defined in

[client/lib/Wallet.ts:51](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/client/lib/Wallet.ts#L51)

___

### getChainProvider

▸ **getChainProvider**(): [`Chain`](../wiki/@liquality.client.Chain)<`T`, [`Network`](../wiki/@liquality.client.%3Cinternal%3E.Network)\>

#### Returns

[`Chain`](../wiki/@liquality.client.Chain)<`T`, [`Network`](../wiki/@liquality.client.%3Cinternal%3E.Network)\>

#### Defined in

[client/lib/Wallet.ts:25](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/client/lib/Wallet.ts#L25)

___

### getConnectedNetwork

▸ `Abstract` **getConnectedNetwork**(): `Promise`<[`Network`](../wiki/@liquality.client.%3Cinternal%3E.Network)\>

Retrieve the network connected to by the wallet

#### Returns

`Promise`<[`Network`](../wiki/@liquality.client.%3Cinternal%3E.Network)\>

#### Implementation of

[WalletProvider](../wiki/@liquality.client.%3Cinternal%3E.WalletProvider).[getConnectedNetwork](../wiki/@liquality.client.%3Cinternal%3E.WalletProvider#getconnectednetwork)

#### Defined in

[client/lib/Wallet.ts:29](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/client/lib/Wallet.ts#L29)

___

### getSigner

▸ `Abstract` **getSigner**(): `S`

#### Returns

`S`

#### Defined in

[client/lib/Wallet.ts:31](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/client/lib/Wallet.ts#L31)

___

### getUnusedAddress

▸ `Abstract` **getUnusedAddress**(`change?`, `numAddressPerCall?`): `Promise`<[`Address`](../wiki/@liquality.client.%3Cinternal%3E.Address)\>

Get unused address/account of the user.

#### Parameters

| Name | Type |
| :------ | :------ |
| `change?` | `boolean` |
| `numAddressPerCall?` | `number` |

#### Returns

`Promise`<[`Address`](../wiki/@liquality.client.%3Cinternal%3E.Address)\>

#### Implementation of

[WalletProvider](../wiki/@liquality.client.%3Cinternal%3E.WalletProvider).[getUnusedAddress](../wiki/@liquality.client.%3Cinternal%3E.WalletProvider#getunusedaddress)

#### Defined in

[client/lib/Wallet.ts:35](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/client/lib/Wallet.ts#L35)

___

### getUsedAddresses

▸ `Abstract` **getUsedAddresses**(`numAddressPerCall?`): `Promise`<[`Address`](../wiki/@liquality.client.%3Cinternal%3E.Address)[]\>

Get used addresses/accounts of the user.

#### Parameters

| Name | Type |
| :------ | :------ |
| `numAddressPerCall?` | `number` |

#### Returns

`Promise`<[`Address`](../wiki/@liquality.client.%3Cinternal%3E.Address)[]\>

#### Implementation of

[WalletProvider](../wiki/@liquality.client.%3Cinternal%3E.WalletProvider).[getUsedAddresses](../wiki/@liquality.client.%3Cinternal%3E.WalletProvider#getusedaddresses)

#### Defined in

[client/lib/Wallet.ts:37](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/client/lib/Wallet.ts#L37)

___

### isWalletAvailable

▸ `Abstract` **isWalletAvailable**(): `Promise`<`boolean`\>

Retrieve the availability status of the wallet

#### Returns

`Promise`<`boolean`\>

#### Implementation of

[WalletProvider](../wiki/@liquality.client.%3Cinternal%3E.WalletProvider).[isWalletAvailable](../wiki/@liquality.client.%3Cinternal%3E.WalletProvider#iswalletavailable)

#### Defined in

[client/lib/Wallet.ts:55](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/client/lib/Wallet.ts#L55)

___

### sendBatchTransaction

▸ `Abstract` **sendBatchTransaction**(`txRequests`): `Promise`<[`Transaction`](../wiki/@liquality.client.%3Cinternal%3E.Transaction)<`any`\>[]\>

Create, sign & broad a transaction with multiple outputs.

#### Parameters

| Name | Type |
| :------ | :------ |
| `txRequests` | [`TransactionRequest`](../wiki/@liquality.client.%3Cinternal%3E#transactionrequest)[] |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.client.%3Cinternal%3E.Transaction)<`any`\>[]\>

#### Implementation of

[WalletProvider](../wiki/@liquality.client.%3Cinternal%3E.WalletProvider).[sendBatchTransaction](../wiki/@liquality.client.%3Cinternal%3E.WalletProvider#sendbatchtransaction)

#### Defined in

[client/lib/Wallet.ts:45](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/client/lib/Wallet.ts#L45)

___

### sendSweepTransaction

▸ `Abstract` **sendSweepTransaction**(`address`, `asset`, `fee?`): `Promise`<[`Transaction`](../wiki/@liquality.client.%3Cinternal%3E.Transaction)<`any`\>\>

Create, sign & broadcast a sweep transaction.

#### Parameters

| Name | Type |
| :------ | :------ |
| `address` | [`AddressType`](../wiki/@liquality.client.%3Cinternal%3E#addresstype) |
| `asset` | [`Asset`](../wiki/@liquality.client.%3Cinternal%3E.Asset) |
| `fee?` | [`FeeType`](../wiki/@liquality.client.%3Cinternal%3E#feetype) |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.client.%3Cinternal%3E.Transaction)<`any`\>\>

#### Implementation of

[WalletProvider](../wiki/@liquality.client.%3Cinternal%3E.WalletProvider).[sendSweepTransaction](../wiki/@liquality.client.%3Cinternal%3E.WalletProvider#sendsweeptransaction)

#### Defined in

[client/lib/Wallet.ts:47](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/client/lib/Wallet.ts#L47)

___

### sendTransaction

▸ `Abstract` **sendTransaction**(`txRequest`): `Promise`<[`Transaction`](../wiki/@liquality.client.%3Cinternal%3E.Transaction)<`any`\>\>

Create, sign & broadcast a transaction.

#### Parameters

| Name | Type |
| :------ | :------ |
| `txRequest` | [`TransactionRequest`](../wiki/@liquality.client.%3Cinternal%3E#transactionrequest) |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.client.%3Cinternal%3E.Transaction)<`any`\>\>

#### Implementation of

[WalletProvider](../wiki/@liquality.client.%3Cinternal%3E.WalletProvider).[sendTransaction](../wiki/@liquality.client.%3Cinternal%3E.WalletProvider#sendtransaction)

#### Defined in

[client/lib/Wallet.ts:43](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/client/lib/Wallet.ts#L43)

___

### setChainProvider

▸ **setChainProvider**(`chainProvider`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `chainProvider` | [`Chain`](../wiki/@liquality.client.Chain)<`T`, [`Network`](../wiki/@liquality.client.%3Cinternal%3E.Network)\> |

#### Returns

`void`

#### Defined in

[client/lib/Wallet.ts:21](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/client/lib/Wallet.ts#L21)

___

### signMessage

▸ `Abstract` **signMessage**(`message`, `from`): `Promise`<`string`\>

Sign a message.

#### Parameters

| Name | Type |
| :------ | :------ |
| `message` | `string` |
| `from` | [`AddressType`](../wiki/@liquality.client.%3Cinternal%3E#addresstype) |

#### Returns

`Promise`<`string`\>

#### Implementation of

[WalletProvider](../wiki/@liquality.client.%3Cinternal%3E.WalletProvider).[signMessage](../wiki/@liquality.client.%3Cinternal%3E.WalletProvider#signmessage)

#### Defined in

[client/lib/Wallet.ts:41](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/client/lib/Wallet.ts#L41)

___

### updateTransactionFee

▸ `Abstract` **updateTransactionFee**(`tx`, `newFee`): `Promise`<[`Transaction`](../wiki/@liquality.client.%3Cinternal%3E.Transaction)<`any`\>\>

Update the fee of a transaction.

#### Parameters

| Name | Type |
| :------ | :------ |
| `tx` | `string` \| [`Transaction`](../wiki/@liquality.client.%3Cinternal%3E.Transaction)<`any`\> |
| `newFee` | [`FeeType`](../wiki/@liquality.client.%3Cinternal%3E#feetype) |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.client.%3Cinternal%3E.Transaction)<`any`\>\>

#### Implementation of

[WalletProvider](../wiki/@liquality.client.%3Cinternal%3E.WalletProvider).[updateTransactionFee](../wiki/@liquality.client.%3Cinternal%3E.WalletProvider#updatetransactionfee)

#### Defined in

[client/lib/Wallet.ts:49](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/client/lib/Wallet.ts#L49)
