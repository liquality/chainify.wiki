# Class: TerraWalletProvider

[@liquality/terra](../wiki/@liquality.terra).TerraWalletProvider

## Hierarchy

- [`Wallet`](../wiki/@liquality.terra.%3Cinternal%3E.Wallet)<`LCDClient`, `MnemonicKey`\>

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

[Wallet](../wiki/@liquality.terra.%3Cinternal%3E.Wallet).[constructor](../wiki/@liquality.terra.%3Cinternal%3E.Wallet#constructor)

#### Defined in

[terra/lib/wallet/TerraWalletProvider.ts:32](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/terra/lib/wallet/TerraWalletProvider.ts#L32)

## Properties

### chainProvider

• `Protected` **chainProvider**: [`Chain`](../wiki/@liquality.terra.%3Cinternal%3E.Chain)<`LCDClient`, [`Network`](../wiki/@liquality.terra.%3Cinternal%3E.Network)\>

#### Inherited from

[Wallet](../wiki/@liquality.terra.%3Cinternal%3E.Wallet).[chainProvider](../wiki/@liquality.terra.%3Cinternal%3E.Wallet#chainprovider)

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

[Wallet](../wiki/@liquality.terra.%3Cinternal%3E.Wallet).[canUpdateFee](../wiki/@liquality.terra.%3Cinternal%3E.Wallet#canupdatefee)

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

[Wallet](../wiki/@liquality.terra.%3Cinternal%3E.Wallet).[exportPrivateKey](../wiki/@liquality.terra.%3Cinternal%3E.Wallet#exportprivatekey)

#### Defined in

[terra/lib/wallet/TerraWalletProvider.ts:45](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/terra/lib/wallet/TerraWalletProvider.ts#L45)

___

### getAddress

▸ **getAddress**(): `Promise`<[`AddressType`](../wiki/@liquality.terra.%3Cinternal%3E#addresstype)\>

#### Returns

`Promise`<[`AddressType`](../wiki/@liquality.terra.%3Cinternal%3E#addresstype)\>

#### Overrides

[Wallet](../wiki/@liquality.terra.%3Cinternal%3E.Wallet).[getAddress](../wiki/@liquality.terra.%3Cinternal%3E.Wallet#getaddress)

#### Defined in

[terra/lib/wallet/TerraWalletProvider.ts:54](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/terra/lib/wallet/TerraWalletProvider.ts#L54)

___

### getAddresses

▸ **getAddresses**(): `Promise`<[`Address`](../wiki/@liquality.terra.%3Cinternal%3E.Address)[]\>

Get addresses/accounts of the user.

#### Returns

`Promise`<[`Address`](../wiki/@liquality.terra.%3Cinternal%3E.Address)[]\>

#### Overrides

[Wallet](../wiki/@liquality.terra.%3Cinternal%3E.Wallet).[getAddresses](../wiki/@liquality.terra.%3Cinternal%3E.Wallet#getaddresses)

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

[Wallet](../wiki/@liquality.terra.%3Cinternal%3E.Wallet).[getBalance](../wiki/@liquality.terra.%3Cinternal%3E.Wallet#getbalance)

#### Defined in

[terra/lib/wallet/TerraWalletProvider.ts:126](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/terra/lib/wallet/TerraWalletProvider.ts#L126)

___

### getChainProvider

▸ **getChainProvider**(): [`Chain`](../wiki/@liquality.terra.%3Cinternal%3E.Chain)<`LCDClient`, [`Network`](../wiki/@liquality.terra.%3Cinternal%3E.Network)\>

#### Returns

[`Chain`](../wiki/@liquality.terra.%3Cinternal%3E.Chain)<`LCDClient`, [`Network`](../wiki/@liquality.terra.%3Cinternal%3E.Network)\>

#### Inherited from

[Wallet](../wiki/@liquality.terra.%3Cinternal%3E.Wallet).[getChainProvider](../wiki/@liquality.terra.%3Cinternal%3E.Wallet#getchainprovider)

#### Defined in

client/dist/lib/Wallet.d.ts:7

___

### getConnectedNetwork

▸ **getConnectedNetwork**(): `Promise`<[`TerraNetwork`](../wiki/@liquality.terra.TerraTypes.TerraNetwork)\>

Retrieve the network connected to by the wallet

#### Returns

`Promise`<[`TerraNetwork`](../wiki/@liquality.terra.TerraTypes.TerraNetwork)\>

#### Overrides

[Wallet](../wiki/@liquality.terra.%3Cinternal%3E.Wallet).[getConnectedNetwork](../wiki/@liquality.terra.%3Cinternal%3E.Wallet#getconnectednetwork)

#### Defined in

[terra/lib/wallet/TerraWalletProvider.ts:89](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/terra/lib/wallet/TerraWalletProvider.ts#L89)

___

### getSigner

▸ **getSigner**(): `MnemonicKey`

#### Returns

`MnemonicKey`

#### Overrides

[Wallet](../wiki/@liquality.terra.%3Cinternal%3E.Wallet).[getSigner](../wiki/@liquality.terra.%3Cinternal%3E.Wallet#getsigner)

#### Defined in

[terra/lib/wallet/TerraWalletProvider.ts:113](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/terra/lib/wallet/TerraWalletProvider.ts#L113)

___

### getUnusedAddress

▸ **getUnusedAddress**(): `Promise`<[`Address`](../wiki/@liquality.terra.%3Cinternal%3E.Address)\>

Get unused address/account of the user.

#### Returns

`Promise`<[`Address`](../wiki/@liquality.terra.%3Cinternal%3E.Address)\>

#### Overrides

[Wallet](../wiki/@liquality.terra.%3Cinternal%3E.Wallet).[getUnusedAddress](../wiki/@liquality.terra.%3Cinternal%3E.Wallet#getunusedaddress)

#### Defined in

[terra/lib/wallet/TerraWalletProvider.ts:79](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/terra/lib/wallet/TerraWalletProvider.ts#L79)

___

### getUsedAddresses

▸ **getUsedAddresses**(): `Promise`<[`Address`](../wiki/@liquality.terra.%3Cinternal%3E.Address)[]\>

Get used addresses/accounts of the user.

#### Returns

`Promise`<[`Address`](../wiki/@liquality.terra.%3Cinternal%3E.Address)[]\>

#### Overrides

[Wallet](../wiki/@liquality.terra.%3Cinternal%3E.Wallet).[getUsedAddresses](../wiki/@liquality.terra.%3Cinternal%3E.Wallet#getusedaddresses)

#### Defined in

[terra/lib/wallet/TerraWalletProvider.ts:75](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/terra/lib/wallet/TerraWalletProvider.ts#L75)

___

### isWalletAvailable

▸ **isWalletAvailable**(): `Promise`<`boolean`\>

Retrieve the availability status of the wallet

#### Returns

`Promise`<`boolean`\>

#### Overrides

[Wallet](../wiki/@liquality.terra.%3Cinternal%3E.Wallet).[isWalletAvailable](../wiki/@liquality.terra.%3Cinternal%3E.Wallet#iswalletavailable)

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

[Wallet](../wiki/@liquality.terra.%3Cinternal%3E.Wallet).[sendBatchTransaction](../wiki/@liquality.terra.%3Cinternal%3E.Wallet#sendbatchtransaction)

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

[Wallet](../wiki/@liquality.terra.%3Cinternal%3E.Wallet).[sendSweepTransaction](../wiki/@liquality.terra.%3Cinternal%3E.Wallet#sendsweeptransaction)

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

[Wallet](../wiki/@liquality.terra.%3Cinternal%3E.Wallet).[sendTransaction](../wiki/@liquality.terra.%3Cinternal%3E.Wallet#sendtransaction)

#### Defined in

[terra/lib/wallet/TerraWalletProvider.ts:93](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/terra/lib/wallet/TerraWalletProvider.ts#L93)

___

### setChainProvider

▸ **setChainProvider**(`chainProvider`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `chainProvider` | [`Chain`](../wiki/@liquality.terra.%3Cinternal%3E.Chain)<`LCDClient`, [`Network`](../wiki/@liquality.terra.%3Cinternal%3E.Network)\> |

#### Returns

`void`

#### Inherited from

[Wallet](../wiki/@liquality.terra.%3Cinternal%3E.Wallet).[setChainProvider](../wiki/@liquality.terra.%3Cinternal%3E.Wallet#setchainprovider)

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

[Wallet](../wiki/@liquality.terra.%3Cinternal%3E.Wallet).[signMessage](../wiki/@liquality.terra.%3Cinternal%3E.Wallet#signmessage)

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

[Wallet](../wiki/@liquality.terra.%3Cinternal%3E.Wallet).[updateTransactionFee](../wiki/@liquality.terra.%3Cinternal%3E.Wallet#updatetransactionfee)

#### Defined in

[terra/lib/wallet/TerraWalletProvider.ts:122](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/terra/lib/wallet/TerraWalletProvider.ts#L122)
