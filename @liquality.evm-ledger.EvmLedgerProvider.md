# Class: EvmLedgerProvider

[@liquality/evm-ledger](../wiki/@liquality.evm-ledger).EvmLedgerProvider

## Hierarchy

- [`EvmBaseWalletProvider`](../wiki/@liquality.evm-ledger.%3Cinternal%3E.EvmBaseWalletProvider)<`StaticJsonRpcProvider`, [`EvmLedgerSigner`](../wiki/@liquality.evm-ledger.EvmLedgerSigner)\>

  ↳ **`EvmLedgerProvider`**

## Table of contents

### Constructors

- [constructor](../wiki/@liquality.evm-ledger.EvmLedgerProvider#constructor)

### Properties

- [chainProvider](../wiki/@liquality.evm-ledger.EvmLedgerProvider#chainprovider)
- [signer](../wiki/@liquality.evm-ledger.EvmLedgerProvider#signer)

### Methods

- [canUpdateFee](../wiki/@liquality.evm-ledger.EvmLedgerProvider#canupdatefee)
- [exportPrivateKey](../wiki/@liquality.evm-ledger.EvmLedgerProvider#exportprivatekey)
- [getAddress](../wiki/@liquality.evm-ledger.EvmLedgerProvider#getaddress)
- [getAddresses](../wiki/@liquality.evm-ledger.EvmLedgerProvider#getaddresses)
- [getBalance](../wiki/@liquality.evm-ledger.EvmLedgerProvider#getbalance)
- [getChainProvider](../wiki/@liquality.evm-ledger.EvmLedgerProvider#getchainprovider)
- [getConnectedNetwork](../wiki/@liquality.evm-ledger.EvmLedgerProvider#getconnectednetwork)
- [getSigner](../wiki/@liquality.evm-ledger.EvmLedgerProvider#getsigner)
- [getUnusedAddress](../wiki/@liquality.evm-ledger.EvmLedgerProvider#getunusedaddress)
- [getUsedAddresses](../wiki/@liquality.evm-ledger.EvmLedgerProvider#getusedaddresses)
- [isWalletAvailable](../wiki/@liquality.evm-ledger.EvmLedgerProvider#iswalletavailable)
- [sendBatchTransaction](../wiki/@liquality.evm-ledger.EvmLedgerProvider#sendbatchtransaction)
- [sendSweepTransaction](../wiki/@liquality.evm-ledger.EvmLedgerProvider#sendsweeptransaction)
- [sendTransaction](../wiki/@liquality.evm-ledger.EvmLedgerProvider#sendtransaction)
- [setChainProvider](../wiki/@liquality.evm-ledger.EvmLedgerProvider#setchainprovider)
- [setSigner](../wiki/@liquality.evm-ledger.EvmLedgerProvider#setsigner)
- [signMessage](../wiki/@liquality.evm-ledger.EvmLedgerProvider#signmessage)
- [updateTransactionFee](../wiki/@liquality.evm-ledger.EvmLedgerProvider#updatetransactionfee)

## Constructors

### constructor

• **new EvmLedgerProvider**(`walletOptions`, `chainProvider?`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `walletOptions` | [`EvmLedgerCreateOptions`](../wiki/@liquality.evm-ledger.EvmLedgerProviderTypes.EvmLedgerCreateOptions) |
| `chainProvider?` | [`default`](../wiki/@liquality.evm-ledger.%3Cinternal%3E.default)<`StaticJsonRpcProvider`, [`Network`](../wiki/@liquality.evm-ledger.%3Cinternal%3E.Network)\> |

#### Overrides

[EvmBaseWalletProvider](../wiki/@liquality.evm-ledger.%3Cinternal%3E.EvmBaseWalletProvider).[constructor](../wiki/@liquality.evm-ledger.%3Cinternal%3E.EvmBaseWalletProvider#constructor)

#### Defined in

[evm-ledger/lib/EvmLedgerProvider.ts:18](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/evm-ledger/lib/EvmLedgerProvider.ts#L18)

## Properties

### chainProvider

• `Protected` **chainProvider**: [`default`](../wiki/@liquality.evm-ledger.%3Cinternal%3E.default)<`StaticJsonRpcProvider`, [`Network`](../wiki/@liquality.evm-ledger.%3Cinternal%3E.Network)\>

#### Inherited from

[EvmBaseWalletProvider](../wiki/@liquality.evm-ledger.%3Cinternal%3E.EvmBaseWalletProvider).[chainProvider](../wiki/@liquality.evm-ledger.%3Cinternal%3E.EvmBaseWalletProvider#chainprovider)

#### Defined in

client/dist/lib/Wallet.d.ts:4

___

### signer

• `Protected` **signer**: [`EvmLedgerSigner`](../wiki/@liquality.evm-ledger.EvmLedgerSigner)

#### Inherited from

[EvmBaseWalletProvider](../wiki/@liquality.evm-ledger.%3Cinternal%3E.EvmBaseWalletProvider).[signer](../wiki/@liquality.evm-ledger.%3Cinternal%3E.EvmBaseWalletProvider#signer)

#### Defined in

evm/dist/lib/wallet/EvmBaseWalletProvider.d.ts:6

## Methods

### canUpdateFee

▸ **canUpdateFee**(): `boolean`

#### Returns

`boolean`

#### Overrides

[EvmBaseWalletProvider](../wiki/@liquality.evm-ledger.%3Cinternal%3E.EvmBaseWalletProvider).[canUpdateFee](../wiki/@liquality.evm-ledger.%3Cinternal%3E.EvmBaseWalletProvider#canupdatefee)

#### Defined in

[evm-ledger/lib/EvmLedgerProvider.ts:68](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/evm-ledger/lib/EvmLedgerProvider.ts#L68)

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

[EvmBaseWalletProvider](../wiki/@liquality.evm-ledger.%3Cinternal%3E.EvmBaseWalletProvider).[exportPrivateKey](../wiki/@liquality.evm-ledger.%3Cinternal%3E.EvmBaseWalletProvider#exportprivatekey)

#### Defined in

[evm-ledger/lib/EvmLedgerProvider.ts:56](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/evm-ledger/lib/EvmLedgerProvider.ts#L56)

___

### getAddress

▸ **getAddress**(): `Promise`<[`Address`](../wiki/@liquality.evm-ledger.%3Cinternal%3E.Address)\>

#### Returns

`Promise`<[`Address`](../wiki/@liquality.evm-ledger.%3Cinternal%3E.Address)\>

#### Overrides

[EvmBaseWalletProvider](../wiki/@liquality.evm-ledger.%3Cinternal%3E.EvmBaseWalletProvider).[getAddress](../wiki/@liquality.evm-ledger.%3Cinternal%3E.EvmBaseWalletProvider#getaddress)

#### Defined in

[evm-ledger/lib/EvmLedgerProvider.ts:31](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/evm-ledger/lib/EvmLedgerProvider.ts#L31)

___

### getAddresses

▸ **getAddresses**(): `Promise`<[`Address`](../wiki/@liquality.evm-ledger.%3Cinternal%3E.Address)[]\>

Get addresses/accounts of the user.

#### Returns

`Promise`<[`Address`](../wiki/@liquality.evm-ledger.%3Cinternal%3E.Address)[]\>

#### Overrides

[EvmBaseWalletProvider](../wiki/@liquality.evm-ledger.%3Cinternal%3E.EvmBaseWalletProvider).[getAddresses](../wiki/@liquality.evm-ledger.%3Cinternal%3E.EvmBaseWalletProvider#getaddresses)

#### Defined in

[evm-ledger/lib/EvmLedgerProvider.ts:44](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/evm-ledger/lib/EvmLedgerProvider.ts#L44)

___

### getBalance

▸ **getBalance**(`assets`): `Promise`<`BigNumber`[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `assets` | [`Asset`](../wiki/@liquality.evm-ledger.%3Cinternal%3E.Asset)[] |

#### Returns

`Promise`<`BigNumber`[]\>

#### Inherited from

[EvmBaseWalletProvider](../wiki/@liquality.evm-ledger.%3Cinternal%3E.EvmBaseWalletProvider).[getBalance](../wiki/@liquality.evm-ledger.%3Cinternal%3E.EvmBaseWalletProvider#getbalance)

#### Defined in

evm/dist/lib/wallet/EvmBaseWalletProvider.d.ts:15

___

### getChainProvider

▸ **getChainProvider**(): [`default`](../wiki/@liquality.evm-ledger.%3Cinternal%3E.default)<`StaticJsonRpcProvider`, [`Network`](../wiki/@liquality.evm-ledger.%3Cinternal%3E.Network)\>

#### Returns

[`default`](../wiki/@liquality.evm-ledger.%3Cinternal%3E.default)<`StaticJsonRpcProvider`, [`Network`](../wiki/@liquality.evm-ledger.%3Cinternal%3E.Network)\>

#### Inherited from

[EvmBaseWalletProvider](../wiki/@liquality.evm-ledger.%3Cinternal%3E.EvmBaseWalletProvider).[getChainProvider](../wiki/@liquality.evm-ledger.%3Cinternal%3E.EvmBaseWalletProvider#getchainprovider)

#### Defined in

client/dist/lib/Wallet.d.ts:7

___

### getConnectedNetwork

▸ **getConnectedNetwork**(): `Promise`<[`Network`](../wiki/@liquality.evm-ledger.%3Cinternal%3E.Network)\>

Retrieve the network connected to by the wallet

#### Returns

`Promise`<[`Network`](../wiki/@liquality.evm-ledger.%3Cinternal%3E.Network)\>

#### Overrides

[EvmBaseWalletProvider](../wiki/@liquality.evm-ledger.%3Cinternal%3E.EvmBaseWalletProvider).[getConnectedNetwork](../wiki/@liquality.evm-ledger.%3Cinternal%3E.EvmBaseWalletProvider#getconnectednetwork)

#### Defined in

[evm-ledger/lib/EvmLedgerProvider.ts:64](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/evm-ledger/lib/EvmLedgerProvider.ts#L64)

___

### getSigner

▸ **getSigner**(): [`EvmLedgerSigner`](../wiki/@liquality.evm-ledger.EvmLedgerSigner)

#### Returns

[`EvmLedgerSigner`](../wiki/@liquality.evm-ledger.EvmLedgerSigner)

#### Inherited from

[EvmBaseWalletProvider](../wiki/@liquality.evm-ledger.%3Cinternal%3E.EvmBaseWalletProvider).[getSigner](../wiki/@liquality.evm-ledger.%3Cinternal%3E.EvmBaseWalletProvider#getsigner)

#### Defined in

evm/dist/lib/wallet/EvmBaseWalletProvider.d.ts:8

___

### getUnusedAddress

▸ **getUnusedAddress**(): `Promise`<[`Address`](../wiki/@liquality.evm-ledger.%3Cinternal%3E.Address)\>

Get unused address/account of the user.

#### Returns

`Promise`<[`Address`](../wiki/@liquality.evm-ledger.%3Cinternal%3E.Address)\>

#### Overrides

[EvmBaseWalletProvider](../wiki/@liquality.evm-ledger.%3Cinternal%3E.EvmBaseWalletProvider).[getUnusedAddress](../wiki/@liquality.evm-ledger.%3Cinternal%3E.EvmBaseWalletProvider#getunusedaddress)

#### Defined in

[evm-ledger/lib/EvmLedgerProvider.ts:36](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/evm-ledger/lib/EvmLedgerProvider.ts#L36)

___

### getUsedAddresses

▸ **getUsedAddresses**(): `Promise`<[`Address`](../wiki/@liquality.evm-ledger.%3Cinternal%3E.Address)[]\>

Get used addresses/accounts of the user.

#### Returns

`Promise`<[`Address`](../wiki/@liquality.evm-ledger.%3Cinternal%3E.Address)[]\>

#### Overrides

[EvmBaseWalletProvider](../wiki/@liquality.evm-ledger.%3Cinternal%3E.EvmBaseWalletProvider).[getUsedAddresses](../wiki/@liquality.evm-ledger.%3Cinternal%3E.EvmBaseWalletProvider#getusedaddresses)

#### Defined in

[evm-ledger/lib/EvmLedgerProvider.ts:40](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/evm-ledger/lib/EvmLedgerProvider.ts#L40)

___

### isWalletAvailable

▸ **isWalletAvailable**(): `Promise`<`boolean`\>

Retrieve the availability status of the wallet

#### Returns

`Promise`<`boolean`\>

#### Overrides

[EvmBaseWalletProvider](../wiki/@liquality.evm-ledger.%3Cinternal%3E.EvmBaseWalletProvider).[isWalletAvailable](../wiki/@liquality.evm-ledger.%3Cinternal%3E.EvmBaseWalletProvider#iswalletavailable)

#### Defined in

[evm-ledger/lib/EvmLedgerProvider.ts:60](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/evm-ledger/lib/EvmLedgerProvider.ts#L60)

___

### sendBatchTransaction

▸ **sendBatchTransaction**(`txRequests`): `Promise`<[`Transaction`](../wiki/@liquality.evm-ledger.%3Cinternal%3E.Transaction)<`TransactionResponse`\>[]\>

Create, sign & broad a transaction with multiple outputs.

#### Parameters

| Name | Type |
| :------ | :------ |
| `txRequests` | [`EthereumTransactionRequest`](../wiki/@liquality.evm-ledger.%3Cinternal%3E#ethereumtransactionrequest)[] |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.evm-ledger.%3Cinternal%3E.Transaction)<`TransactionResponse`\>[]\>

#### Inherited from

[EvmBaseWalletProvider](../wiki/@liquality.evm-ledger.%3Cinternal%3E.EvmBaseWalletProvider).[sendBatchTransaction](../wiki/@liquality.evm-ledger.%3Cinternal%3E.EvmBaseWalletProvider#sendbatchtransaction)

#### Defined in

evm/dist/lib/wallet/EvmBaseWalletProvider.d.ts:12

___

### sendSweepTransaction

▸ **sendSweepTransaction**(`address`, `asset`, `fee?`): `Promise`<[`Transaction`](../wiki/@liquality.evm-ledger.%3Cinternal%3E.Transaction)<`any`\>\>

Create, sign & broadcast a sweep transaction.

#### Parameters

| Name | Type |
| :------ | :------ |
| `address` | [`AddressType`](../wiki/@liquality.evm-ledger.%3Cinternal%3E#addresstype) |
| `asset` | [`Asset`](../wiki/@liquality.evm-ledger.%3Cinternal%3E.Asset) |
| `fee?` | [`FeeType`](../wiki/@liquality.evm-ledger.%3Cinternal%3E#feetype) |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.evm-ledger.%3Cinternal%3E.Transaction)<`any`\>\>

#### Inherited from

[EvmBaseWalletProvider](../wiki/@liquality.evm-ledger.%3Cinternal%3E.EvmBaseWalletProvider).[sendSweepTransaction](../wiki/@liquality.evm-ledger.%3Cinternal%3E.EvmBaseWalletProvider#sendsweeptransaction)

#### Defined in

evm/dist/lib/wallet/EvmBaseWalletProvider.d.ts:13

___

### sendTransaction

▸ **sendTransaction**(`txRequest`): `Promise`<[`Transaction`](../wiki/@liquality.evm-ledger.%3Cinternal%3E.Transaction)<`TransactionResponse`\>\>

Create, sign & broadcast a transaction.

#### Parameters

| Name | Type |
| :------ | :------ |
| `txRequest` | [`EthereumTransactionRequest`](../wiki/@liquality.evm-ledger.%3Cinternal%3E#ethereumtransactionrequest) |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.evm-ledger.%3Cinternal%3E.Transaction)<`TransactionResponse`\>\>

#### Inherited from

[EvmBaseWalletProvider](../wiki/@liquality.evm-ledger.%3Cinternal%3E.EvmBaseWalletProvider).[sendTransaction](../wiki/@liquality.evm-ledger.%3Cinternal%3E.EvmBaseWalletProvider#sendtransaction)

#### Defined in

evm/dist/lib/wallet/EvmBaseWalletProvider.d.ts:11

___

### setChainProvider

▸ **setChainProvider**(`chainProvider`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `chainProvider` | [`default`](../wiki/@liquality.evm-ledger.%3Cinternal%3E.default)<`StaticJsonRpcProvider`, [`Network`](../wiki/@liquality.evm-ledger.%3Cinternal%3E.Network)\> |

#### Returns

`void`

#### Inherited from

[EvmBaseWalletProvider](../wiki/@liquality.evm-ledger.%3Cinternal%3E.EvmBaseWalletProvider).[setChainProvider](../wiki/@liquality.evm-ledger.%3Cinternal%3E.EvmBaseWalletProvider#setchainprovider)

#### Defined in

client/dist/lib/Wallet.d.ts:6

___

### setSigner

▸ **setSigner**(`signer`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `signer` | [`EvmLedgerSigner`](../wiki/@liquality.evm-ledger.EvmLedgerSigner) |

#### Returns

`void`

#### Inherited from

[EvmBaseWalletProvider](../wiki/@liquality.evm-ledger.%3Cinternal%3E.EvmBaseWalletProvider).[setSigner](../wiki/@liquality.evm-ledger.%3Cinternal%3E.EvmBaseWalletProvider#setsigner)

#### Defined in

evm/dist/lib/wallet/EvmBaseWalletProvider.d.ts:9

___

### signMessage

▸ **signMessage**(`message`, `_from`): `Promise`<`string`\>

Sign a message.

#### Parameters

| Name | Type |
| :------ | :------ |
| `message` | `string` |
| `_from` | [`AddressType`](../wiki/@liquality.evm-ledger.%3Cinternal%3E#addresstype) |

#### Returns

`Promise`<`string`\>

#### Inherited from

[EvmBaseWalletProvider](../wiki/@liquality.evm-ledger.%3Cinternal%3E.EvmBaseWalletProvider).[signMessage](../wiki/@liquality.evm-ledger.%3Cinternal%3E.EvmBaseWalletProvider#signmessage)

#### Defined in

evm/dist/lib/wallet/EvmBaseWalletProvider.d.ts:10

___

### updateTransactionFee

▸ **updateTransactionFee**(`tx`, `newFee`): `Promise`<[`Transaction`](../wiki/@liquality.evm-ledger.%3Cinternal%3E.Transaction)<`TransactionResponse`\>\>

Update the fee of a transaction.

#### Parameters

| Name | Type |
| :------ | :------ |
| `tx` | `string` \| [`Transaction`](../wiki/@liquality.evm-ledger.%3Cinternal%3E.Transaction)<`TransactionResponse`\> |
| `newFee` | [`FeeType`](../wiki/@liquality.evm-ledger.%3Cinternal%3E#feetype) |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.evm-ledger.%3Cinternal%3E.Transaction)<`TransactionResponse`\>\>

#### Inherited from

[EvmBaseWalletProvider](../wiki/@liquality.evm-ledger.%3Cinternal%3E.EvmBaseWalletProvider).[updateTransactionFee](../wiki/@liquality.evm-ledger.%3Cinternal%3E.EvmBaseWalletProvider#updatetransactionfee)

#### Defined in

evm/dist/lib/wallet/EvmBaseWalletProvider.d.ts:14
