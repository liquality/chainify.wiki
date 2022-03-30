# Class: NearWalletProvider

[@liquality/near](../wiki/@liquality.near).NearWalletProvider

## Hierarchy

- [`default`](../wiki/@liquality.near.%3Cinternal%3E.default)<`providers.JsonRpcProvider`, `InMemorySigner`\>

  ↳ **`NearWalletProvider`**

## Table of contents

### Constructors

- [constructor](../wiki/@liquality.near.NearWalletProvider#constructor)

### Properties

- [chainProvider](../wiki/@liquality.near.NearWalletProvider#chainprovider)

### Methods

- [canUpdateFee](../wiki/@liquality.near.NearWalletProvider#canupdatefee)
- [exportPrivateKey](../wiki/@liquality.near.NearWalletProvider#exportprivatekey)
- [getAddress](../wiki/@liquality.near.NearWalletProvider#getaddress)
- [getAddresses](../wiki/@liquality.near.NearWalletProvider#getaddresses)
- [getBalance](../wiki/@liquality.near.NearWalletProvider#getbalance)
- [getChainProvider](../wiki/@liquality.near.NearWalletProvider#getchainprovider)
- [getConnectedNetwork](../wiki/@liquality.near.NearWalletProvider#getconnectednetwork)
- [getSigner](../wiki/@liquality.near.NearWalletProvider#getsigner)
- [getUnusedAddress](../wiki/@liquality.near.NearWalletProvider#getunusedaddress)
- [getUsedAddresses](../wiki/@liquality.near.NearWalletProvider#getusedaddresses)
- [isWalletAvailable](../wiki/@liquality.near.NearWalletProvider#iswalletavailable)
- [sendBatchTransaction](../wiki/@liquality.near.NearWalletProvider#sendbatchtransaction)
- [sendSweepTransaction](../wiki/@liquality.near.NearWalletProvider#sendsweeptransaction)
- [sendTransaction](../wiki/@liquality.near.NearWalletProvider#sendtransaction)
- [setChainProvider](../wiki/@liquality.near.NearWalletProvider#setchainprovider)
- [signMessage](../wiki/@liquality.near.NearWalletProvider#signmessage)
- [updateTransactionFee](../wiki/@liquality.near.NearWalletProvider#updatetransactionfee)

## Constructors

### constructor

• **new NearWalletProvider**(`walletOptions`, `chainProvider`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `walletOptions` | [`WalletOptions`](../wiki/@liquality.near.%3Cinternal%3E.WalletOptions) |
| `chainProvider` | [`default`](../wiki/@liquality.near.%3Cinternal%3E.default)<`JsonRpcProvider`, [`Network`](../wiki/@liquality.near.%3Cinternal%3E.Network)\> |

#### Overrides

[default](../wiki/@liquality.near.%3Cinternal%3E.default).[constructor](../wiki/@liquality.near.%3Cinternal%3E.default#constructor)

#### Defined in

[near/lib/wallet/NearWalletProvider.ts:28](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/near/lib/wallet/NearWalletProvider.ts#L28)

## Properties

### chainProvider

• `Protected` **chainProvider**: [`default`](../wiki/@liquality.near.%3Cinternal%3E.default)<`JsonRpcProvider`, [`Network`](../wiki/@liquality.near.%3Cinternal%3E.Network)\>

#### Inherited from

[default](../wiki/@liquality.near.%3Cinternal%3E.default).[chainProvider](../wiki/@liquality.near.%3Cinternal%3E.default#chainprovider)

#### Defined in

client/dist/lib/Wallet.d.ts:4

## Methods

### canUpdateFee

▸ **canUpdateFee**(): `boolean`

#### Returns

`boolean`

#### Overrides

[default](../wiki/@liquality.near.%3Cinternal%3E.default).[canUpdateFee](../wiki/@liquality.near.%3Cinternal%3E.default#canupdatefee)

#### Defined in

[near/lib/wallet/NearWalletProvider.ts:158](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/near/lib/wallet/NearWalletProvider.ts#L158)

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

[default](../wiki/@liquality.near.%3Cinternal%3E.default).[exportPrivateKey](../wiki/@liquality.near.%3Cinternal%3E.default#exportprivatekey)

#### Defined in

[near/lib/wallet/NearWalletProvider.ts:150](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/near/lib/wallet/NearWalletProvider.ts#L150)

___

### getAddress

▸ **getAddress**(): `Promise`<[`Address`](../wiki/@liquality.near.%3Cinternal%3E.Address)\>

#### Returns

`Promise`<[`Address`](../wiki/@liquality.near.%3Cinternal%3E.Address)\>

#### Overrides

[default](../wiki/@liquality.near.%3Cinternal%3E.default).[getAddress](../wiki/@liquality.near.%3Cinternal%3E.default#getaddress)

#### Defined in

[near/lib/wallet/NearWalletProvider.ts:44](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/near/lib/wallet/NearWalletProvider.ts#L44)

___

### getAddresses

▸ **getAddresses**(`start?`, `numAddresses?`): `Promise`<[`Address`](../wiki/@liquality.near.%3Cinternal%3E.Address)[]\>

Get addresses/accounts of the user.

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `start` | `number` | `0` |
| `numAddresses` | `number` | `1` |

#### Returns

`Promise`<[`Address`](../wiki/@liquality.near.%3Cinternal%3E.Address)[]\>

#### Overrides

[default](../wiki/@liquality.near.%3Cinternal%3E.default).[getAddresses](../wiki/@liquality.near.%3Cinternal%3E.default#getaddresses)

#### Defined in

[near/lib/wallet/NearWalletProvider.ts:75](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/near/lib/wallet/NearWalletProvider.ts#L75)

___

### getBalance

▸ **getBalance**(`_assets`): `Promise`<`BigNumber`[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `_assets` | [`Asset`](../wiki/@liquality.near.%3Cinternal%3E.Asset)[] |

#### Returns

`Promise`<`BigNumber`[]\>

#### Overrides

[default](../wiki/@liquality.near.%3Cinternal%3E.default).[getBalance](../wiki/@liquality.near.%3Cinternal%3E.default#getbalance)

#### Defined in

[near/lib/wallet/NearWalletProvider.ts:145](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/near/lib/wallet/NearWalletProvider.ts#L145)

___

### getChainProvider

▸ **getChainProvider**(): [`default`](../wiki/@liquality.near.%3Cinternal%3E.default)<`JsonRpcProvider`, [`Network`](../wiki/@liquality.near.%3Cinternal%3E.Network)\>

#### Returns

[`default`](../wiki/@liquality.near.%3Cinternal%3E.default)<`JsonRpcProvider`, [`Network`](../wiki/@liquality.near.%3Cinternal%3E.Network)\>

#### Inherited from

[default](../wiki/@liquality.near.%3Cinternal%3E.default).[getChainProvider](../wiki/@liquality.near.%3Cinternal%3E.default#getchainprovider)

#### Defined in

client/dist/lib/Wallet.d.ts:7

___

### getConnectedNetwork

▸ **getConnectedNetwork**(): `Promise`<[`NearNetwork`](../wiki/@liquality.near.NearTypes.NearNetwork)\>

Retrieve the network connected to by the wallet

#### Returns

`Promise`<[`NearNetwork`](../wiki/@liquality.near.NearTypes.NearNetwork)\>

#### Overrides

[default](../wiki/@liquality.near.%3Cinternal%3E.default).[getConnectedNetwork](../wiki/@liquality.near.%3Cinternal%3E.default#getconnectednetwork)

#### Defined in

[near/lib/wallet/NearWalletProvider.ts:166](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/near/lib/wallet/NearWalletProvider.ts#L166)

___

### getSigner

▸ **getSigner**(): `InMemorySigner`

#### Returns

`InMemorySigner`

#### Overrides

[default](../wiki/@liquality.near.%3Cinternal%3E.default).[getSigner](../wiki/@liquality.near.%3Cinternal%3E.default#getsigner)

#### Defined in

[near/lib/wallet/NearWalletProvider.ts:40](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/near/lib/wallet/NearWalletProvider.ts#L40)

___

### getUnusedAddress

▸ **getUnusedAddress**(): `Promise`<[`Address`](../wiki/@liquality.near.%3Cinternal%3E.Address)\>

Get unused address/account of the user.

#### Returns

`Promise`<[`Address`](../wiki/@liquality.near.%3Cinternal%3E.Address)\>

#### Overrides

[default](../wiki/@liquality.near.%3Cinternal%3E.default).[getUnusedAddress](../wiki/@liquality.near.%3Cinternal%3E.default#getunusedaddress)

#### Defined in

[near/lib/wallet/NearWalletProvider.ts:67](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/near/lib/wallet/NearWalletProvider.ts#L67)

___

### getUsedAddresses

▸ **getUsedAddresses**(`numAddresses?`): `Promise`<[`Address`](../wiki/@liquality.near.%3Cinternal%3E.Address)[]\>

Get used addresses/accounts of the user.

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `numAddresses` | `number` | `1` |

#### Returns

`Promise`<[`Address`](../wiki/@liquality.near.%3Cinternal%3E.Address)[]\>

#### Overrides

[default](../wiki/@liquality.near.%3Cinternal%3E.default).[getUsedAddresses](../wiki/@liquality.near.%3Cinternal%3E.default#getusedaddresses)

#### Defined in

[near/lib/wallet/NearWalletProvider.ts:71](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/near/lib/wallet/NearWalletProvider.ts#L71)

___

### isWalletAvailable

▸ **isWalletAvailable**(): `Promise`<`boolean`\>

Retrieve the availability status of the wallet

#### Returns

`Promise`<`boolean`\>

#### Overrides

[default](../wiki/@liquality.near.%3Cinternal%3E.default).[isWalletAvailable](../wiki/@liquality.near.%3Cinternal%3E.default#iswalletavailable)

#### Defined in

[near/lib/wallet/NearWalletProvider.ts:154](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/near/lib/wallet/NearWalletProvider.ts#L154)

___

### sendBatchTransaction

▸ **sendBatchTransaction**(`txRequests`): `Promise`<[`Transaction`](../wiki/@liquality.near.%3Cinternal%3E.Transaction)<[`NearTxLog`](../wiki/@liquality.near.NearTypes.NearTxLog)\>[]\>

Create, sign & broad a transaction with multiple outputs.

#### Parameters

| Name | Type |
| :------ | :------ |
| `txRequests` | [`NearTxRequest`](../wiki/@liquality.near.NearTypes.NearTxRequest)[] |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.near.%3Cinternal%3E.Transaction)<[`NearTxLog`](../wiki/@liquality.near.NearTypes.NearTxLog)\>[]\>

#### Overrides

[default](../wiki/@liquality.near.%3Cinternal%3E.default).[sendBatchTransaction](../wiki/@liquality.near.%3Cinternal%3E.default#sendbatchtransaction)

#### Defined in

[near/lib/wallet/NearWalletProvider.ts:129](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/near/lib/wallet/NearWalletProvider.ts#L129)

___

### sendSweepTransaction

▸ **sendSweepTransaction**(`to`, `_asset`): `Promise`<[`Transaction`](../wiki/@liquality.near.%3Cinternal%3E.Transaction)<[`NearTxLog`](../wiki/@liquality.near.NearTypes.NearTxLog)\>\>

Create, sign & broadcast a sweep transaction.

#### Parameters

| Name | Type |
| :------ | :------ |
| `to` | [`AddressType`](../wiki/@liquality.near.%3Cinternal%3E#addresstype) |
| `_asset` | [`Asset`](../wiki/@liquality.near.%3Cinternal%3E.Asset) |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.near.%3Cinternal%3E.Transaction)<[`NearTxLog`](../wiki/@liquality.near.NearTypes.NearTxLog)\>\>

#### Overrides

[default](../wiki/@liquality.near.%3Cinternal%3E.default).[sendSweepTransaction](../wiki/@liquality.near.%3Cinternal%3E.default#sendsweeptransaction)

#### Defined in

[near/lib/wallet/NearWalletProvider.ts:138](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/near/lib/wallet/NearWalletProvider.ts#L138)

___

### sendTransaction

▸ **sendTransaction**(`txRequest`): `Promise`<[`Transaction`](../wiki/@liquality.near.%3Cinternal%3E.Transaction)<[`NearTxLog`](../wiki/@liquality.near.NearTypes.NearTxLog)\>\>

Create, sign & broadcast a transaction.

#### Parameters

| Name | Type |
| :------ | :------ |
| `txRequest` | [`NearTxRequest`](../wiki/@liquality.near.NearTypes.NearTxRequest) |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.near.%3Cinternal%3E.Transaction)<[`NearTxLog`](../wiki/@liquality.near.NearTypes.NearTxLog)\>\>

#### Overrides

[default](../wiki/@liquality.near.%3Cinternal%3E.default).[sendTransaction](../wiki/@liquality.near.%3Cinternal%3E.default#sendtransaction)

#### Defined in

[near/lib/wallet/NearWalletProvider.ts:111](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/near/lib/wallet/NearWalletProvider.ts#L111)

___

### setChainProvider

▸ **setChainProvider**(`chainProvider`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `chainProvider` | [`default`](../wiki/@liquality.near.%3Cinternal%3E.default)<`JsonRpcProvider`, [`Network`](../wiki/@liquality.near.%3Cinternal%3E.Network)\> |

#### Returns

`void`

#### Inherited from

[default](../wiki/@liquality.near.%3Cinternal%3E.default).[setChainProvider](../wiki/@liquality.near.%3Cinternal%3E.default#setchainprovider)

#### Defined in

client/dist/lib/Wallet.d.ts:6

___

### signMessage

▸ **signMessage**(`message`): `Promise`<`string`\>

Sign a message.

#### Parameters

| Name | Type |
| :------ | :------ |
| `message` | `string` |

#### Returns

`Promise`<`string`\>

#### Overrides

[default](../wiki/@liquality.near.%3Cinternal%3E.default).[signMessage](../wiki/@liquality.near.%3Cinternal%3E.default#signmessage)

#### Defined in

[near/lib/wallet/NearWalletProvider.ts:99](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/near/lib/wallet/NearWalletProvider.ts#L99)

___

### updateTransactionFee

▸ **updateTransactionFee**(`_tx`): `Promise`<[`Transaction`](../wiki/@liquality.near.%3Cinternal%3E.Transaction)<[`NearTxResponse`](../wiki/@liquality.near.NearTypes.NearTxResponse)\>\>

Update the fee of a transaction.

#### Parameters

| Name | Type |
| :------ | :------ |
| `_tx` | `string` \| [`Transaction`](../wiki/@liquality.near.%3Cinternal%3E.Transaction)<`any`\> |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.near.%3Cinternal%3E.Transaction)<[`NearTxResponse`](../wiki/@liquality.near.NearTypes.NearTxResponse)\>\>

#### Overrides

[default](../wiki/@liquality.near.%3Cinternal%3E.default).[updateTransactionFee](../wiki/@liquality.near.%3Cinternal%3E.default#updatetransactionfee)

#### Defined in

[near/lib/wallet/NearWalletProvider.ts:162](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/near/lib/wallet/NearWalletProvider.ts#L162)
