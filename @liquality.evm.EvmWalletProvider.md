# Class: EvmWalletProvider

[@liquality/evm](../wiki/@liquality.evm).EvmWalletProvider

## Hierarchy

- [`EvmBaseWalletProvider`](../wiki/@liquality.evm.EvmBaseWalletProvider)<`StaticJsonRpcProvider`, `EthersWallet`\>

  ↳ **`EvmWalletProvider`**

## Table of contents

### Constructors

- [constructor](../wiki/@liquality.evm.EvmWalletProvider#constructor)

### Properties

- [chainProvider](../wiki/@liquality.evm.EvmWalletProvider#chainprovider)
- [signer](../wiki/@liquality.evm.EvmWalletProvider#signer)

### Methods

- [canUpdateFee](../wiki/@liquality.evm.EvmWalletProvider#canupdatefee)
- [exportPrivateKey](../wiki/@liquality.evm.EvmWalletProvider#exportprivatekey)
- [getAddress](../wiki/@liquality.evm.EvmWalletProvider#getaddress)
- [getAddresses](../wiki/@liquality.evm.EvmWalletProvider#getaddresses)
- [getBalance](../wiki/@liquality.evm.EvmWalletProvider#getbalance)
- [getChainProvider](../wiki/@liquality.evm.EvmWalletProvider#getchainprovider)
- [getConnectedNetwork](../wiki/@liquality.evm.EvmWalletProvider#getconnectednetwork)
- [getSigner](../wiki/@liquality.evm.EvmWalletProvider#getsigner)
- [getUnusedAddress](../wiki/@liquality.evm.EvmWalletProvider#getunusedaddress)
- [getUsedAddresses](../wiki/@liquality.evm.EvmWalletProvider#getusedaddresses)
- [isWalletAvailable](../wiki/@liquality.evm.EvmWalletProvider#iswalletavailable)
- [sendBatchTransaction](../wiki/@liquality.evm.EvmWalletProvider#sendbatchtransaction)
- [sendSweepTransaction](../wiki/@liquality.evm.EvmWalletProvider#sendsweeptransaction)
- [sendTransaction](../wiki/@liquality.evm.EvmWalletProvider#sendtransaction)
- [setChainProvider](../wiki/@liquality.evm.EvmWalletProvider#setchainprovider)
- [setSigner](../wiki/@liquality.evm.EvmWalletProvider#setsigner)
- [setWalletIndex](../wiki/@liquality.evm.EvmWalletProvider#setwalletindex)
- [signMessage](../wiki/@liquality.evm.EvmWalletProvider#signmessage)
- [updateTransactionFee](../wiki/@liquality.evm.EvmWalletProvider#updatetransactionfee)

## Constructors

### constructor

• **new EvmWalletProvider**(`walletOptions`, `chainProvider?`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `walletOptions` | [`WalletOptions`](../wiki/@liquality.evm.%3Cinternal%3E.WalletOptions) |
| `chainProvider?` | [`default`](../wiki/@liquality.evm.%3Cinternal%3E.default)<`StaticJsonRpcProvider`, [`Network`](../wiki/@liquality.evm.%3Cinternal%3E.Network)\> |

#### Overrides

[EvmBaseWalletProvider](../wiki/@liquality.evm.EvmBaseWalletProvider).[constructor](../wiki/@liquality.evm.EvmBaseWalletProvider#constructor)

#### Defined in

[evm/lib/wallet/EvmWalletProvider.ts:12](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/evm/lib/wallet/EvmWalletProvider.ts#L12)

## Properties

### chainProvider

• `Protected` **chainProvider**: [`default`](../wiki/@liquality.evm.%3Cinternal%3E.default)<`StaticJsonRpcProvider`, [`Network`](../wiki/@liquality.evm.%3Cinternal%3E.Network)\>

#### Inherited from

[EvmBaseWalletProvider](../wiki/@liquality.evm.EvmBaseWalletProvider).[chainProvider](../wiki/@liquality.evm.EvmBaseWalletProvider#chainprovider)

#### Defined in

client/dist/lib/Wallet.d.ts:4

___

### signer

• `Protected` **signer**: `Wallet`

#### Inherited from

[EvmBaseWalletProvider](../wiki/@liquality.evm.EvmBaseWalletProvider).[signer](../wiki/@liquality.evm.EvmBaseWalletProvider#signer)

#### Defined in

[evm/lib/wallet/EvmBaseWalletProvider.ts:11](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/evm/lib/wallet/EvmBaseWalletProvider.ts#L11)

## Methods

### canUpdateFee

▸ **canUpdateFee**(): `boolean`

#### Returns

`boolean`

#### Overrides

[EvmBaseWalletProvider](../wiki/@liquality.evm.EvmBaseWalletProvider).[canUpdateFee](../wiki/@liquality.evm.EvmBaseWalletProvider#canupdatefee)

#### Defined in

[evm/lib/wallet/EvmWalletProvider.ts:68](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/evm/lib/wallet/EvmWalletProvider.ts#L68)

___

### exportPrivateKey

▸ **exportPrivateKey**(): `Promise`<`string`\>

Exports the private key for the account
for BTC, https://en.bitcoin.it/wiki/Wallet_import_format
for ETH, the privateKey
for NEAR, the secretKey

#### Returns

`Promise`<`string`\>

#### Overrides

[EvmBaseWalletProvider](../wiki/@liquality.evm.EvmBaseWalletProvider).[exportPrivateKey](../wiki/@liquality.evm.EvmBaseWalletProvider#exportprivatekey)

#### Defined in

[evm/lib/wallet/EvmWalletProvider.ts:60](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/evm/lib/wallet/EvmWalletProvider.ts#L60)

___

### getAddress

▸ **getAddress**(): `Promise`<[`Address`](../wiki/@liquality.evm.%3Cinternal%3E.Address)\>

#### Returns

`Promise`<[`Address`](../wiki/@liquality.evm.%3Cinternal%3E.Address)\>

#### Overrides

[EvmBaseWalletProvider](../wiki/@liquality.evm.EvmBaseWalletProvider).[getAddress](../wiki/@liquality.evm.EvmBaseWalletProvider#getaddress)

#### Defined in

[evm/lib/wallet/EvmWalletProvider.ts:24](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/evm/lib/wallet/EvmWalletProvider.ts#L24)

___

### getAddresses

▸ **getAddresses**(`start?`, `numAddresses?`): `Promise`<[`Address`](../wiki/@liquality.evm.%3Cinternal%3E.Address)[]\>

Get addresses/accounts of the user.

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `start` | `number` | `0` |
| `numAddresses` | `number` | `1` |

#### Returns

`Promise`<[`Address`](../wiki/@liquality.evm.%3Cinternal%3E.Address)[]\>

#### Overrides

[EvmBaseWalletProvider](../wiki/@liquality.evm.EvmBaseWalletProvider).[getAddresses](../wiki/@liquality.evm.EvmBaseWalletProvider#getaddresses)

#### Defined in

[evm/lib/wallet/EvmWalletProvider.ts:45](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/evm/lib/wallet/EvmWalletProvider.ts#L45)

___

### getBalance

▸ **getBalance**(`assets`): `Promise`<`BigNumber`[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `assets` | [`Asset`](../wiki/@liquality.evm.%3Cinternal%3E.Asset)[] |

#### Returns

`Promise`<`BigNumber`[]\>

#### Inherited from

[EvmBaseWalletProvider](../wiki/@liquality.evm.EvmBaseWalletProvider).[getBalance](../wiki/@liquality.evm.EvmBaseWalletProvider#getbalance)

#### Defined in

[evm/lib/wallet/EvmBaseWalletProvider.ts:109](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/evm/lib/wallet/EvmBaseWalletProvider.ts#L109)

___

### getChainProvider

▸ **getChainProvider**(): [`default`](../wiki/@liquality.evm.%3Cinternal%3E.default)<`StaticJsonRpcProvider`, [`Network`](../wiki/@liquality.evm.%3Cinternal%3E.Network)\>

#### Returns

[`default`](../wiki/@liquality.evm.%3Cinternal%3E.default)<`StaticJsonRpcProvider`, [`Network`](../wiki/@liquality.evm.%3Cinternal%3E.Network)\>

#### Inherited from

[EvmBaseWalletProvider](../wiki/@liquality.evm.EvmBaseWalletProvider).[getChainProvider](../wiki/@liquality.evm.EvmBaseWalletProvider#getchainprovider)

#### Defined in

client/dist/lib/Wallet.d.ts:7

___

### getConnectedNetwork

▸ **getConnectedNetwork**(): `Promise`<[`Network`](../wiki/@liquality.evm.%3Cinternal%3E.Network)\>

Retrieve the network connected to by the wallet

#### Returns

`Promise`<[`Network`](../wiki/@liquality.evm.%3Cinternal%3E.Network)\>

#### Inherited from

[EvmBaseWalletProvider](../wiki/@liquality.evm.EvmBaseWalletProvider).[getConnectedNetwork](../wiki/@liquality.evm.EvmBaseWalletProvider#getconnectednetwork)

#### Defined in

[evm/lib/wallet/EvmBaseWalletProvider.ts:114](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/evm/lib/wallet/EvmBaseWalletProvider.ts#L114)

___

### getSigner

▸ **getSigner**(): `Wallet`

#### Returns

`Wallet`

#### Inherited from

[EvmBaseWalletProvider](../wiki/@liquality.evm.EvmBaseWalletProvider).[getSigner](../wiki/@liquality.evm.EvmBaseWalletProvider#getsigner)

#### Defined in

[evm/lib/wallet/EvmBaseWalletProvider.ts:17](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/evm/lib/wallet/EvmBaseWalletProvider.ts#L17)

___

### getUnusedAddress

▸ **getUnusedAddress**(): `Promise`<[`Address`](../wiki/@liquality.evm.%3Cinternal%3E.Address)\>

Get unused address/account of the user.

#### Returns

`Promise`<[`Address`](../wiki/@liquality.evm.%3Cinternal%3E.Address)\>

#### Overrides

[EvmBaseWalletProvider](../wiki/@liquality.evm.EvmBaseWalletProvider).[getUnusedAddress](../wiki/@liquality.evm.EvmBaseWalletProvider#getunusedaddress)

#### Defined in

[evm/lib/wallet/EvmWalletProvider.ts:37](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/evm/lib/wallet/EvmWalletProvider.ts#L37)

___

### getUsedAddresses

▸ **getUsedAddresses**(`numAddresses?`): `Promise`<[`Address`](../wiki/@liquality.evm.%3Cinternal%3E.Address)[]\>

Get used addresses/accounts of the user.

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `numAddresses` | `number` | `1` |

#### Returns

`Promise`<[`Address`](../wiki/@liquality.evm.%3Cinternal%3E.Address)[]\>

#### Overrides

[EvmBaseWalletProvider](../wiki/@liquality.evm.EvmBaseWalletProvider).[getUsedAddresses](../wiki/@liquality.evm.EvmBaseWalletProvider#getusedaddresses)

#### Defined in

[evm/lib/wallet/EvmWalletProvider.ts:41](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/evm/lib/wallet/EvmWalletProvider.ts#L41)

___

### isWalletAvailable

▸ **isWalletAvailable**(): `Promise`<`boolean`\>

Retrieve the availability status of the wallet

#### Returns

`Promise`<`boolean`\>

#### Overrides

[EvmBaseWalletProvider](../wiki/@liquality.evm.EvmBaseWalletProvider).[isWalletAvailable](../wiki/@liquality.evm.EvmBaseWalletProvider#iswalletavailable)

#### Defined in

[evm/lib/wallet/EvmWalletProvider.ts:64](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/evm/lib/wallet/EvmWalletProvider.ts#L64)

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

#### Inherited from

[EvmBaseWalletProvider](../wiki/@liquality.evm.EvmBaseWalletProvider).[sendBatchTransaction](../wiki/@liquality.evm.EvmBaseWalletProvider#sendbatchtransaction)

#### Defined in

[evm/lib/wallet/EvmBaseWalletProvider.ts:54](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/evm/lib/wallet/EvmBaseWalletProvider.ts#L54)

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

#### Inherited from

[EvmBaseWalletProvider](../wiki/@liquality.evm.EvmBaseWalletProvider).[sendSweepTransaction](../wiki/@liquality.evm.EvmBaseWalletProvider#sendsweeptransaction)

#### Defined in

[evm/lib/wallet/EvmBaseWalletProvider.ts:63](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/evm/lib/wallet/EvmBaseWalletProvider.ts#L63)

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

#### Inherited from

[EvmBaseWalletProvider](../wiki/@liquality.evm.EvmBaseWalletProvider).[sendTransaction](../wiki/@liquality.evm.EvmBaseWalletProvider#sendtransaction)

#### Defined in

[evm/lib/wallet/EvmBaseWalletProvider.ts:30](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/evm/lib/wallet/EvmBaseWalletProvider.ts#L30)

___

### setChainProvider

▸ **setChainProvider**(`chainProvider`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `chainProvider` | [`default`](../wiki/@liquality.evm.%3Cinternal%3E.default)<`StaticJsonRpcProvider`, [`Network`](../wiki/@liquality.evm.%3Cinternal%3E.Network)\> |

#### Returns

`void`

#### Inherited from

[EvmBaseWalletProvider](../wiki/@liquality.evm.EvmBaseWalletProvider).[setChainProvider](../wiki/@liquality.evm.EvmBaseWalletProvider#setchainprovider)

#### Defined in

client/dist/lib/Wallet.d.ts:6

___

### setSigner

▸ **setSigner**(`signer`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `signer` | `Wallet` |

#### Returns

`void`

#### Inherited from

[EvmBaseWalletProvider](../wiki/@liquality.evm.EvmBaseWalletProvider).[setSigner](../wiki/@liquality.evm.EvmBaseWalletProvider#setsigner)

#### Defined in

[evm/lib/wallet/EvmBaseWalletProvider.ts:21](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/evm/lib/wallet/EvmBaseWalletProvider.ts#L21)

___

### setWalletIndex

▸ **setWalletIndex**(`index`): `Promise`<[`AddressType`](../wiki/@liquality.evm.%3Cinternal%3E#addresstype)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `index` | `number` |

#### Returns

`Promise`<[`AddressType`](../wiki/@liquality.evm.%3Cinternal%3E#addresstype)\>

#### Defined in

[evm/lib/wallet/EvmWalletProvider.ts:32](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/evm/lib/wallet/EvmWalletProvider.ts#L32)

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

#### Inherited from

[EvmBaseWalletProvider](../wiki/@liquality.evm.EvmBaseWalletProvider).[signMessage](../wiki/@liquality.evm.EvmBaseWalletProvider#signmessage)

#### Defined in

[evm/lib/wallet/EvmBaseWalletProvider.ts:25](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/evm/lib/wallet/EvmBaseWalletProvider.ts#L25)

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

#### Inherited from

[EvmBaseWalletProvider](../wiki/@liquality.evm.EvmBaseWalletProvider).[updateTransactionFee](../wiki/@liquality.evm.EvmBaseWalletProvider#updatetransactionfee)

#### Defined in

[evm/lib/wallet/EvmBaseWalletProvider.ts:69](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/evm/lib/wallet/EvmBaseWalletProvider.ts#L69)
