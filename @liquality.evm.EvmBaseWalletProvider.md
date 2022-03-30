# Class: EvmBaseWalletProvider<Provider, S\>

[@liquality/evm](../wiki/@liquality.evm).EvmBaseWalletProvider

## Type parameters

| Name | Type |
| :------ | :------ |
| `Provider` | `Provider` |
| `S` | extends `Signer` = `Signer` |

## Hierarchy

- [`Wallet`](../wiki/@liquality.evm.%3Cinternal%3E.Wallet)<`Provider`, `S`\>

  ↳ **`EvmBaseWalletProvider`**

  ↳↳ [`EvmWalletProvider`](../wiki/@liquality.evm.EvmWalletProvider)

## Table of contents

### Constructors

- [constructor](../wiki/@liquality.evm.EvmBaseWalletProvider#constructor)

### Properties

- [chainProvider](../wiki/@liquality.evm.EvmBaseWalletProvider#chainprovider)
- [signer](../wiki/@liquality.evm.EvmBaseWalletProvider#signer)

### Methods

- [canUpdateFee](../wiki/@liquality.evm.EvmBaseWalletProvider#canupdatefee)
- [exportPrivateKey](../wiki/@liquality.evm.EvmBaseWalletProvider#exportprivatekey)
- [getAddress](../wiki/@liquality.evm.EvmBaseWalletProvider#getaddress)
- [getAddresses](../wiki/@liquality.evm.EvmBaseWalletProvider#getaddresses)
- [getBalance](../wiki/@liquality.evm.EvmBaseWalletProvider#getbalance)
- [getChainProvider](../wiki/@liquality.evm.EvmBaseWalletProvider#getchainprovider)
- [getConnectedNetwork](../wiki/@liquality.evm.EvmBaseWalletProvider#getconnectednetwork)
- [getSigner](../wiki/@liquality.evm.EvmBaseWalletProvider#getsigner)
- [getUnusedAddress](../wiki/@liquality.evm.EvmBaseWalletProvider#getunusedaddress)
- [getUsedAddresses](../wiki/@liquality.evm.EvmBaseWalletProvider#getusedaddresses)
- [isWalletAvailable](../wiki/@liquality.evm.EvmBaseWalletProvider#iswalletavailable)
- [sendBatchTransaction](../wiki/@liquality.evm.EvmBaseWalletProvider#sendbatchtransaction)
- [sendSweepTransaction](../wiki/@liquality.evm.EvmBaseWalletProvider#sendsweeptransaction)
- [sendTransaction](../wiki/@liquality.evm.EvmBaseWalletProvider#sendtransaction)
- [setChainProvider](../wiki/@liquality.evm.EvmBaseWalletProvider#setchainprovider)
- [setSigner](../wiki/@liquality.evm.EvmBaseWalletProvider#setsigner)
- [signMessage](../wiki/@liquality.evm.EvmBaseWalletProvider#signmessage)
- [updateTransactionFee](../wiki/@liquality.evm.EvmBaseWalletProvider#updatetransactionfee)

## Constructors

### constructor

• **new EvmBaseWalletProvider**<`Provider`, `S`\>(`chainProvider?`)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `Provider` | `Provider` |
| `S` | extends `Signer`<`S`\> = `Signer` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `chainProvider?` | [`Chain`](../wiki/@liquality.evm.%3Cinternal%3E.Chain)<`Provider`, [`Network`](../wiki/@liquality.evm.%3Cinternal%3E.Network)\> |

#### Overrides

[Wallet](../wiki/@liquality.evm.%3Cinternal%3E.Wallet).[constructor](../wiki/@liquality.evm.%3Cinternal%3E.Wallet#constructor)

#### Defined in

[evm/lib/wallet/EvmBaseWalletProvider.ts:13](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/evm/lib/wallet/EvmBaseWalletProvider.ts#L13)

## Properties

### chainProvider

• `Protected` **chainProvider**: [`Chain`](../wiki/@liquality.evm.%3Cinternal%3E.Chain)<`Provider`, [`Network`](../wiki/@liquality.evm.%3Cinternal%3E.Network)\>

#### Inherited from

[Wallet](../wiki/@liquality.evm.%3Cinternal%3E.Wallet).[chainProvider](../wiki/@liquality.evm.%3Cinternal%3E.Wallet#chainprovider)

#### Defined in

client/dist/lib/Wallet.d.ts:4

___

### signer

• `Protected` **signer**: `S`

#### Defined in

[evm/lib/wallet/EvmBaseWalletProvider.ts:11](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/evm/lib/wallet/EvmBaseWalletProvider.ts#L11)

## Methods

### canUpdateFee

▸ `Abstract` **canUpdateFee**(): `boolean`

#### Returns

`boolean`

#### Inherited from

[Wallet](../wiki/@liquality.evm.%3Cinternal%3E.Wallet).[canUpdateFee](../wiki/@liquality.evm.%3Cinternal%3E.Wallet#canupdatefee)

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

[Wallet](../wiki/@liquality.evm.%3Cinternal%3E.Wallet).[exportPrivateKey](../wiki/@liquality.evm.%3Cinternal%3E.Wallet#exportprivatekey)

#### Defined in

client/dist/lib/Wallet.d.ts:20

___

### getAddress

▸ `Abstract` **getAddress**(): `Promise`<[`AddressType`](../wiki/@liquality.evm.%3Cinternal%3E#addresstype)\>

#### Returns

`Promise`<[`AddressType`](../wiki/@liquality.evm.%3Cinternal%3E#addresstype)\>

#### Inherited from

[Wallet](../wiki/@liquality.evm.%3Cinternal%3E.Wallet).[getAddress](../wiki/@liquality.evm.%3Cinternal%3E.Wallet#getaddress)

#### Defined in

client/dist/lib/Wallet.d.ts:10

___

### getAddresses

▸ `Abstract` **getAddresses**(`start?`, `numAddresses?`, `change?`): `Promise`<[`Address`](../wiki/@liquality.evm.%3Cinternal%3E.Address)[]\>

Get addresses/accounts of the user.

#### Parameters

| Name | Type |
| :------ | :------ |
| `start?` | `number` |
| `numAddresses?` | `number` |
| `change?` | `boolean` |

#### Returns

`Promise`<[`Address`](../wiki/@liquality.evm.%3Cinternal%3E.Address)[]\>

#### Inherited from

[Wallet](../wiki/@liquality.evm.%3Cinternal%3E.Wallet).[getAddresses](../wiki/@liquality.evm.%3Cinternal%3E.Wallet#getaddresses)

#### Defined in

client/dist/lib/Wallet.d.ts:13

___

### getBalance

▸ **getBalance**(`assets`): `Promise`<`BigNumber`[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `assets` | [`Asset`](../wiki/@liquality.evm.%3Cinternal%3E.Asset)[] |

#### Returns

`Promise`<`BigNumber`[]\>

#### Overrides

[Wallet](../wiki/@liquality.evm.%3Cinternal%3E.Wallet).[getBalance](../wiki/@liquality.evm.%3Cinternal%3E.Wallet#getbalance)

#### Defined in

[evm/lib/wallet/EvmBaseWalletProvider.ts:109](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/evm/lib/wallet/EvmBaseWalletProvider.ts#L109)

___

### getChainProvider

▸ **getChainProvider**(): [`Chain`](../wiki/@liquality.evm.%3Cinternal%3E.Chain)<`Provider`, [`Network`](../wiki/@liquality.evm.%3Cinternal%3E.Network)\>

#### Returns

[`Chain`](../wiki/@liquality.evm.%3Cinternal%3E.Chain)<`Provider`, [`Network`](../wiki/@liquality.evm.%3Cinternal%3E.Network)\>

#### Inherited from

[Wallet](../wiki/@liquality.evm.%3Cinternal%3E.Wallet).[getChainProvider](../wiki/@liquality.evm.%3Cinternal%3E.Wallet#getchainprovider)

#### Defined in

client/dist/lib/Wallet.d.ts:7

___

### getConnectedNetwork

▸ **getConnectedNetwork**(): `Promise`<[`Network`](../wiki/@liquality.evm.%3Cinternal%3E.Network)\>

Retrieve the network connected to by the wallet

#### Returns

`Promise`<[`Network`](../wiki/@liquality.evm.%3Cinternal%3E.Network)\>

#### Overrides

[Wallet](../wiki/@liquality.evm.%3Cinternal%3E.Wallet).[getConnectedNetwork](../wiki/@liquality.evm.%3Cinternal%3E.Wallet#getconnectednetwork)

#### Defined in

[evm/lib/wallet/EvmBaseWalletProvider.ts:114](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/evm/lib/wallet/EvmBaseWalletProvider.ts#L114)

___

### getSigner

▸ **getSigner**(): `S`

#### Returns

`S`

#### Overrides

[Wallet](../wiki/@liquality.evm.%3Cinternal%3E.Wallet).[getSigner](../wiki/@liquality.evm.%3Cinternal%3E.Wallet#getsigner)

#### Defined in

[evm/lib/wallet/EvmBaseWalletProvider.ts:17](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/evm/lib/wallet/EvmBaseWalletProvider.ts#L17)

___

### getUnusedAddress

▸ `Abstract` **getUnusedAddress**(`change?`, `numAddressPerCall?`): `Promise`<[`Address`](../wiki/@liquality.evm.%3Cinternal%3E.Address)\>

Get unused address/account of the user.

#### Parameters

| Name | Type |
| :------ | :------ |
| `change?` | `boolean` |
| `numAddressPerCall?` | `number` |

#### Returns

`Promise`<[`Address`](../wiki/@liquality.evm.%3Cinternal%3E.Address)\>

#### Inherited from

[Wallet](../wiki/@liquality.evm.%3Cinternal%3E.Wallet).[getUnusedAddress](../wiki/@liquality.evm.%3Cinternal%3E.Wallet#getunusedaddress)

#### Defined in

client/dist/lib/Wallet.d.ts:11

___

### getUsedAddresses

▸ `Abstract` **getUsedAddresses**(`numAddressPerCall?`): `Promise`<[`Address`](../wiki/@liquality.evm.%3Cinternal%3E.Address)[]\>

Get used addresses/accounts of the user.

#### Parameters

| Name | Type |
| :------ | :------ |
| `numAddressPerCall?` | `number` |

#### Returns

`Promise`<[`Address`](../wiki/@liquality.evm.%3Cinternal%3E.Address)[]\>

#### Inherited from

[Wallet](../wiki/@liquality.evm.%3Cinternal%3E.Wallet).[getUsedAddresses](../wiki/@liquality.evm.%3Cinternal%3E.Wallet#getusedaddresses)

#### Defined in

client/dist/lib/Wallet.d.ts:12

___

### isWalletAvailable

▸ `Abstract` **isWalletAvailable**(): `Promise`<`boolean`\>

Retrieve the availability status of the wallet

#### Returns

`Promise`<`boolean`\>

#### Inherited from

[Wallet](../wiki/@liquality.evm.%3Cinternal%3E.Wallet).[isWalletAvailable](../wiki/@liquality.evm.%3Cinternal%3E.Wallet#iswalletavailable)

#### Defined in

client/dist/lib/Wallet.d.ts:21

___

### sendBatchTransaction

▸ **sendBatchTransaction**(`txRequests`): `Promise`<[`Transaction`](../wiki/@liquality.evm.%3Cinternal%3E.Transaction)<`TransactionResponse`\>[]\>

Create, sign & broad a transaction with multiple outputs.

#### Parameters

| Name | Type |
| :------ | :------ |
| `txRequests` | [`EthereumTransactionRequest`](../wiki/@liquality.evm.EvmTypes#ethereumtransactionrequest)[] |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.evm.%3Cinternal%3E.Transaction)<`TransactionResponse`\>[]\>

#### Overrides

[Wallet](../wiki/@liquality.evm.%3Cinternal%3E.Wallet).[sendBatchTransaction](../wiki/@liquality.evm.%3Cinternal%3E.Wallet#sendbatchtransaction)

#### Defined in

[evm/lib/wallet/EvmBaseWalletProvider.ts:54](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/evm/lib/wallet/EvmBaseWalletProvider.ts#L54)

___

### sendSweepTransaction

▸ **sendSweepTransaction**(`address`, `asset`, `fee?`): `Promise`<[`Transaction`](../wiki/@liquality.evm.%3Cinternal%3E.Transaction)<`any`\>\>

Create, sign & broadcast a sweep transaction.

#### Parameters

| Name | Type |
| :------ | :------ |
| `address` | [`AddressType`](../wiki/@liquality.evm.%3Cinternal%3E#addresstype) |
| `asset` | [`Asset`](../wiki/@liquality.evm.%3Cinternal%3E.Asset) |
| `fee?` | [`FeeType`](../wiki/@liquality.evm.%3Cinternal%3E#feetype) |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.evm.%3Cinternal%3E.Transaction)<`any`\>\>

#### Overrides

[Wallet](../wiki/@liquality.evm.%3Cinternal%3E.Wallet).[sendSweepTransaction](../wiki/@liquality.evm.%3Cinternal%3E.Wallet#sendsweeptransaction)

#### Defined in

[evm/lib/wallet/EvmBaseWalletProvider.ts:63](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/evm/lib/wallet/EvmBaseWalletProvider.ts#L63)

___

### sendTransaction

▸ **sendTransaction**(`txRequest`): `Promise`<[`Transaction`](../wiki/@liquality.evm.%3Cinternal%3E.Transaction)<`TransactionResponse`\>\>

Create, sign & broadcast a transaction.

#### Parameters

| Name | Type |
| :------ | :------ |
| `txRequest` | [`EthereumTransactionRequest`](../wiki/@liquality.evm.EvmTypes#ethereumtransactionrequest) |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.evm.%3Cinternal%3E.Transaction)<`TransactionResponse`\>\>

#### Overrides

[Wallet](../wiki/@liquality.evm.%3Cinternal%3E.Wallet).[sendTransaction](../wiki/@liquality.evm.%3Cinternal%3E.Wallet#sendtransaction)

#### Defined in

[evm/lib/wallet/EvmBaseWalletProvider.ts:30](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/evm/lib/wallet/EvmBaseWalletProvider.ts#L30)

___

### setChainProvider

▸ **setChainProvider**(`chainProvider`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `chainProvider` | [`Chain`](../wiki/@liquality.evm.%3Cinternal%3E.Chain)<`Provider`, [`Network`](../wiki/@liquality.evm.%3Cinternal%3E.Network)\> |

#### Returns

`void`

#### Inherited from

[Wallet](../wiki/@liquality.evm.%3Cinternal%3E.Wallet).[setChainProvider](../wiki/@liquality.evm.%3Cinternal%3E.Wallet#setchainprovider)

#### Defined in

client/dist/lib/Wallet.d.ts:6

___

### setSigner

▸ **setSigner**(`signer`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `signer` | `S` |

#### Returns

`void`

#### Defined in

[evm/lib/wallet/EvmBaseWalletProvider.ts:21](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/evm/lib/wallet/EvmBaseWalletProvider.ts#L21)

___

### signMessage

▸ **signMessage**(`message`, `_from`): `Promise`<`string`\>

Sign a message.

#### Parameters

| Name | Type |
| :------ | :------ |
| `message` | `string` |
| `_from` | [`AddressType`](../wiki/@liquality.evm.%3Cinternal%3E#addresstype) |

#### Returns

`Promise`<`string`\>

#### Overrides

[Wallet](../wiki/@liquality.evm.%3Cinternal%3E.Wallet).[signMessage](../wiki/@liquality.evm.%3Cinternal%3E.Wallet#signmessage)

#### Defined in

[evm/lib/wallet/EvmBaseWalletProvider.ts:25](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/evm/lib/wallet/EvmBaseWalletProvider.ts#L25)

___

### updateTransactionFee

▸ **updateTransactionFee**(`tx`, `newFee`): `Promise`<[`Transaction`](../wiki/@liquality.evm.%3Cinternal%3E.Transaction)<`TransactionResponse`\>\>

Update the fee of a transaction.

#### Parameters

| Name | Type |
| :------ | :------ |
| `tx` | `string` \| [`Transaction`](../wiki/@liquality.evm.%3Cinternal%3E.Transaction)<`TransactionResponse`\> |
| `newFee` | [`FeeType`](../wiki/@liquality.evm.%3Cinternal%3E#feetype) |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.evm.%3Cinternal%3E.Transaction)<`TransactionResponse`\>\>

#### Overrides

[Wallet](../wiki/@liquality.evm.%3Cinternal%3E.Wallet).[updateTransactionFee](../wiki/@liquality.evm.%3Cinternal%3E.Wallet#updatetransactionfee)

#### Defined in

[evm/lib/wallet/EvmBaseWalletProvider.ts:69](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/evm/lib/wallet/EvmBaseWalletProvider.ts#L69)
