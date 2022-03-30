# Class: BitcoinBaseWalletProvider<T, S\>

[@liquality/bitcoin-ledger](../wiki/@liquality.bitcoin-ledger).[<internal>](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E).BitcoinBaseWalletProvider

## Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`BitcoinBaseChainProvider`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseChainProvider) = `any` |
| `S` | `any` |

## Hierarchy

- [`default`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.default)<`T`, `S`\>

  ↳ **`BitcoinBaseWalletProvider`**

  ↳↳ [`BitcoinLedgerProvider`](../wiki/@liquality.bitcoin-ledger.BitcoinLedgerProvider)

## Table of contents

### Constructors

- [constructor](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#constructor)

### Properties

- [\_addressType](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#_addresstype)
- [\_baseDerivationPath](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#_basederivationpath)
- [\_derivationCache](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#_derivationcache)
- [\_network](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#_network)
- [chainProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#chainprovider)

### Methods

- [\_getUsedUnusedAddresses](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#_getusedunusedaddresses)
- [\_sendTransaction](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#_sendtransaction)
- [baseDerivationNode](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#basederivationnode)
- [buildSweepTransaction](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#buildsweeptransaction)
- [buildTransaction](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#buildtransaction)
- [canUpdateFee](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#canupdatefee)
- [exportPrivateKey](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#exportprivatekey)
- [findAddress](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#findaddress)
- [getAddress](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#getaddress)
- [getAddressFromPublicKey](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#getaddressfrompublickey)
- [getAddresses](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#getaddresses)
- [getBalance](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#getbalance)
- [getChainProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#getchainprovider)
- [getConnectedNetwork](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#getconnectednetwork)
- [getDerivationCache](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#getderivationcache)
- [getDerivationPathAddress](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#getderivationpathaddress)
- [getInputsForAmount](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#getinputsforamount)
- [getPaymentVariantFromPublicKey](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#getpaymentvariantfrompublickey)
- [getSigner](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#getsigner)
- [getTotalFee](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#gettotalfee)
- [getTotalFees](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#gettotalfees)
- [getUnusedAddress](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#getunusedaddress)
- [getUsedAddresses](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#getusedaddresses)
- [getWalletAddress](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#getwalletaddress)
- [isWalletAvailable](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#iswalletavailable)
- [sendBatchTransaction](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#sendbatchtransaction)
- [sendOptionsToOutputs](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#sendoptionstooutputs)
- [sendSweepTransaction](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#sendsweeptransaction)
- [sendTransaction](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#sendtransaction)
- [setChainProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#setchainprovider)
- [signBatchP2SHTransaction](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#signbatchp2shtransaction)
- [signMessage](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#signmessage)
- [signPSBT](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#signpsbt)
- [updateTransactionFee](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#updatetransactionfee)
- [withCachedUtxos](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#withcachedutxos)

## Constructors

### constructor

• **new BitcoinBaseWalletProvider**<`T`, `S`\>(`options`, `chainProvider`)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | extends [`BitcoinBaseChainProvider`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseChainProvider)<`T`\> = `any` |
| `S` | `any` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`BitcoinWalletProviderOptions`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinWalletProviderOptions) |
| `chainProvider` | [`default`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.default)<`T`, [`Network`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Network)\> |

#### Overrides

[default](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.default).[constructor](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.default#constructor)

#### Defined in

bitcoin/dist/lib/wallet/BitcoinBaseWallet.d.ts:22

## Properties

### \_addressType

• `Protected` **\_addressType**: [`AddressType`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.AddressType)

#### Defined in

bitcoin/dist/lib/wallet/BitcoinBaseWallet.d.ts:20

___

### \_baseDerivationPath

• `Protected` **\_baseDerivationPath**: `string`

#### Defined in

bitcoin/dist/lib/wallet/BitcoinBaseWallet.d.ts:18

___

### \_derivationCache

• `Protected` **\_derivationCache**: [`DerivationCache`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E#derivationcache)

#### Defined in

bitcoin/dist/lib/wallet/BitcoinBaseWallet.d.ts:21

___

### \_network

• `Protected` **\_network**: [`BitcoinNetwork`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinNetwork)

#### Defined in

bitcoin/dist/lib/wallet/BitcoinBaseWallet.d.ts:19

___

### chainProvider

• `Protected` **chainProvider**: [`default`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.default)<`T`, [`Network`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Network)\>

#### Inherited from

[default](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.default).[chainProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.default#chainprovider)

#### Defined in

client/dist/lib/Wallet.d.ts:4

## Methods

### \_getUsedUnusedAddresses

▸ `Protected` **_getUsedUnusedAddresses**(`numAddressPerCall`, `addressType`): `Promise`<{ `unusedAddress`: { `change`: [`Address`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Address) ; `external`: [`Address`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Address)  } ; `usedAddresses`: [`Address`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Address)[]  }\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `numAddressPerCall` | `number` |
| `addressType` | [`AddressSearchType`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.AddressSearchType) |

#### Returns

`Promise`<{ `unusedAddress`: { `change`: [`Address`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Address) ; `external`: [`Address`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Address)  } ; `usedAddresses`: [`Address`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Address)[]  }\>

#### Defined in

bitcoin/dist/lib/wallet/BitcoinBaseWallet.d.ts:47

___

### \_sendTransaction

▸ `Protected` **_sendTransaction**(`transactions`, `feePerByte?`): `Promise`<[`Transaction`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Transaction)<[`Transaction`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Transaction)\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `transactions` | [`OutputTarget`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.OutputTarget)[] |
| `feePerByte?` | `number` |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Transaction)<[`Transaction`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Transaction)\>\>

#### Defined in

bitcoin/dist/lib/wallet/BitcoinBaseWallet.d.ts:43

___

### baseDerivationNode

▸ `Protected` `Abstract` **baseDerivationNode**(): `Promise`<`BIP32Interface`\>

#### Returns

`Promise`<`BIP32Interface`\>

#### Defined in

bitcoin/dist/lib/wallet/BitcoinBaseWallet.d.ts:23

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

bitcoin/dist/lib/wallet/BitcoinBaseWallet.d.ts:28

___

### buildTransaction

▸ `Protected` `Abstract` **buildTransaction**(`targets`, `feePerByte?`, `fixedInputs?`): `Promise`<{ `fee`: `number` ; `hex`: `string`  }\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `targets` | [`OutputTarget`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.OutputTarget)[] |
| `feePerByte?` | `number` |
| `fixedInputs?` | [`Input`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Input)[] |

#### Returns

`Promise`<{ `fee`: `number` ; `hex`: `string`  }\>

#### Defined in

bitcoin/dist/lib/wallet/BitcoinBaseWallet.d.ts:24

___

### canUpdateFee

▸ `Abstract` **canUpdateFee**(): `boolean`

#### Returns

`boolean`

#### Inherited from

[default](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.default).[canUpdateFee](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.default#canupdatefee)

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

[default](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.default).[exportPrivateKey](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.default#exportprivatekey)

#### Defined in

client/dist/lib/Wallet.d.ts:20

___

### findAddress

▸ `Protected` **findAddress**(`addresses`, `change?`): `Promise`<[`Address`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Address)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `addresses` | `string`[] |
| `change?` | `boolean` |

#### Returns

`Promise`<[`Address`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Address)\>

#### Defined in

bitcoin/dist/lib/wallet/BitcoinBaseWallet.d.ts:44

___

### getAddress

▸ `Abstract` **getAddress**(): `Promise`<[`AddressType`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E#addresstype)\>

#### Returns

`Promise`<[`AddressType`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E#addresstype)\>

#### Inherited from

[default](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.default).[getAddress](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.default#getaddress)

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

bitcoin/dist/lib/wallet/BitcoinBaseWallet.d.ts:63

___

### getAddresses

▸ **getAddresses**(`startingIndex?`, `numAddresses?`, `change?`): `Promise`<[`Address`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Address)[]\>

Get addresses/accounts of the user.

#### Parameters

| Name | Type |
| :------ | :------ |
| `startingIndex?` | `number` |
| `numAddresses?` | `number` |
| `change?` | `boolean` |

#### Returns

`Promise`<[`Address`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Address)[]\>

#### Overrides

[default](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.default).[getAddresses](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.default#getaddresses)

#### Defined in

bitcoin/dist/lib/wallet/BitcoinBaseWallet.d.ts:37

___

### getBalance

▸ `Abstract` **getBalance**(`assets`): `Promise`<`BigNumber`[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `assets` | [`Asset`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Asset)[] |

#### Returns

`Promise`<`BigNumber`[]\>

#### Inherited from

[default](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.default).[getBalance](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.default#getbalance)

#### Defined in

client/dist/lib/Wallet.d.ts:19

___

### getChainProvider

▸ **getChainProvider**(): [`default`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.default)<`T`, [`Network`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Network)\>

#### Returns

[`default`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.default)<`T`, [`Network`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Network)\>

#### Inherited from

[default](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.default).[getChainProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.default#getchainprovider)

#### Defined in

client/dist/lib/Wallet.d.ts:7

___

### getConnectedNetwork

▸ `Abstract` **getConnectedNetwork**(): `Promise`<[`Network`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Network)\>

Retrieve the network connected to by the wallet

#### Returns

`Promise`<[`Network`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Network)\>

#### Inherited from

[default](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.default).[getConnectedNetwork](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.default#getconnectednetwork)

#### Defined in

client/dist/lib/Wallet.d.ts:8

___

### getDerivationCache

▸ **getDerivationCache**(): [`DerivationCache`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E#derivationcache)

#### Returns

[`DerivationCache`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E#derivationcache)

#### Defined in

bitcoin/dist/lib/wallet/BitcoinBaseWallet.d.ts:34

___

### getDerivationPathAddress

▸ `Protected` **getDerivationPathAddress**(`path`): `Promise`<[`Address`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Address)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `path` | `string` |

#### Returns

`Promise`<[`Address`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Address)\>

#### Defined in

bitcoin/dist/lib/wallet/BitcoinBaseWallet.d.ts:46

___

### getInputsForAmount

▸ `Protected` **getInputsForAmount**(`_targets`, `feePerByte?`, `fixedInputs?`, `numAddressPerCall?`, `sweep?`): `Promise`<{ `change`: [`CoinSelectTarget`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E#coinselecttarget) ; `fee`: `number` ; `inputs`: [`UTXO`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.UTXO)[] ; `outputs`: [`CoinSelectTarget`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E#coinselecttarget)[]  }\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `_targets` | [`OutputTarget`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.OutputTarget)[] |
| `feePerByte?` | `number` |
| `fixedInputs?` | [`Input`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Input)[] |
| `numAddressPerCall?` | `number` |
| `sweep?` | `boolean` |

#### Returns

`Promise`<{ `change`: [`CoinSelectTarget`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E#coinselecttarget) ; `fee`: `number` ; `inputs`: [`UTXO`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.UTXO)[] ; `outputs`: [`CoinSelectTarget`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E#coinselecttarget)[]  }\>

#### Defined in

bitcoin/dist/lib/wallet/BitcoinBaseWallet.d.ts:56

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

bitcoin/dist/lib/wallet/BitcoinBaseWallet.d.ts:64

___

### getSigner

▸ `Abstract` **getSigner**(): `S`

#### Returns

`S`

#### Inherited from

[default](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.default).[getSigner](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.default#getsigner)

#### Defined in

client/dist/lib/Wallet.d.ts:9

___

### getTotalFee

▸ `Protected` **getTotalFee**(`opts`, `max`): `Promise`<`number`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `opts` | [`TransactionRequest`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E#transactionrequest) |
| `max` | `boolean` |

#### Returns

`Promise`<`number`\>

#### Defined in

bitcoin/dist/lib/wallet/BitcoinBaseWallet.d.ts:55

___

### getTotalFees

▸ **getTotalFees**(`transactions`, `max`): `Promise`<`any`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `transactions` | [`TransactionRequest`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E#transactionrequest)[] |
| `max` | `boolean` |

#### Returns

`Promise`<`any`\>

#### Defined in

bitcoin/dist/lib/wallet/BitcoinBaseWallet.d.ts:42

___

### getUnusedAddress

▸ **getUnusedAddress**(`change?`, `numAddressPerCall?`): `Promise`<[`Address`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Address)\>

Get unused address/account of the user.

#### Parameters

| Name | Type |
| :------ | :------ |
| `change?` | `boolean` |
| `numAddressPerCall?` | `number` |

#### Returns

`Promise`<[`Address`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Address)\>

#### Overrides

[default](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.default).[getUnusedAddress](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.default#getunusedaddress)

#### Defined in

bitcoin/dist/lib/wallet/BitcoinBaseWallet.d.ts:35

___

### getUsedAddresses

▸ **getUsedAddresses**(`numAddressPerCall?`): `Promise`<[`Address`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Address)[]\>

Get used addresses/accounts of the user.

#### Parameters

| Name | Type |
| :------ | :------ |
| `numAddressPerCall?` | `number` |

#### Returns

`Promise`<[`Address`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Address)[]\>

#### Overrides

[default](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.default).[getUsedAddresses](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.default#getusedaddresses)

#### Defined in

bitcoin/dist/lib/wallet/BitcoinBaseWallet.d.ts:36

___

### getWalletAddress

▸ **getWalletAddress**(`address`): `Promise`<[`Address`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Address)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `address` | `string` |

#### Returns

`Promise`<[`Address`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Address)\>

#### Defined in

bitcoin/dist/lib/wallet/BitcoinBaseWallet.d.ts:45

___

### isWalletAvailable

▸ `Abstract` **isWalletAvailable**(): `Promise`<`boolean`\>

Retrieve the availability status of the wallet

#### Returns

`Promise`<`boolean`\>

#### Inherited from

[default](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.default).[isWalletAvailable](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.default#iswalletavailable)

#### Defined in

client/dist/lib/Wallet.d.ts:21

___

### sendBatchTransaction

▸ **sendBatchTransaction**(`transactions`): `Promise`<[`Transaction`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Transaction)<[`Transaction`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Transaction)\>[]\>

Create, sign & broad a transaction with multiple outputs.

#### Parameters

| Name | Type |
| :------ | :------ |
| `transactions` | [`TransactionRequest`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E#transactionrequest)[] |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Transaction)<[`Transaction`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Transaction)\>[]\>

#### Overrides

[default](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.default).[sendBatchTransaction](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.default#sendbatchtransaction)

#### Defined in

bitcoin/dist/lib/wallet/BitcoinBaseWallet.d.ts:39

___

### sendOptionsToOutputs

▸ `Protected` **sendOptionsToOutputs**(`transactions`): [`OutputTarget`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.OutputTarget)[]

#### Parameters

| Name | Type |
| :------ | :------ |
| `transactions` | [`TransactionRequest`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E#transactionrequest)[] |

#### Returns

[`OutputTarget`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.OutputTarget)[]

#### Defined in

bitcoin/dist/lib/wallet/BitcoinBaseWallet.d.ts:62

___

### sendSweepTransaction

▸ **sendSweepTransaction**(`externalChangeAddress`, `_asset`, `feePerByte`): `Promise`<[`Transaction`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Transaction)<[`Transaction`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Transaction)\>\>

Create, sign & broadcast a sweep transaction.

#### Parameters

| Name | Type |
| :------ | :------ |
| `externalChangeAddress` | [`AddressType`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E#addresstype) |
| `_asset` | [`Asset`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Asset) |
| `feePerByte` | `number` |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Transaction)<[`Transaction`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Transaction)\>\>

#### Overrides

[default](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.default).[sendSweepTransaction](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.default#sendsweeptransaction)

#### Defined in

bitcoin/dist/lib/wallet/BitcoinBaseWallet.d.ts:40

___

### sendTransaction

▸ **sendTransaction**(`options`): `Promise`<[`Transaction`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Transaction)<[`Transaction`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Transaction)\>\>

Create, sign & broadcast a transaction.

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`TransactionRequest`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E#transactionrequest) |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Transaction)<[`Transaction`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Transaction)\>\>

#### Overrides

[default](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.default).[sendTransaction](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.default#sendtransaction)

#### Defined in

bitcoin/dist/lib/wallet/BitcoinBaseWallet.d.ts:38

___

### setChainProvider

▸ **setChainProvider**(`chainProvider`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `chainProvider` | [`default`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.default)<`T`, [`Network`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Network)\> |

#### Returns

`void`

#### Inherited from

[default](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.default).[setChainProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.default#setchainprovider)

#### Defined in

client/dist/lib/Wallet.d.ts:6

___

### signBatchP2SHTransaction

▸ `Abstract` **signBatchP2SHTransaction**(`inputs`, `addresses`, `tx`, `lockTime?`, `segwit?`): `Promise`<`Buffer`[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `inputs` | [`P2SHInput`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.P2SHInput)[] |
| `addresses` | `string` |
| `tx` | `any` |
| `lockTime?` | `number` |
| `segwit?` | `boolean` |

#### Returns

`Promise`<`Buffer`[]\>

#### Defined in

bitcoin/dist/lib/wallet/BitcoinBaseWallet.d.ts:33

___

### signMessage

▸ `Abstract` **signMessage**(`message`, `from`): `Promise`<`string`\>

Sign a message.

#### Parameters

| Name | Type |
| :------ | :------ |
| `message` | `string` |
| `from` | [`AddressType`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E#addresstype) |

#### Returns

`Promise`<`string`\>

#### Inherited from

[default](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.default).[signMessage](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.default#signmessage)

#### Defined in

client/dist/lib/Wallet.d.ts:14

___

### signPSBT

▸ `Abstract` **signPSBT**(`data`, `inputs`): `Promise`<`string`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `string` |
| `inputs` | [`PsbtInputTarget`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.PsbtInputTarget)[] |

#### Returns

`Promise`<`string`\>

#### Defined in

bitcoin/dist/lib/wallet/BitcoinBaseWallet.d.ts:32

___

### updateTransactionFee

▸ **updateTransactionFee**(`tx`, `newFeePerByte`): `Promise`<[`Transaction`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Transaction)<[`Transaction`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Transaction)\>\>

Update the fee of a transaction.

#### Parameters

| Name | Type |
| :------ | :------ |
| `tx` | `string` \| [`Transaction`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Transaction)<[`Transaction`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Transaction)\> |
| `newFeePerByte` | `number` |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Transaction)<[`Transaction`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Transaction)\>\>

#### Overrides

[default](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.default).[updateTransactionFee](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.default#updatetransactionfee)

#### Defined in

bitcoin/dist/lib/wallet/BitcoinBaseWallet.d.ts:41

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

bitcoin/dist/lib/wallet/BitcoinBaseWallet.d.ts:54
