# Class: BitcoinNodeWalletProvider

[@liquality/bitcoin](../wiki/@liquality.bitcoin).BitcoinNodeWalletProvider

## Hierarchy

- [`default`](../wiki/@liquality.bitcoin.%3Cinternal%3E.default)<`any`, `any`\>

  ↳ **`BitcoinNodeWalletProvider`**

## Implements

- [`IBitcoinWallet`](../wiki/@liquality.bitcoin.%3Cinternal%3E.IBitcoinWallet)<[`BitcoinBaseChainProvider`](../wiki/@liquality.bitcoin.BitcoinBaseChainProvider)\>

## Table of contents

### Constructors

- [constructor](../wiki/@liquality.bitcoin.BitcoinNodeWalletProvider#constructor)

### Properties

- [chainProvider](../wiki/@liquality.bitcoin.BitcoinNodeWalletProvider#chainprovider)

### Methods

- [canUpdateFee](../wiki/@liquality.bitcoin.BitcoinNodeWalletProvider#canupdatefee)
- [exportPrivateKey](../wiki/@liquality.bitcoin.BitcoinNodeWalletProvider#exportprivatekey)
- [getAddress](../wiki/@liquality.bitcoin.BitcoinNodeWalletProvider#getaddress)
- [getAddresses](../wiki/@liquality.bitcoin.BitcoinNodeWalletProvider#getaddresses)
- [getBalance](../wiki/@liquality.bitcoin.BitcoinNodeWalletProvider#getbalance)
- [getChainProvider](../wiki/@liquality.bitcoin.BitcoinNodeWalletProvider#getchainprovider)
- [getConnectedNetwork](../wiki/@liquality.bitcoin.BitcoinNodeWalletProvider#getconnectednetwork)
- [getSigner](../wiki/@liquality.bitcoin.BitcoinNodeWalletProvider#getsigner)
- [getUnusedAddress](../wiki/@liquality.bitcoin.BitcoinNodeWalletProvider#getunusedaddress)
- [getUsedAddresses](../wiki/@liquality.bitcoin.BitcoinNodeWalletProvider#getusedaddresses)
- [getWalletAddress](../wiki/@liquality.bitcoin.BitcoinNodeWalletProvider#getwalletaddress)
- [isWalletAvailable](../wiki/@liquality.bitcoin.BitcoinNodeWalletProvider#iswalletavailable)
- [sendBatchTransaction](../wiki/@liquality.bitcoin.BitcoinNodeWalletProvider#sendbatchtransaction)
- [sendSweepTransaction](../wiki/@liquality.bitcoin.BitcoinNodeWalletProvider#sendsweeptransaction)
- [sendTransaction](../wiki/@liquality.bitcoin.BitcoinNodeWalletProvider#sendtransaction)
- [setChainProvider](../wiki/@liquality.bitcoin.BitcoinNodeWalletProvider#setchainprovider)
- [signBatchP2SHTransaction](../wiki/@liquality.bitcoin.BitcoinNodeWalletProvider#signbatchp2shtransaction)
- [signMessage](../wiki/@liquality.bitcoin.BitcoinNodeWalletProvider#signmessage)
- [signPSBT](../wiki/@liquality.bitcoin.BitcoinNodeWalletProvider#signpsbt)
- [updateTransactionFee](../wiki/@liquality.bitcoin.BitcoinNodeWalletProvider#updatetransactionfee)

## Constructors

### constructor

• **new BitcoinNodeWalletProvider**(`chainProvider`, `options?`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `chainProvider` | [`default`](../wiki/@liquality.bitcoin.%3Cinternal%3E.default)<[`BitcoinBaseChainProvider`](../wiki/@liquality.bitcoin.BitcoinBaseChainProvider), [`Network`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Network)\> |
| `options?` | [`BitcoinNodeWalletOptions`](../wiki/@liquality.bitcoin.BitcoinTypes.BitcoinNodeWalletOptions) |

#### Overrides

[default](../wiki/@liquality.bitcoin.%3Cinternal%3E.default).[constructor](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#constructor)

#### Defined in

[bitcoin/lib/wallet/BitcoinNodeWallet.ts:30](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/wallet/BitcoinNodeWallet.ts#L30)

## Properties

### chainProvider

• `Protected` **chainProvider**: [`default`](../wiki/@liquality.bitcoin.%3Cinternal%3E.default)<`any`, [`Network`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Network)\>

#### Implementation of

[IBitcoinWallet](../wiki/@liquality.bitcoin.%3Cinternal%3E.IBitcoinWallet).[chainProvider](../wiki/@liquality.bitcoin.%3Cinternal%3E.IBitcoinWallet#chainprovider)

#### Inherited from

[default](../wiki/@liquality.bitcoin.%3Cinternal%3E.default).[chainProvider](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#chainprovider)

#### Defined in

client/dist/lib/Wallet.d.ts:4

## Methods

### canUpdateFee

▸ **canUpdateFee**(): `boolean`

#### Returns

`boolean`

#### Implementation of

[IBitcoinWallet](../wiki/@liquality.bitcoin.%3Cinternal%3E.IBitcoinWallet).[canUpdateFee](../wiki/@liquality.bitcoin.%3Cinternal%3E.IBitcoinWallet#canupdatefee)

#### Overrides

[default](../wiki/@liquality.bitcoin.%3Cinternal%3E.default).[canUpdateFee](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#canupdatefee)

#### Defined in

[bitcoin/lib/wallet/BitcoinNodeWallet.ts:128](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/wallet/BitcoinNodeWallet.ts#L128)

___

### exportPrivateKey

▸ **exportPrivateKey**(): `Promise`<`string`\>

Exports the private key for the account
for BTC, https://en.bitcoin.it/wiki/Wallet_import_format
for ETH, the privateKey
for NEAR, the secretKey

#### Returns

`Promise`<`string`\>

#### Implementation of

[IBitcoinWallet](../wiki/@liquality.bitcoin.%3Cinternal%3E.IBitcoinWallet).[exportPrivateKey](../wiki/@liquality.bitcoin.%3Cinternal%3E.IBitcoinWallet#exportprivatekey)

#### Overrides

[default](../wiki/@liquality.bitcoin.%3Cinternal%3E.default).[exportPrivateKey](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#exportprivatekey)

#### Defined in

[bitcoin/lib/wallet/BitcoinNodeWallet.ts:114](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/wallet/BitcoinNodeWallet.ts#L114)

___

### getAddress

▸ **getAddress**(): `Promise`<[`AddressType`](../wiki/@liquality.bitcoin.%3Cinternal%3E#addresstype)\>

#### Returns

`Promise`<[`AddressType`](../wiki/@liquality.bitcoin.%3Cinternal%3E#addresstype)\>

#### Implementation of

[IBitcoinWallet](../wiki/@liquality.bitcoin.%3Cinternal%3E.IBitcoinWallet).[getAddress](../wiki/@liquality.bitcoin.%3Cinternal%3E.IBitcoinWallet#getaddress)

#### Overrides

[default](../wiki/@liquality.bitcoin.%3Cinternal%3E.default).[getAddress](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#getaddress)

#### Defined in

[bitcoin/lib/wallet/BitcoinNodeWallet.ts:98](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/wallet/BitcoinNodeWallet.ts#L98)

___

### getAddresses

▸ **getAddresses**(): `Promise`<[`Address`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Address)[]\>

Get addresses/accounts of the user.

#### Returns

`Promise`<[`Address`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Address)[]\>

#### Implementation of

[IBitcoinWallet](../wiki/@liquality.bitcoin.%3Cinternal%3E.IBitcoinWallet).[getAddresses](../wiki/@liquality.bitcoin.%3Cinternal%3E.IBitcoinWallet#getaddresses)

#### Overrides

[default](../wiki/@liquality.bitcoin.%3Cinternal%3E.default).[getAddresses](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#getaddresses)

#### Defined in

[bitcoin/lib/wallet/BitcoinNodeWallet.ts:50](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/wallet/BitcoinNodeWallet.ts#L50)

___

### getBalance

▸ **getBalance**(`assets`): `Promise`<`BigNumber`[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `assets` | [`Asset`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Asset)[] |

#### Returns

`Promise`<`BigNumber`[]\>

#### Implementation of

[IBitcoinWallet](../wiki/@liquality.bitcoin.%3Cinternal%3E.IBitcoinWallet).[getBalance](../wiki/@liquality.bitcoin.%3Cinternal%3E.IBitcoinWallet#getbalance)

#### Overrides

[default](../wiki/@liquality.bitcoin.%3Cinternal%3E.default).[getBalance](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#getbalance)

#### Defined in

[bitcoin/lib/wallet/BitcoinNodeWallet.ts:109](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/wallet/BitcoinNodeWallet.ts#L109)

___

### getChainProvider

▸ **getChainProvider**(): [`default`](../wiki/@liquality.bitcoin.%3Cinternal%3E.default)<`any`, [`Network`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Network)\>

#### Returns

[`default`](../wiki/@liquality.bitcoin.%3Cinternal%3E.default)<`any`, [`Network`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Network)\>

#### Implementation of

[IBitcoinWallet](../wiki/@liquality.bitcoin.%3Cinternal%3E.IBitcoinWallet).[getChainProvider](../wiki/@liquality.bitcoin.%3Cinternal%3E.IBitcoinWallet#getchainprovider)

#### Inherited from

[default](../wiki/@liquality.bitcoin.%3Cinternal%3E.default).[getChainProvider](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#getchainprovider)

#### Defined in

client/dist/lib/Wallet.d.ts:7

___

### getConnectedNetwork

▸ **getConnectedNetwork**(): `Promise`<[`Network`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Network)\>

Retrieve the network connected to by the wallet

#### Returns

`Promise`<[`Network`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Network)\>

#### Implementation of

[IBitcoinWallet](../wiki/@liquality.bitcoin.%3Cinternal%3E.IBitcoinWallet).[getConnectedNetwork](../wiki/@liquality.bitcoin.%3Cinternal%3E.IBitcoinWallet#getconnectednetwork)

#### Overrides

[default](../wiki/@liquality.bitcoin.%3Cinternal%3E.default).[getConnectedNetwork](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#getconnectednetwork)

#### Defined in

[bitcoin/lib/wallet/BitcoinNodeWallet.ts:88](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/wallet/BitcoinNodeWallet.ts#L88)

___

### getSigner

▸ **getSigner**(): `Promise`<``null``\>

#### Returns

`Promise`<``null``\>

#### Implementation of

[IBitcoinWallet](../wiki/@liquality.bitcoin.%3Cinternal%3E.IBitcoinWallet).[getSigner](../wiki/@liquality.bitcoin.%3Cinternal%3E.IBitcoinWallet#getsigner)

#### Overrides

[default](../wiki/@liquality.bitcoin.%3Cinternal%3E.default).[getSigner](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#getsigner)

#### Defined in

[bitcoin/lib/wallet/BitcoinNodeWallet.ts:94](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/wallet/BitcoinNodeWallet.ts#L94)

___

### getUnusedAddress

▸ **getUnusedAddress**(): `Promise`<[`Address`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Address)\>

Get unused address/account of the user.

#### Returns

`Promise`<[`Address`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Address)\>

#### Implementation of

[IBitcoinWallet](../wiki/@liquality.bitcoin.%3Cinternal%3E.IBitcoinWallet).[getUnusedAddress](../wiki/@liquality.bitcoin.%3Cinternal%3E.IBitcoinWallet#getunusedaddress)

#### Overrides

[default](../wiki/@liquality.bitcoin.%3Cinternal%3E.default).[getUnusedAddress](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#getunusedaddress)

#### Defined in

[bitcoin/lib/wallet/BitcoinNodeWallet.ts:38](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/wallet/BitcoinNodeWallet.ts#L38)

___

### getUsedAddresses

▸ **getUsedAddresses**(): `Promise`<[`Address`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Address)[]\>

Get used addresses/accounts of the user.

#### Returns

`Promise`<[`Address`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Address)[]\>

#### Implementation of

[IBitcoinWallet](../wiki/@liquality.bitcoin.%3Cinternal%3E.IBitcoinWallet).[getUsedAddresses](../wiki/@liquality.bitcoin.%3Cinternal%3E.IBitcoinWallet#getusedaddresses)

#### Overrides

[default](../wiki/@liquality.bitcoin.%3Cinternal%3E.default).[getUsedAddresses](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#getusedaddresses)

#### Defined in

[bitcoin/lib/wallet/BitcoinNodeWallet.ts:42](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/wallet/BitcoinNodeWallet.ts#L42)

___

### getWalletAddress

▸ **getWalletAddress**(`address`): `Promise`<[`Address`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Address)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `address` | `string` |

#### Returns

`Promise`<[`Address`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Address)\>

#### Implementation of

[IBitcoinWallet](../wiki/@liquality.bitcoin.%3Cinternal%3E.IBitcoinWallet).[getWalletAddress](../wiki/@liquality.bitcoin.%3Cinternal%3E.IBitcoinWallet#getwalletaddress)

#### Defined in

[bitcoin/lib/wallet/BitcoinNodeWallet.ts:181](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/wallet/BitcoinNodeWallet.ts#L181)

___

### isWalletAvailable

▸ **isWalletAvailable**(): `Promise`<`boolean`\>

Retrieve the availability status of the wallet

#### Returns

`Promise`<`boolean`\>

#### Implementation of

[IBitcoinWallet](../wiki/@liquality.bitcoin.%3Cinternal%3E.IBitcoinWallet).[isWalletAvailable](../wiki/@liquality.bitcoin.%3Cinternal%3E.IBitcoinWallet#iswalletavailable)

#### Overrides

[default](../wiki/@liquality.bitcoin.%3Cinternal%3E.default).[isWalletAvailable](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#iswalletavailable)

#### Defined in

[bitcoin/lib/wallet/BitcoinNodeWallet.ts:119](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/wallet/BitcoinNodeWallet.ts#L119)

___

### sendBatchTransaction

▸ **sendBatchTransaction**(`transactions`): `Promise`<[`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<[`Transaction`](../wiki/@liquality.bitcoin.BitcoinTypes.Transaction)\>[]\>

Create, sign & broad a transaction with multiple outputs.

#### Parameters

| Name | Type |
| :------ | :------ |
| `transactions` | [`TransactionRequest`](../wiki/@liquality.bitcoin.%3Cinternal%3E#transactionrequest)[] |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<[`Transaction`](../wiki/@liquality.bitcoin.BitcoinTypes.Transaction)\>[]\>

#### Implementation of

[IBitcoinWallet](../wiki/@liquality.bitcoin.%3Cinternal%3E.IBitcoinWallet).[sendBatchTransaction](../wiki/@liquality.bitcoin.%3Cinternal%3E.IBitcoinWallet#sendbatchtransaction)

#### Overrides

[default](../wiki/@liquality.bitcoin.%3Cinternal%3E.default).[sendBatchTransaction](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#sendbatchtransaction)

#### Defined in

[bitcoin/lib/wallet/BitcoinNodeWallet.ts:60](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/wallet/BitcoinNodeWallet.ts#L60)

___

### sendSweepTransaction

▸ **sendSweepTransaction**(`_address`, `_asset`, `_fee?`): `Promise`<[`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<`any`\>\>

Create, sign & broadcast a sweep transaction.

#### Parameters

| Name | Type |
| :------ | :------ |
| `_address` | [`AddressType`](../wiki/@liquality.bitcoin.%3Cinternal%3E#addresstype) |
| `_asset` | [`Asset`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Asset) |
| `_fee?` | [`FeeType`](../wiki/@liquality.bitcoin.%3Cinternal%3E#feetype) |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<`any`\>\>

#### Implementation of

[IBitcoinWallet](../wiki/@liquality.bitcoin.%3Cinternal%3E.IBitcoinWallet).[sendSweepTransaction](../wiki/@liquality.bitcoin.%3Cinternal%3E.IBitcoinWallet#sendsweeptransaction)

#### Overrides

[default](../wiki/@liquality.bitcoin.%3Cinternal%3E.default).[sendSweepTransaction](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#sendsweeptransaction)

#### Defined in

[bitcoin/lib/wallet/BitcoinNodeWallet.ts:74](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/wallet/BitcoinNodeWallet.ts#L74)

___

### sendTransaction

▸ **sendTransaction**(`txRequest`): `Promise`<[`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<[`Transaction`](../wiki/@liquality.bitcoin.BitcoinTypes.Transaction)\>\>

Create, sign & broadcast a transaction.

#### Parameters

| Name | Type |
| :------ | :------ |
| `txRequest` | [`TransactionRequest`](../wiki/@liquality.bitcoin.%3Cinternal%3E#transactionrequest) |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<[`Transaction`](../wiki/@liquality.bitcoin.BitcoinTypes.Transaction)\>\>

#### Implementation of

[IBitcoinWallet](../wiki/@liquality.bitcoin.%3Cinternal%3E.IBitcoinWallet).[sendTransaction](../wiki/@liquality.bitcoin.%3Cinternal%3E.IBitcoinWallet#sendtransaction)

#### Overrides

[default](../wiki/@liquality.bitcoin.%3Cinternal%3E.default).[sendTransaction](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#sendtransaction)

#### Defined in

[bitcoin/lib/wallet/BitcoinNodeWallet.ts:54](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/wallet/BitcoinNodeWallet.ts#L54)

___

### setChainProvider

▸ **setChainProvider**(`chainProvider`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `chainProvider` | [`default`](../wiki/@liquality.bitcoin.%3Cinternal%3E.default)<`any`, [`Network`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Network)\> |

#### Returns

`void`

#### Implementation of

[IBitcoinWallet](../wiki/@liquality.bitcoin.%3Cinternal%3E.IBitcoinWallet).[setChainProvider](../wiki/@liquality.bitcoin.%3Cinternal%3E.IBitcoinWallet#setchainprovider)

#### Inherited from

[default](../wiki/@liquality.bitcoin.%3Cinternal%3E.default).[setChainProvider](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#setchainprovider)

#### Defined in

client/dist/lib/Wallet.d.ts:6

___

### signBatchP2SHTransaction

▸ **signBatchP2SHTransaction**(`inputs`, `addresses`, `tx`, `locktime`, `segwit?`): `Promise`<`Buffer`[]\>

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `inputs` | [{ `index`: `number` ; `inputTxHex`: `string` ; `outputScript`: `Buffer` ; `vout`: `any`  }] | `undefined` |
| `addresses` | `string` | `undefined` |
| `tx` | `any` | `undefined` |
| `locktime` | `number` | `undefined` |
| `segwit` | `boolean` | `false` |

#### Returns

`Promise`<`Buffer`[]\>

#### Defined in

[bitcoin/lib/wallet/BitcoinNodeWallet.ts:146](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/wallet/BitcoinNodeWallet.ts#L146)

___

### signMessage

▸ **signMessage**(`message`, `from`): `Promise`<`string`\>

Sign a message.

#### Parameters

| Name | Type |
| :------ | :------ |
| `message` | `string` |
| `from` | `string` |

#### Returns

`Promise`<`string`\>

#### Implementation of

[IBitcoinWallet](../wiki/@liquality.bitcoin.%3Cinternal%3E.IBitcoinWallet).[signMessage](../wiki/@liquality.bitcoin.%3Cinternal%3E.IBitcoinWallet#signmessage)

#### Overrides

[default](../wiki/@liquality.bitcoin.%3Cinternal%3E.default).[signMessage](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#signmessage)

#### Defined in

[bitcoin/lib/wallet/BitcoinNodeWallet.ts:103](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/wallet/BitcoinNodeWallet.ts#L103)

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

#### Implementation of

[IBitcoinWallet](../wiki/@liquality.bitcoin.%3Cinternal%3E.IBitcoinWallet).[signPSBT](../wiki/@liquality.bitcoin.%3Cinternal%3E.IBitcoinWallet#signpsbt)

#### Defined in

[bitcoin/lib/wallet/BitcoinNodeWallet.ts:132](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/wallet/BitcoinNodeWallet.ts#L132)

___

### updateTransactionFee

▸ **updateTransactionFee**(`tx`, `newFee`): `Promise`<[`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<`any`\>\>

Update the fee of a transaction.

#### Parameters

| Name | Type |
| :------ | :------ |
| `tx` | `string` \| [`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<`any`\> |
| `newFee` | `number` |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<`any`\>\>

#### Implementation of

[IBitcoinWallet](../wiki/@liquality.bitcoin.%3Cinternal%3E.IBitcoinWallet).[updateTransactionFee](../wiki/@liquality.bitcoin.%3Cinternal%3E.IBitcoinWallet#updatetransactionfee)

#### Overrides

[default](../wiki/@liquality.bitcoin.%3Cinternal%3E.default).[updateTransactionFee](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#updatetransactionfee)

#### Defined in

[bitcoin/lib/wallet/BitcoinNodeWallet.ts:78](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/wallet/BitcoinNodeWallet.ts#L78)
