# Class: BitcoinBaseWalletProvider<T, S\>

[@liquality/bitcoin](../wiki/@liquality.bitcoin).BitcoinBaseWalletProvider

## Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`BitcoinBaseChainProvider`](../wiki/@liquality.bitcoin.BitcoinBaseChainProvider) = `any` |
| `S` | `any` |

## Hierarchy

- [`default`](../wiki/@liquality.bitcoin.%3Cinternal%3E.default)<`T`, `S`\>

  ↳ **`BitcoinBaseWalletProvider`**

  ↳↳ [`BitcoinHDWalletProvider`](../wiki/@liquality.bitcoin.BitcoinHDWalletProvider)

## Table of contents

### Constructors

- [constructor](../wiki/@liquality.bitcoin.BitcoinBaseWalletProvider#constructor)

### Properties

- [\_addressType](../wiki/@liquality.bitcoin.BitcoinBaseWalletProvider#_addresstype)
- [\_baseDerivationPath](../wiki/@liquality.bitcoin.BitcoinBaseWalletProvider#_basederivationpath)
- [\_derivationCache](../wiki/@liquality.bitcoin.BitcoinBaseWalletProvider#_derivationcache)
- [\_network](../wiki/@liquality.bitcoin.BitcoinBaseWalletProvider#_network)
- [chainProvider](../wiki/@liquality.bitcoin.BitcoinBaseWalletProvider#chainprovider)

### Methods

- [\_getUsedUnusedAddresses](../wiki/@liquality.bitcoin.BitcoinBaseWalletProvider#_getusedunusedaddresses)
- [\_sendTransaction](../wiki/@liquality.bitcoin.BitcoinBaseWalletProvider#_sendtransaction)
- [baseDerivationNode](../wiki/@liquality.bitcoin.BitcoinBaseWalletProvider#basederivationnode)
- [buildSweepTransaction](../wiki/@liquality.bitcoin.BitcoinBaseWalletProvider#buildsweeptransaction)
- [buildTransaction](../wiki/@liquality.bitcoin.BitcoinBaseWalletProvider#buildtransaction)
- [canUpdateFee](../wiki/@liquality.bitcoin.BitcoinBaseWalletProvider#canupdatefee)
- [exportPrivateKey](../wiki/@liquality.bitcoin.BitcoinBaseWalletProvider#exportprivatekey)
- [findAddress](../wiki/@liquality.bitcoin.BitcoinBaseWalletProvider#findaddress)
- [getAddress](../wiki/@liquality.bitcoin.BitcoinBaseWalletProvider#getaddress)
- [getAddressFromPublicKey](../wiki/@liquality.bitcoin.BitcoinBaseWalletProvider#getaddressfrompublickey)
- [getAddresses](../wiki/@liquality.bitcoin.BitcoinBaseWalletProvider#getaddresses)
- [getBalance](../wiki/@liquality.bitcoin.BitcoinBaseWalletProvider#getbalance)
- [getChainProvider](../wiki/@liquality.bitcoin.BitcoinBaseWalletProvider#getchainprovider)
- [getConnectedNetwork](../wiki/@liquality.bitcoin.BitcoinBaseWalletProvider#getconnectednetwork)
- [getDerivationCache](../wiki/@liquality.bitcoin.BitcoinBaseWalletProvider#getderivationcache)
- [getDerivationPathAddress](../wiki/@liquality.bitcoin.BitcoinBaseWalletProvider#getderivationpathaddress)
- [getInputsForAmount](../wiki/@liquality.bitcoin.BitcoinBaseWalletProvider#getinputsforamount)
- [getPaymentVariantFromPublicKey](../wiki/@liquality.bitcoin.BitcoinBaseWalletProvider#getpaymentvariantfrompublickey)
- [getSigner](../wiki/@liquality.bitcoin.BitcoinBaseWalletProvider#getsigner)
- [getTotalFee](../wiki/@liquality.bitcoin.BitcoinBaseWalletProvider#gettotalfee)
- [getTotalFees](../wiki/@liquality.bitcoin.BitcoinBaseWalletProvider#gettotalfees)
- [getUnusedAddress](../wiki/@liquality.bitcoin.BitcoinBaseWalletProvider#getunusedaddress)
- [getUsedAddresses](../wiki/@liquality.bitcoin.BitcoinBaseWalletProvider#getusedaddresses)
- [getWalletAddress](../wiki/@liquality.bitcoin.BitcoinBaseWalletProvider#getwalletaddress)
- [isWalletAvailable](../wiki/@liquality.bitcoin.BitcoinBaseWalletProvider#iswalletavailable)
- [sendBatchTransaction](../wiki/@liquality.bitcoin.BitcoinBaseWalletProvider#sendbatchtransaction)
- [sendOptionsToOutputs](../wiki/@liquality.bitcoin.BitcoinBaseWalletProvider#sendoptionstooutputs)
- [sendSweepTransaction](../wiki/@liquality.bitcoin.BitcoinBaseWalletProvider#sendsweeptransaction)
- [sendTransaction](../wiki/@liquality.bitcoin.BitcoinBaseWalletProvider#sendtransaction)
- [setChainProvider](../wiki/@liquality.bitcoin.BitcoinBaseWalletProvider#setchainprovider)
- [signBatchP2SHTransaction](../wiki/@liquality.bitcoin.BitcoinBaseWalletProvider#signbatchp2shtransaction)
- [signMessage](../wiki/@liquality.bitcoin.BitcoinBaseWalletProvider#signmessage)
- [signPSBT](../wiki/@liquality.bitcoin.BitcoinBaseWalletProvider#signpsbt)
- [updateTransactionFee](../wiki/@liquality.bitcoin.BitcoinBaseWalletProvider#updatetransactionfee)
- [withCachedUtxos](../wiki/@liquality.bitcoin.BitcoinBaseWalletProvider#withcachedutxos)

## Constructors

### constructor

• **new BitcoinBaseWalletProvider**<`T`, `S`\>(`options`, `chainProvider`)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`BitcoinBaseChainProvider`](../wiki/@liquality.bitcoin.BitcoinBaseChainProvider)<`T`\> = `any` |
| `S` | `any` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`BitcoinWalletProviderOptions`](../wiki/@liquality.bitcoin.BitcoinTypes.BitcoinWalletProviderOptions) |
| `chainProvider` | [`default`](../wiki/@liquality.bitcoin.%3Cinternal%3E.default)<`T`, [`Network`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Network)\> |

#### Overrides

[default](../wiki/@liquality.bitcoin.%3Cinternal%3E.default).[constructor](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#constructor)

#### Defined in

[bitcoin/lib/wallet/BitcoinBaseWallet.ts:39](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/wallet/BitcoinBaseWallet.ts#L39)

## Properties

### \_addressType

• `Protected` **\_addressType**: [`AddressType`](../wiki/@liquality.bitcoin.BitcoinTypes.AddressType)

#### Defined in

[bitcoin/lib/wallet/BitcoinBaseWallet.ts:36](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/wallet/BitcoinBaseWallet.ts#L36)

___

### \_baseDerivationPath

• `Protected` **\_baseDerivationPath**: `string`

#### Defined in

[bitcoin/lib/wallet/BitcoinBaseWallet.ts:34](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/wallet/BitcoinBaseWallet.ts#L34)

___

### \_derivationCache

• `Protected` **\_derivationCache**: [`DerivationCache`](../wiki/@liquality.bitcoin.%3Cinternal%3E#derivationcache)

#### Defined in

[bitcoin/lib/wallet/BitcoinBaseWallet.ts:37](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/wallet/BitcoinBaseWallet.ts#L37)

___

### \_network

• `Protected` **\_network**: [`BitcoinNetwork`](../wiki/@liquality.bitcoin.BitcoinTypes.BitcoinNetwork)

#### Defined in

[bitcoin/lib/wallet/BitcoinBaseWallet.ts:35](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/wallet/BitcoinBaseWallet.ts#L35)

___

### chainProvider

• `Protected` **chainProvider**: [`default`](../wiki/@liquality.bitcoin.%3Cinternal%3E.default)<`T`, [`Network`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Network)\>

#### Inherited from

[default](../wiki/@liquality.bitcoin.%3Cinternal%3E.default).[chainProvider](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#chainprovider)

#### Defined in

client/dist/lib/Wallet.d.ts:4

## Methods

### \_getUsedUnusedAddresses

▸ `Protected` **_getUsedUnusedAddresses**(`numAddressPerCall?`, `addressType`): `Promise`<{ `unusedAddress`: { `change`: [`Address`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Address) ; `external`: [`Address`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Address)  } = unusedAddressMap; `usedAddresses`: [`Address`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Address)[]  }\>

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `numAddressPerCall` | `number` | `100` |
| `addressType` | [`AddressSearchType`](../wiki/@liquality.bitcoin.%3Cinternal%3E.AddressSearchType) | `undefined` |

#### Returns

`Promise`<{ `unusedAddress`: { `change`: [`Address`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Address) ; `external`: [`Address`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Address)  } = unusedAddressMap; `usedAddresses`: [`Address`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Address)[]  }\>

#### Defined in

[bitcoin/lib/wallet/BitcoinBaseWallet.ts:211](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/wallet/BitcoinBaseWallet.ts#L211)

___

### \_sendTransaction

▸ `Protected` **_sendTransaction**(`transactions`, `feePerByte?`): `Promise`<[`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<[`Transaction`](../wiki/@liquality.bitcoin.BitcoinTypes.Transaction)\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `transactions` | [`OutputTarget`](../wiki/@liquality.bitcoin.BitcoinTypes.OutputTarget)[] |
| `feePerByte?` | `number` |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<[`Transaction`](../wiki/@liquality.bitcoin.BitcoinTypes.Transaction)\>\>

#### Defined in

[bitcoin/lib/wallet/BitcoinBaseWallet.ts:157](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/wallet/BitcoinBaseWallet.ts#L157)

___

### baseDerivationNode

▸ `Protected` `Abstract` **baseDerivationNode**(): `Promise`<`BIP32Interface`\>

#### Returns

`Promise`<`BIP32Interface`\>

#### Defined in

[bitcoin/lib/wallet/BitcoinBaseWallet.ts:54](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/wallet/BitcoinBaseWallet.ts#L54)

___

### buildSweepTransaction

▸ `Protected` `Abstract` **buildSweepTransaction**(`externalChangeAddress`, `feePerByte?`): `Promise`<{ `fee`: `number` ; `hex`: `string`  }\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `externalChangeAddress` | `string` |
| `feePerByte?` | `number` |

#### Returns

`Promise`<{ `fee`: `number` ; `hex`: `string`  }\>

#### Defined in

[bitcoin/lib/wallet/BitcoinBaseWallet.ts:60](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/wallet/BitcoinBaseWallet.ts#L60)

___

### buildTransaction

▸ `Protected` `Abstract` **buildTransaction**(`targets`, `feePerByte?`, `fixedInputs?`): `Promise`<{ `fee`: `number` ; `hex`: `string`  }\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `targets` | [`OutputTarget`](../wiki/@liquality.bitcoin.BitcoinTypes.OutputTarget)[] |
| `feePerByte?` | `number` |
| `fixedInputs?` | [`Input`](../wiki/@liquality.bitcoin.BitcoinTypes.Input)[] |

#### Returns

`Promise`<{ `fee`: `number` ; `hex`: `string`  }\>

#### Defined in

[bitcoin/lib/wallet/BitcoinBaseWallet.ts:55](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/wallet/BitcoinBaseWallet.ts#L55)

___

### canUpdateFee

▸ `Abstract` **canUpdateFee**(): `boolean`

#### Returns

`boolean`

#### Inherited from

[default](../wiki/@liquality.bitcoin.%3Cinternal%3E.default).[canUpdateFee](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#canupdatefee)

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

[default](../wiki/@liquality.bitcoin.%3Cinternal%3E.default).[exportPrivateKey](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#exportprivatekey)

#### Defined in

client/dist/lib/Wallet.d.ts:20

___

### findAddress

▸ `Protected` **findAddress**(`addresses`, `change?`): `Promise`<[`Address`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Address)\>

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `addresses` | `string`[] | `undefined` |
| `change` | `boolean` | `false` |

#### Returns

`Promise`<[`Address`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Address)\>

#### Defined in

[bitcoin/lib/wallet/BitcoinBaseWallet.ts:163](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/wallet/BitcoinBaseWallet.ts#L163)

___

### getAddress

▸ `Abstract` **getAddress**(): `Promise`<[`AddressType`](../wiki/@liquality.bitcoin.%3Cinternal%3E#addresstype)\>

#### Returns

`Promise`<[`AddressType`](../wiki/@liquality.bitcoin.%3Cinternal%3E#addresstype)\>

#### Inherited from

[default](../wiki/@liquality.bitcoin.%3Cinternal%3E.default).[getAddress](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#getaddress)

#### Defined in

client/dist/lib/Wallet.d.ts:10

___

### getAddressFromPublicKey

▸ `Protected` **getAddressFromPublicKey**(`publicKey`): `string`

#### Parameters

| Name | Type |
| :------ | :------ |
| `publicKey` | `Buffer` |

#### Returns

`string`

#### Defined in

[bitcoin/lib/wallet/BitcoinBaseWallet.ts:464](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/wallet/BitcoinBaseWallet.ts#L464)

___

### getAddresses

▸ **getAddresses**(`startingIndex?`, `numAddresses?`, `change?`): `Promise`<[`Address`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Address)[]\>

Get addresses/accounts of the user.

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `startingIndex` | `number` | `0` |
| `numAddresses` | `number` | `1` |
| `change` | `boolean` | `false` |

#### Returns

`Promise`<[`Address`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Address)[]\>

#### Overrides

[default](../wiki/@liquality.bitcoin.%3Cinternal%3E.default).[getAddresses](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#getaddresses)

#### Defined in

[bitcoin/lib/wallet/BitcoinBaseWallet.ts:86](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/wallet/BitcoinBaseWallet.ts#L86)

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

[default](../wiki/@liquality.bitcoin.%3Cinternal%3E.default).[getBalance](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#getbalance)

#### Defined in

client/dist/lib/Wallet.d.ts:19

___

### getChainProvider

▸ **getChainProvider**(): [`default`](../wiki/@liquality.bitcoin.%3Cinternal%3E.default)<`T`, [`Network`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Network)\>

#### Returns

[`default`](../wiki/@liquality.bitcoin.%3Cinternal%3E.default)<`T`, [`Network`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Network)\>

#### Inherited from

[default](../wiki/@liquality.bitcoin.%3Cinternal%3E.default).[getChainProvider](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#getchainprovider)

#### Defined in

client/dist/lib/Wallet.d.ts:7

___

### getConnectedNetwork

▸ `Abstract` **getConnectedNetwork**(): `Promise`<[`Network`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Network)\>

Retrieve the network connected to by the wallet

#### Returns

`Promise`<[`Network`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Network)\>

#### Inherited from

[default](../wiki/@liquality.bitcoin.%3Cinternal%3E.default).[getConnectedNetwork](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#getconnectednetwork)

#### Defined in

client/dist/lib/Wallet.d.ts:8

___

### getDerivationCache

▸ **getDerivationCache**(): [`DerivationCache`](../wiki/@liquality.bitcoin.%3Cinternal%3E#derivationcache)

#### Returns

[`DerivationCache`](../wiki/@liquality.bitcoin.%3Cinternal%3E#derivationcache)

#### Defined in

[bitcoin/lib/wallet/BitcoinBaseWallet.ts:70](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/wallet/BitcoinBaseWallet.ts#L70)

___

### getDerivationPathAddress

▸ `Protected` **getDerivationPathAddress**(`path`): `Promise`<[`Address`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Address)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `path` | `string` |

#### Returns

`Promise`<[`Address`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Address)\>

#### Defined in

[bitcoin/lib/wallet/BitcoinBaseWallet.ts:192](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/wallet/BitcoinBaseWallet.ts#L192)

___

### getInputsForAmount

▸ `Protected` **getInputsForAmount**(`_targets`, `feePerByte?`, `fixedInputs?`, `numAddressPerCall?`, `sweep?`): `Promise`<{ `change`: [`CoinSelectTarget`](../wiki/@liquality.bitcoin.BitcoinUtils#coinselecttarget) ; `fee`: `number` ; `inputs`: [`UTXO`](../wiki/@liquality.bitcoin.BitcoinTypes.UTXO)[] ; `outputs`: [`CoinSelectTarget`](../wiki/@liquality.bitcoin.BitcoinUtils#coinselecttarget)[]  }\>

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `_targets` | [`OutputTarget`](../wiki/@liquality.bitcoin.BitcoinTypes.OutputTarget)[] | `undefined` |
| `feePerByte?` | `number` | `undefined` |
| `fixedInputs` | [`Input`](../wiki/@liquality.bitcoin.BitcoinTypes.Input)[] | `[]` |
| `numAddressPerCall` | `number` | `100` |
| `sweep` | `boolean` | `false` |

#### Returns

`Promise`<{ `change`: [`CoinSelectTarget`](../wiki/@liquality.bitcoin.BitcoinUtils#coinselecttarget) ; `fee`: `number` ; `inputs`: [`UTXO`](../wiki/@liquality.bitcoin.BitcoinTypes.UTXO)[] ; `outputs`: [`CoinSelectTarget`](../wiki/@liquality.bitcoin.BitcoinUtils#coinselecttarget)[]  }\>

#### Defined in

[bitcoin/lib/wallet/BitcoinBaseWallet.ts:317](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/wallet/BitcoinBaseWallet.ts#L317)

___

### getPaymentVariantFromPublicKey

▸ `Protected` **getPaymentVariantFromPublicKey**(`publicKey`): `Payment`

#### Parameters

| Name | Type |
| :------ | :------ |
| `publicKey` | `Buffer` |

#### Returns

`Payment`

#### Defined in

[bitcoin/lib/wallet/BitcoinBaseWallet.ts:468](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/wallet/BitcoinBaseWallet.ts#L468)

___

### getSigner

▸ `Abstract` **getSigner**(): `S`

#### Returns

`S`

#### Inherited from

[default](../wiki/@liquality.bitcoin.%3Cinternal%3E.default).[getSigner](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#getsigner)

#### Defined in

client/dist/lib/Wallet.d.ts:9

___

### getTotalFee

▸ `Protected` **getTotalFee**(`opts`, `max`): `Promise`<`number`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `opts` | [`TransactionRequest`](../wiki/@liquality.bitcoin.%3Cinternal%3E#transactionrequest) |
| `max` | `boolean` |

#### Returns

`Promise`<`number`\>

#### Defined in

[bitcoin/lib/wallet/BitcoinBaseWallet.ts:300](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/wallet/BitcoinBaseWallet.ts#L300)

___

### getTotalFees

▸ **getTotalFees**(`transactions`, `max`): `Promise`<`any`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `transactions` | [`TransactionRequest`](../wiki/@liquality.bitcoin.%3Cinternal%3E#transactionrequest)[] |
| `max` | `boolean` |

#### Returns

`Promise`<`any`\>

#### Defined in

[bitcoin/lib/wallet/BitcoinBaseWallet.ts:145](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/wallet/BitcoinBaseWallet.ts#L145)

___

### getUnusedAddress

▸ **getUnusedAddress**(`change?`, `numAddressPerCall?`): `Promise`<[`Address`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Address)\>

Get unused address/account of the user.

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `change` | `boolean` | `false` |
| `numAddressPerCall` | `number` | `100` |

#### Returns

`Promise`<[`Address`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Address)\>

#### Overrides

[default](../wiki/@liquality.bitcoin.%3Cinternal%3E.default).[getUnusedAddress](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#getunusedaddress)

#### Defined in

[bitcoin/lib/wallet/BitcoinBaseWallet.ts:74](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/wallet/BitcoinBaseWallet.ts#L74)

___

### getUsedAddresses

▸ **getUsedAddresses**(`numAddressPerCall?`): `Promise`<[`Address`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Address)[]\>

Get used addresses/accounts of the user.

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `numAddressPerCall` | `number` | `100` |

#### Returns

`Promise`<[`Address`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Address)[]\>

#### Overrides

[default](../wiki/@liquality.bitcoin.%3Cinternal%3E.default).[getUsedAddresses](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#getusedaddresses)

#### Defined in

[bitcoin/lib/wallet/BitcoinBaseWallet.ts:80](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/wallet/BitcoinBaseWallet.ts#L80)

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

[bitcoin/lib/wallet/BitcoinBaseWallet.ts:178](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/wallet/BitcoinBaseWallet.ts#L178)

___

### isWalletAvailable

▸ `Abstract` **isWalletAvailable**(): `Promise`<`boolean`\>

Retrieve the availability status of the wallet

#### Returns

`Promise`<`boolean`\>

#### Inherited from

[default](../wiki/@liquality.bitcoin.%3Cinternal%3E.default).[isWalletAvailable](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#iswalletavailable)

#### Defined in

client/dist/lib/Wallet.d.ts:21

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

#### Overrides

[default](../wiki/@liquality.bitcoin.%3Cinternal%3E.default).[sendBatchTransaction](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#sendbatchtransaction)

#### Defined in

[bitcoin/lib/wallet/BitcoinBaseWallet.ts:111](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/wallet/BitcoinBaseWallet.ts#L111)

___

### sendOptionsToOutputs

▸ `Protected` **sendOptionsToOutputs**(`transactions`): [`OutputTarget`](../wiki/@liquality.bitcoin.BitcoinTypes.OutputTarget)[]

#### Parameters

| Name | Type |
| :------ | :------ |
| `transactions` | [`TransactionRequest`](../wiki/@liquality.bitcoin.%3Cinternal%3E#transactionrequest)[] |

#### Returns

[`OutputTarget`](../wiki/@liquality.bitcoin.BitcoinTypes.OutputTarget)[]

#### Defined in

[bitcoin/lib/wallet/BitcoinBaseWallet.ts:441](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/wallet/BitcoinBaseWallet.ts#L441)

___

### sendSweepTransaction

▸ **sendSweepTransaction**(`externalChangeAddress`, `_asset`, `feePerByte`): `Promise`<[`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<[`Transaction`](../wiki/@liquality.bitcoin.BitcoinTypes.Transaction)\>\>

Create, sign & broadcast a sweep transaction.

#### Parameters

| Name | Type |
| :------ | :------ |
| `externalChangeAddress` | [`AddressType`](../wiki/@liquality.bitcoin.%3Cinternal%3E#addresstype) |
| `_asset` | [`Asset`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Asset) |
| `feePerByte` | `number` |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<[`Transaction`](../wiki/@liquality.bitcoin.BitcoinTypes.Transaction)\>\>

#### Overrides

[default](../wiki/@liquality.bitcoin.%3Cinternal%3E.default).[sendSweepTransaction](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#sendsweeptransaction)

#### Defined in

[bitcoin/lib/wallet/BitcoinBaseWallet.ts:115](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/wallet/BitcoinBaseWallet.ts#L115)

___

### sendTransaction

▸ **sendTransaction**(`options`): `Promise`<[`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<[`Transaction`](../wiki/@liquality.bitcoin.BitcoinTypes.Transaction)\>\>

Create, sign & broadcast a transaction.

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`TransactionRequest`](../wiki/@liquality.bitcoin.%3Cinternal%3E#transactionrequest) |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<[`Transaction`](../wiki/@liquality.bitcoin.BitcoinTypes.Transaction)\>\>

#### Overrides

[default](../wiki/@liquality.bitcoin.%3Cinternal%3E.default).[sendTransaction](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#sendtransaction)

#### Defined in

[bitcoin/lib/wallet/BitcoinBaseWallet.ts:107](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/wallet/BitcoinBaseWallet.ts#L107)

___

### setChainProvider

▸ **setChainProvider**(`chainProvider`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `chainProvider` | [`default`](../wiki/@liquality.bitcoin.%3Cinternal%3E.default)<`T`, [`Network`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Network)\> |

#### Returns

`void`

#### Inherited from

[default](../wiki/@liquality.bitcoin.%3Cinternal%3E.default).[setChainProvider](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#setchainprovider)

#### Defined in

client/dist/lib/Wallet.d.ts:6

___

### signBatchP2SHTransaction

▸ `Abstract` **signBatchP2SHTransaction**(`inputs`, `addresses`, `tx`, `lockTime?`, `segwit?`): `Promise`<`Buffer`[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `inputs` | [`P2SHInput`](../wiki/@liquality.bitcoin.BitcoinTypes.P2SHInput)[] |
| `addresses` | `string` |
| `tx` | `any` |
| `lockTime?` | `number` |
| `segwit?` | `boolean` |

#### Returns

`Promise`<`Buffer`[]\>

#### Defined in

[bitcoin/lib/wallet/BitcoinBaseWallet.ts:62](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/wallet/BitcoinBaseWallet.ts#L62)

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

[default](../wiki/@liquality.bitcoin.%3Cinternal%3E.default).[signMessage](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#signmessage)

#### Defined in

client/dist/lib/Wallet.d.ts:14

___

### signPSBT

▸ `Abstract` **signPSBT**(`data`, `inputs`): `Promise`<`string`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `string` |
| `inputs` | [`PsbtInputTarget`](../wiki/@liquality.bitcoin.BitcoinTypes.PsbtInputTarget)[] |

#### Returns

`Promise`<`string`\>

#### Defined in

[bitcoin/lib/wallet/BitcoinBaseWallet.ts:61](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/wallet/BitcoinBaseWallet.ts#L61)

___

### updateTransactionFee

▸ **updateTransactionFee**(`tx`, `newFeePerByte`): `Promise`<[`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<[`Transaction`](../wiki/@liquality.bitcoin.BitcoinTypes.Transaction)\>\>

Update the fee of a transaction.

#### Parameters

| Name | Type |
| :------ | :------ |
| `tx` | `string` \| [`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<[`Transaction`](../wiki/@liquality.bitcoin.BitcoinTypes.Transaction)\> |
| `newFeePerByte` | `number` |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<[`Transaction`](../wiki/@liquality.bitcoin.BitcoinTypes.Transaction)\>\>

#### Overrides

[default](../wiki/@liquality.bitcoin.%3Cinternal%3E.default).[updateTransactionFee](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#updatetransactionfee)

#### Defined in

[bitcoin/lib/wallet/BitcoinBaseWallet.ts:121](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/wallet/BitcoinBaseWallet.ts#L121)

___

### withCachedUtxos

▸ `Protected` **withCachedUtxos**(`func`): `Promise`<`any`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `func` | () => `any` |

#### Returns

`Promise`<`any`\>

#### Defined in

[bitcoin/lib/wallet/BitcoinBaseWallet.ts:280](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin/lib/wallet/BitcoinBaseWallet.ts#L280)
