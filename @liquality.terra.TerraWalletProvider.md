# Class: TerraWalletProvider

[@liquality/terra](../wiki/@liquality.terra).TerraWalletProvider

## Hierarchy

- [`default`](../wiki/@liquality.terra.%3Cinternal%3E.default)<`LCDClient`, `MnemonicKey`\>

  ↳ **`TerraWalletProvider`**

## Table of contents

### Constructors

- [constructor](../wiki/@liquality.terra.TerraWalletProvider#constructor)

### Properties

- [chainProvider](../wiki/@liquality.terra.TerraWalletProvider#chainprovider)
- [signer](../wiki/@liquality.terra.TerraWalletProvider#signer)

### Methods

- [canUpdateFee](../wiki/@liquality.terra.TerraWalletProvider#canupdatefee)
- [exportPrivateKey](../wiki/@liquality.terra.TerraWalletProvider#exportprivatekey)
- [getAddress](../wiki/@liquality.terra.TerraWalletProvider#getaddress)
- [getAddresses](../wiki/@liquality.terra.TerraWalletProvider#getaddresses)
- [getBalance](../wiki/@liquality.terra.TerraWalletProvider#getbalance)
- [getChainProvider](../wiki/@liquality.terra.TerraWalletProvider#getchainprovider)
- [getConnectedNetwork](../wiki/@liquality.terra.TerraWalletProvider#getconnectednetwork)
- [getSigner](../wiki/@liquality.terra.TerraWalletProvider#getsigner)
- [getUnusedAddress](../wiki/@liquality.terra.TerraWalletProvider#getunusedaddress)
- [getUsedAddresses](../wiki/@liquality.terra.TerraWalletProvider#getusedaddresses)
- [isWalletAvailable](../wiki/@liquality.terra.TerraWalletProvider#iswalletavailable)
- [sendBatchTransaction](../wiki/@liquality.terra.TerraWalletProvider#sendbatchtransaction)
- [sendSweepTransaction](../wiki/@liquality.terra.TerraWalletProvider#sendsweeptransaction)
- [sendTransaction](../wiki/@liquality.terra.TerraWalletProvider#sendtransaction)
- [setChainProvider](../wiki/@liquality.terra.TerraWalletProvider#setchainprovider)
- [signMessage](../wiki/@liquality.terra.TerraWalletProvider#signmessage)
- [updateTransactionFee](../wiki/@liquality.terra.TerraWalletProvider#updatetransactionfee)

## Constructors

### constructor

• **new TerraWalletProvider**(`chainProvider`, `options`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `chainProvider` | [`TerraChainProvider`](../wiki/@liquality.terra.TerraChainProvider) |
| `options` | [`TerraWalletProviderOptions`](../wiki/@liquality.terra.TerraTypes.TerraWalletProviderOptions) |

#### Overrides

[default](../wiki/@liquality.terra.%3Cinternal%3E.default).[constructor](../wiki/@liquality.terra.%3Cinternal%3E.default#constructor)

#### Defined in

[terra/lib/wallet/TerraWalletProvider.ts:32](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/terra/lib/wallet/TerraWalletProvider.ts#L32)

## Properties

### chainProvider

• `Protected` **chainProvider**: [`default`](../wiki/@liquality.terra.%3Cinternal%3E.default)<`LCDClient`, [`Network`](../wiki/@liquality.terra.%3Cinternal%3E.Network)\>

#### Inherited from

[default](../wiki/@liquality.terra.%3Cinternal%3E.default).[chainProvider](../wiki/@liquality.terra.%3Cinternal%3E.default#chainprovider)

#### Defined in

client/dist/lib/Wallet.d.ts:4

___

### signer

• `Protected` **signer**: `MnemonicKey`

#### Defined in

[terra/lib/wallet/TerraWalletProvider.ts:24](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/terra/lib/wallet/TerraWalletProvider.ts#L24)

## Methods

### canUpdateFee

▸ **canUpdateFee**(): `boolean`

#### Returns

`boolean`

#### Overrides

[default](../wiki/@liquality.terra.%3Cinternal%3E.default).[canUpdateFee](../wiki/@liquality.terra.%3Cinternal%3E.default#canupdatefee)

#### Defined in

[terra/lib/wallet/TerraWalletProvider.ts:131](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/terra/lib/wallet/TerraWalletProvider.ts#L131)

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

[default](../wiki/@liquality.terra.%3Cinternal%3E.default).[exportPrivateKey](../wiki/@liquality.terra.%3Cinternal%3E.default#exportprivatekey)

#### Defined in

[terra/lib/wallet/TerraWalletProvider.ts:45](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/terra/lib/wallet/TerraWalletProvider.ts#L45)

___

### getAddress

▸ **getAddress**(): `Promise`<[`AddressType`](../wiki/@liquality.terra.%3Cinternal%3E#addresstype)\>

#### Returns

`Promise`<[`AddressType`](../wiki/@liquality.terra.%3Cinternal%3E#addresstype)\>

#### Overrides

[default](../wiki/@liquality.terra.%3Cinternal%3E.default).[getAddress](../wiki/@liquality.terra.%3Cinternal%3E.default#getaddress)

#### Defined in

[terra/lib/wallet/TerraWalletProvider.ts:54](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/terra/lib/wallet/TerraWalletProvider.ts#L54)

___

### getAddresses

▸ **getAddresses**(): `Promise`<[`Address`](../wiki/@liquality.terra.%3Cinternal%3E.Address)[]\>

Get addresses/accounts of the user.

#### Returns

`Promise`<[`Address`](../wiki/@liquality.terra.%3Cinternal%3E.Address)[]\>

#### Overrides

[default](../wiki/@liquality.terra.%3Cinternal%3E.default).[getAddresses](../wiki/@liquality.terra.%3Cinternal%3E.default#getaddresses)

#### Defined in

[terra/lib/wallet/TerraWalletProvider.ts:58](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/terra/lib/wallet/TerraWalletProvider.ts#L58)

___

### getBalance

▸ **getBalance**(`assets`): `Promise`<`BigNumber`[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `assets` | [`Asset`](../wiki/@liquality.terra.%3Cinternal%3E.Asset)[] |

#### Returns

`Promise`<`BigNumber`[]\>

#### Overrides

[default](../wiki/@liquality.terra.%3Cinternal%3E.default).[getBalance](../wiki/@liquality.terra.%3Cinternal%3E.default#getbalance)

#### Defined in

[terra/lib/wallet/TerraWalletProvider.ts:126](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/terra/lib/wallet/TerraWalletProvider.ts#L126)

___

### getChainProvider

▸ **getChainProvider**(): [`default`](../wiki/@liquality.terra.%3Cinternal%3E.default)<`LCDClient`, [`Network`](../wiki/@liquality.terra.%3Cinternal%3E.Network)\>

#### Returns

[`default`](../wiki/@liquality.terra.%3Cinternal%3E.default)<`LCDClient`, [`Network`](../wiki/@liquality.terra.%3Cinternal%3E.Network)\>

#### Inherited from

[default](../wiki/@liquality.terra.%3Cinternal%3E.default).[getChainProvider](../wiki/@liquality.terra.%3Cinternal%3E.default#getchainprovider)

#### Defined in

client/dist/lib/Wallet.d.ts:7

___

### getConnectedNetwork

▸ **getConnectedNetwork**(): `Promise`<[`TerraNetwork`](../wiki/@liquality.terra.TerraTypes.TerraNetwork)\>

Retrieve the network connected to by the wallet

#### Returns

`Promise`<[`TerraNetwork`](../wiki/@liquality.terra.TerraTypes.TerraNetwork)\>

#### Overrides

[default](../wiki/@liquality.terra.%3Cinternal%3E.default).[getConnectedNetwork](../wiki/@liquality.terra.%3Cinternal%3E.default#getconnectednetwork)

#### Defined in

[terra/lib/wallet/TerraWalletProvider.ts:89](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/terra/lib/wallet/TerraWalletProvider.ts#L89)

___

### getSigner

▸ **getSigner**(): `MnemonicKey`

#### Returns

`MnemonicKey`

#### Overrides

[default](../wiki/@liquality.terra.%3Cinternal%3E.default).[getSigner](../wiki/@liquality.terra.%3Cinternal%3E.default#getsigner)

#### Defined in

[terra/lib/wallet/TerraWalletProvider.ts:113](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/terra/lib/wallet/TerraWalletProvider.ts#L113)

___

### getUnusedAddress

▸ **getUnusedAddress**(): `Promise`<[`Address`](../wiki/@liquality.terra.%3Cinternal%3E.Address)\>

Get unused address/account of the user.

#### Returns

`Promise`<[`Address`](../wiki/@liquality.terra.%3Cinternal%3E.Address)\>

#### Overrides

[default](../wiki/@liquality.terra.%3Cinternal%3E.default).[getUnusedAddress](../wiki/@liquality.terra.%3Cinternal%3E.default#getunusedaddress)

#### Defined in

[terra/lib/wallet/TerraWalletProvider.ts:79](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/terra/lib/wallet/TerraWalletProvider.ts#L79)

___

### getUsedAddresses

▸ **getUsedAddresses**(): `Promise`<[`Address`](../wiki/@liquality.terra.%3Cinternal%3E.Address)[]\>

Get used addresses/accounts of the user.

#### Returns

`Promise`<[`Address`](../wiki/@liquality.terra.%3Cinternal%3E.Address)[]\>

#### Overrides

[default](../wiki/@liquality.terra.%3Cinternal%3E.default).[getUsedAddresses](../wiki/@liquality.terra.%3Cinternal%3E.default#getusedaddresses)

#### Defined in

[terra/lib/wallet/TerraWalletProvider.ts:75](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/terra/lib/wallet/TerraWalletProvider.ts#L75)

___

### isWalletAvailable

▸ **isWalletAvailable**(): `Promise`<`boolean`\>

Retrieve the availability status of the wallet

#### Returns

`Promise`<`boolean`\>

#### Overrides

[default](../wiki/@liquality.terra.%3Cinternal%3E.default).[isWalletAvailable](../wiki/@liquality.terra.%3Cinternal%3E.default#iswalletavailable)

#### Defined in

[terra/lib/wallet/TerraWalletProvider.ts:49](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/terra/lib/wallet/TerraWalletProvider.ts#L49)

___

### sendBatchTransaction

▸ **sendBatchTransaction**(`_txRequests`): `Promise`<[`Transaction`](../wiki/@liquality.terra.%3Cinternal%3E.Transaction)<`any`\>[]\>

Create, sign & broad a transaction with multiple outputs.

#### Parameters

| Name | Type |
| :------ | :------ |
| `_txRequests` | [`TransactionRequest`](../wiki/@liquality.terra.%3Cinternal%3E#transactionrequest)[] |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.terra.%3Cinternal%3E.Transaction)<`any`\>[]\>

#### Overrides

[default](../wiki/@liquality.terra.%3Cinternal%3E.default).[sendBatchTransaction](../wiki/@liquality.terra.%3Cinternal%3E.default#sendbatchtransaction)

#### Defined in

[terra/lib/wallet/TerraWalletProvider.ts:118](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/terra/lib/wallet/TerraWalletProvider.ts#L118)

___

### sendSweepTransaction

▸ **sendSweepTransaction**(`address`, `asset`): `Promise`<[`Transaction`](../wiki/@liquality.terra.%3Cinternal%3E.Transaction)<[`TerraTxInfo`](../wiki/@liquality.terra.TerraTypes.TerraTxInfo)\>\>

Create, sign & broadcast a sweep transaction.

#### Parameters

| Name | Type |
| :------ | :------ |
| `address` | `string` \| [`Address`](../wiki/@liquality.terra.%3Cinternal%3E.Address) |
| `asset` | [`Asset`](../wiki/@liquality.terra.%3Cinternal%3E.Asset) |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.terra.%3Cinternal%3E.Transaction)<[`TerraTxInfo`](../wiki/@liquality.terra.TerraTypes.TerraTxInfo)\>\>

#### Overrides

[default](../wiki/@liquality.terra.%3Cinternal%3E.default).[sendSweepTransaction](../wiki/@liquality.terra.%3Cinternal%3E.default#sendsweeptransaction)

#### Defined in

[terra/lib/wallet/TerraWalletProvider.ts:107](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/terra/lib/wallet/TerraWalletProvider.ts#L107)

___

### sendTransaction

▸ **sendTransaction**(`txRequest`): `Promise`<[`Transaction`](../wiki/@liquality.terra.%3Cinternal%3E.Transaction)<[`TerraTxInfo`](../wiki/@liquality.terra.TerraTypes.TerraTxInfo)\>\>

Create, sign & broadcast a transaction.

#### Parameters

| Name | Type |
| :------ | :------ |
| `txRequest` | [`TerraTxRequest`](../wiki/@liquality.terra.TerraTypes.TerraTxRequest) |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.terra.%3Cinternal%3E.Transaction)<[`TerraTxInfo`](../wiki/@liquality.terra.TerraTypes.TerraTxInfo)\>\>

#### Overrides

[default](../wiki/@liquality.terra.%3Cinternal%3E.default).[sendTransaction](../wiki/@liquality.terra.%3Cinternal%3E.default#sendtransaction)

#### Defined in

[terra/lib/wallet/TerraWalletProvider.ts:93](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/terra/lib/wallet/TerraWalletProvider.ts#L93)

___

### setChainProvider

▸ **setChainProvider**(`chainProvider`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `chainProvider` | [`default`](../wiki/@liquality.terra.%3Cinternal%3E.default)<`LCDClient`, [`Network`](../wiki/@liquality.terra.%3Cinternal%3E.Network)\> |

#### Returns

`void`

#### Inherited from

[default](../wiki/@liquality.terra.%3Cinternal%3E.default).[setChainProvider](../wiki/@liquality.terra.%3Cinternal%3E.default#setchainprovider)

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

[default](../wiki/@liquality.terra.%3Cinternal%3E.default).[signMessage](../wiki/@liquality.terra.%3Cinternal%3E.default#signmessage)

#### Defined in

[terra/lib/wallet/TerraWalletProvider.ts:84](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/terra/lib/wallet/TerraWalletProvider.ts#L84)

___

### updateTransactionFee

▸ **updateTransactionFee**(`_tx`, `_newFee`): `Promise`<[`Transaction`](../wiki/@liquality.terra.%3Cinternal%3E.Transaction)<`any`\>\>

Update the fee of a transaction.

#### Parameters

| Name | Type |
| :------ | :------ |
| `_tx` | `string` \| [`Transaction`](../wiki/@liquality.terra.%3Cinternal%3E.Transaction)<`any`\> |
| `_newFee` | [`FeeType`](../wiki/@liquality.terra.%3Cinternal%3E#feetype) |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.terra.%3Cinternal%3E.Transaction)<`any`\>\>

#### Overrides

[default](../wiki/@liquality.terra.%3Cinternal%3E.default).[updateTransactionFee](../wiki/@liquality.terra.%3Cinternal%3E.default#updatetransactionfee)

#### Defined in

[terra/lib/wallet/TerraWalletProvider.ts:122](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/terra/lib/wallet/TerraWalletProvider.ts#L122)
