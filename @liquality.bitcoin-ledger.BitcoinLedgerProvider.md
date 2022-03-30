# Class: BitcoinLedgerProvider

[@liquality/bitcoin-ledger](../wiki/@liquality.bitcoin-ledger).BitcoinLedgerProvider

## Hierarchy

- [`BitcoinBaseWalletProvider`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider)

  ↳ **`BitcoinLedgerProvider`**

## Table of contents

### Constructors

- [constructor](../wiki/@liquality.bitcoin-ledger.BitcoinLedgerProvider#constructor)

### Properties

- [\_addressType](../wiki/@liquality.bitcoin-ledger.BitcoinLedgerProvider#_addresstype)
- [\_baseDerivationPath](../wiki/@liquality.bitcoin-ledger.BitcoinLedgerProvider#_basederivationpath)
- [\_derivationCache](../wiki/@liquality.bitcoin-ledger.BitcoinLedgerProvider#_derivationcache)
- [\_network](../wiki/@liquality.bitcoin-ledger.BitcoinLedgerProvider#_network)
- [chainProvider](../wiki/@liquality.bitcoin-ledger.BitcoinLedgerProvider#chainprovider)

### Methods

- [\_getUsedUnusedAddresses](../wiki/@liquality.bitcoin-ledger.BitcoinLedgerProvider#_getusedunusedaddresses)
- [\_sendTransaction](../wiki/@liquality.bitcoin-ledger.BitcoinLedgerProvider#_sendtransaction)
- [baseDerivationNode](../wiki/@liquality.bitcoin-ledger.BitcoinLedgerProvider#basederivationnode)
- [buildSweepTransaction](../wiki/@liquality.bitcoin-ledger.BitcoinLedgerProvider#buildsweeptransaction)
- [buildTransaction](../wiki/@liquality.bitcoin-ledger.BitcoinLedgerProvider#buildtransaction)
- [canUpdateFee](../wiki/@liquality.bitcoin-ledger.BitcoinLedgerProvider#canupdatefee)
- [exportPrivateKey](../wiki/@liquality.bitcoin-ledger.BitcoinLedgerProvider#exportprivatekey)
- [findAddress](../wiki/@liquality.bitcoin-ledger.BitcoinLedgerProvider#findaddress)
- [getAddress](../wiki/@liquality.bitcoin-ledger.BitcoinLedgerProvider#getaddress)
- [getAddressFromPublicKey](../wiki/@liquality.bitcoin-ledger.BitcoinLedgerProvider#getaddressfrompublickey)
- [getAddresses](../wiki/@liquality.bitcoin-ledger.BitcoinLedgerProvider#getaddresses)
- [getBalance](../wiki/@liquality.bitcoin-ledger.BitcoinLedgerProvider#getbalance)
- [getChainProvider](../wiki/@liquality.bitcoin-ledger.BitcoinLedgerProvider#getchainprovider)
- [getConnectedNetwork](../wiki/@liquality.bitcoin-ledger.BitcoinLedgerProvider#getconnectednetwork)
- [getDerivationCache](../wiki/@liquality.bitcoin-ledger.BitcoinLedgerProvider#getderivationcache)
- [getDerivationPathAddress](../wiki/@liquality.bitcoin-ledger.BitcoinLedgerProvider#getderivationpathaddress)
- [getInputsForAmount](../wiki/@liquality.bitcoin-ledger.BitcoinLedgerProvider#getinputsforamount)
- [getPaymentVariantFromPublicKey](../wiki/@liquality.bitcoin-ledger.BitcoinLedgerProvider#getpaymentvariantfrompublickey)
- [getSigner](../wiki/@liquality.bitcoin-ledger.BitcoinLedgerProvider#getsigner)
- [getTotalFee](../wiki/@liquality.bitcoin-ledger.BitcoinLedgerProvider#gettotalfee)
- [getTotalFees](../wiki/@liquality.bitcoin-ledger.BitcoinLedgerProvider#gettotalfees)
- [getUnusedAddress](../wiki/@liquality.bitcoin-ledger.BitcoinLedgerProvider#getunusedaddress)
- [getUsedAddresses](../wiki/@liquality.bitcoin-ledger.BitcoinLedgerProvider#getusedaddresses)
- [getWalletAddress](../wiki/@liquality.bitcoin-ledger.BitcoinLedgerProvider#getwalletaddress)
- [isWalletAvailable](../wiki/@liquality.bitcoin-ledger.BitcoinLedgerProvider#iswalletavailable)
- [sendBatchTransaction](../wiki/@liquality.bitcoin-ledger.BitcoinLedgerProvider#sendbatchtransaction)
- [sendOptionsToOutputs](../wiki/@liquality.bitcoin-ledger.BitcoinLedgerProvider#sendoptionstooutputs)
- [sendSweepTransaction](../wiki/@liquality.bitcoin-ledger.BitcoinLedgerProvider#sendsweeptransaction)
- [sendTransaction](../wiki/@liquality.bitcoin-ledger.BitcoinLedgerProvider#sendtransaction)
- [setChainProvider](../wiki/@liquality.bitcoin-ledger.BitcoinLedgerProvider#setchainprovider)
- [signBatchP2SHTransaction](../wiki/@liquality.bitcoin-ledger.BitcoinLedgerProvider#signbatchp2shtransaction)
- [signMessage](../wiki/@liquality.bitcoin-ledger.BitcoinLedgerProvider#signmessage)
- [signPSBT](../wiki/@liquality.bitcoin-ledger.BitcoinLedgerProvider#signpsbt)
- [updateTransactionFee](../wiki/@liquality.bitcoin-ledger.BitcoinLedgerProvider#updatetransactionfee)
- [withCachedUtxos](../wiki/@liquality.bitcoin-ledger.BitcoinLedgerProvider#withcachedutxos)

## Constructors

### constructor

• **new BitcoinLedgerProvider**(`options`, `chainProvider`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`BitcoinLedgerProviderOptions`](../wiki/@liquality.bitcoin-ledger.BitcoinLedgerProviderTypes.BitcoinLedgerProviderOptions) |
| `chainProvider` | [`default`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.default)<[`BitcoinBaseChainProvider`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseChainProvider), [`Network`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Network)\> |

#### Overrides

[BitcoinBaseWalletProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider).[constructor](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#constructor)

#### Defined in

[bitcoin-ledger/lib/BitcoinLedgerProvider.ts:17](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin-ledger/lib/BitcoinLedgerProvider.ts#L17)

## Properties

### \_addressType

• `Protected` **\_addressType**: [`AddressType`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.AddressType)

#### Inherited from

[BitcoinBaseWalletProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider).[_addressType](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#_addresstype)

#### Defined in

bitcoin/dist/lib/wallet/BitcoinBaseWallet.d.ts:20

___

### \_baseDerivationPath

• `Protected` **\_baseDerivationPath**: `string`

#### Inherited from

[BitcoinBaseWalletProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider).[_baseDerivationPath](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#_basederivationpath)

#### Defined in

bitcoin/dist/lib/wallet/BitcoinBaseWallet.d.ts:18

___

### \_derivationCache

• `Protected` **\_derivationCache**: [`DerivationCache`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E#derivationcache)

#### Inherited from

[BitcoinBaseWalletProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider).[_derivationCache](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#_derivationcache)

#### Defined in

bitcoin/dist/lib/wallet/BitcoinBaseWallet.d.ts:21

___

### \_network

• `Protected` **\_network**: [`BitcoinNetwork`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinNetwork)

#### Inherited from

[BitcoinBaseWalletProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider).[_network](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#_network)

#### Defined in

bitcoin/dist/lib/wallet/BitcoinBaseWallet.d.ts:19

___

### chainProvider

• `Protected` **chainProvider**: [`default`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.default)<`any`, [`Network`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Network)\>

#### Inherited from

[BitcoinBaseWalletProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider).[chainProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#chainprovider)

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

#### Inherited from

[BitcoinBaseWalletProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider).[_getUsedUnusedAddresses](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#_getusedunusedaddresses)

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

#### Inherited from

[BitcoinBaseWalletProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider).[_sendTransaction](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#_sendtransaction)

#### Defined in

bitcoin/dist/lib/wallet/BitcoinBaseWallet.d.ts:43

___

### baseDerivationNode

▸ `Protected` **baseDerivationNode**(): `Promise`<`BIP32Interface`\>

#### Returns

`Promise`<`BIP32Interface`\>

#### Overrides

[BitcoinBaseWalletProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider).[baseDerivationNode](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#basederivationnode)

#### Defined in

[bitcoin-ledger/lib/BitcoinLedgerProvider.ts:241](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin-ledger/lib/BitcoinLedgerProvider.ts#L241)

___

### buildSweepTransaction

▸ `Protected` **buildSweepTransaction**(`_externalChangeAddress`, `_feePerByte?`): `Promise`<{ `fee`: `number` ; `hex`: `string`  }\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `_externalChangeAddress` | `string` |
| `_feePerByte?` | `number` |

#### Returns

`Promise`<{ `fee`: `number` ; `hex`: `string`  }\>

#### Overrides

[BitcoinBaseWalletProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider).[buildSweepTransaction](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#buildsweeptransaction)

#### Defined in

[bitcoin-ledger/lib/BitcoinLedgerProvider.ts:237](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin-ledger/lib/BitcoinLedgerProvider.ts#L237)

___

### buildTransaction

▸ `Protected` **buildTransaction**(`targets`, `feePerByte?`, `fixedInputs?`): `Promise`<{ `fee`: `number` ; `hex`: `string`  }\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `targets` | [`OutputTarget`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.OutputTarget)[] |
| `feePerByte?` | `number` |
| `fixedInputs?` | [`Input`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Input)[] |

#### Returns

`Promise`<{ `fee`: `number` ; `hex`: `string`  }\>

#### Overrides

[BitcoinBaseWalletProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider).[buildTransaction](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#buildtransaction)

#### Defined in

[bitcoin-ledger/lib/BitcoinLedgerProvider.ts:255](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin-ledger/lib/BitcoinLedgerProvider.ts#L255)

___

### canUpdateFee

▸ **canUpdateFee**(): `boolean`

#### Returns

`boolean`

#### Overrides

[BitcoinBaseWalletProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider).[canUpdateFee](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#canupdatefee)

#### Defined in

[bitcoin-ledger/lib/BitcoinLedgerProvider.ts:58](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin-ledger/lib/BitcoinLedgerProvider.ts#L58)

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

[BitcoinBaseWalletProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider).[exportPrivateKey](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#exportprivatekey)

#### Defined in

[bitcoin-ledger/lib/BitcoinLedgerProvider.ts:50](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin-ledger/lib/BitcoinLedgerProvider.ts#L50)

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

#### Inherited from

[BitcoinBaseWalletProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider).[findAddress](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#findaddress)

#### Defined in

bitcoin/dist/lib/wallet/BitcoinBaseWallet.d.ts:44

___

### getAddress

▸ **getAddress**(): `Promise`<[`AddressType`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E#addresstype)\>

#### Returns

`Promise`<[`AddressType`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E#addresstype)\>

#### Overrides

[BitcoinBaseWalletProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider).[getAddress](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#getaddress)

#### Defined in

[bitcoin-ledger/lib/BitcoinLedgerProvider.ts:40](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin-ledger/lib/BitcoinLedgerProvider.ts#L40)

___

### getAddressFromPublicKey

▸ `Protected` **getAddressFromPublicKey**(`publicKey`): `string`

#### Parameters

| Name | Type |
| :------ | :------ |
| `publicKey` | `Buffer` |

#### Returns

`string`

#### Inherited from

[BitcoinBaseWalletProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider).[getAddressFromPublicKey](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#getaddressfrompublickey)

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

#### Inherited from

[BitcoinBaseWalletProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider).[getAddresses](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#getaddresses)

#### Defined in

bitcoin/dist/lib/wallet/BitcoinBaseWallet.d.ts:37

___

### getBalance

▸ **getBalance**(`assets`): `Promise`<`BigNumber`[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `assets` | [`Asset`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Asset)[] |

#### Returns

`Promise`<`BigNumber`[]\>

#### Overrides

[BitcoinBaseWalletProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider).[getBalance](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#getbalance)

#### Defined in

[bitcoin-ledger/lib/BitcoinLedgerProvider.ts:45](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin-ledger/lib/BitcoinLedgerProvider.ts#L45)

___

### getChainProvider

▸ **getChainProvider**(): [`default`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.default)<`any`, [`Network`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Network)\>

#### Returns

[`default`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.default)<`any`, [`Network`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Network)\>

#### Inherited from

[BitcoinBaseWalletProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider).[getChainProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#getchainprovider)

#### Defined in

client/dist/lib/Wallet.d.ts:7

___

### getConnectedNetwork

▸ **getConnectedNetwork**(): `Promise`<[`Network`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Network)\>

Retrieve the network connected to by the wallet

#### Returns

`Promise`<[`Network`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Network)\>

#### Overrides

[BitcoinBaseWalletProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider).[getConnectedNetwork](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#getconnectednetwork)

#### Defined in

[bitcoin-ledger/lib/BitcoinLedgerProvider.ts:32](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin-ledger/lib/BitcoinLedgerProvider.ts#L32)

___

### getDerivationCache

▸ **getDerivationCache**(): [`DerivationCache`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E#derivationcache)

#### Returns

[`DerivationCache`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E#derivationcache)

#### Inherited from

[BitcoinBaseWalletProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider).[getDerivationCache](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#getderivationcache)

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

#### Inherited from

[BitcoinBaseWalletProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider).[getDerivationPathAddress](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#getderivationpathaddress)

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

#### Inherited from

[BitcoinBaseWalletProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider).[getInputsForAmount](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#getinputsforamount)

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

#### Inherited from

[BitcoinBaseWalletProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider).[getPaymentVariantFromPublicKey](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#getpaymentvariantfrompublickey)

#### Defined in

bitcoin/dist/lib/wallet/BitcoinBaseWallet.d.ts:64

___

### getSigner

▸ **getSigner**(): `Promise`<``null``\>

#### Returns

`Promise`<``null``\>

#### Overrides

[BitcoinBaseWalletProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider).[getSigner](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#getsigner)

#### Defined in

[bitcoin-ledger/lib/BitcoinLedgerProvider.ts:36](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin-ledger/lib/BitcoinLedgerProvider.ts#L36)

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

#### Inherited from

[BitcoinBaseWalletProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider).[getTotalFee](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#gettotalfee)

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

#### Inherited from

[BitcoinBaseWalletProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider).[getTotalFees](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#gettotalfees)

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

#### Inherited from

[BitcoinBaseWalletProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider).[getUnusedAddress](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#getunusedaddress)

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

#### Inherited from

[BitcoinBaseWalletProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider).[getUsedAddresses](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#getusedaddresses)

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

#### Inherited from

[BitcoinBaseWalletProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider).[getWalletAddress](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#getwalletaddress)

#### Defined in

bitcoin/dist/lib/wallet/BitcoinBaseWallet.d.ts:45

___

### isWalletAvailable

▸ **isWalletAvailable**(): `Promise`<`boolean`\>

Retrieve the availability status of the wallet

#### Returns

`Promise`<`boolean`\>

#### Overrides

[BitcoinBaseWalletProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider).[isWalletAvailable](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#iswalletavailable)

#### Defined in

[bitcoin-ledger/lib/BitcoinLedgerProvider.ts:54](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin-ledger/lib/BitcoinLedgerProvider.ts#L54)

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

#### Inherited from

[BitcoinBaseWalletProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider).[sendBatchTransaction](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#sendbatchtransaction)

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

#### Inherited from

[BitcoinBaseWalletProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider).[sendOptionsToOutputs](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#sendoptionstooutputs)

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

#### Inherited from

[BitcoinBaseWalletProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider).[sendSweepTransaction](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#sendsweeptransaction)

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

#### Inherited from

[BitcoinBaseWalletProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider).[sendTransaction](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#sendtransaction)

#### Defined in

bitcoin/dist/lib/wallet/BitcoinBaseWallet.d.ts:38

___

### setChainProvider

▸ **setChainProvider**(`chainProvider`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `chainProvider` | [`default`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.default)<`any`, [`Network`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Network)\> |

#### Returns

`void`

#### Inherited from

[BitcoinBaseWalletProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider).[setChainProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#setchainprovider)

#### Defined in

client/dist/lib/Wallet.d.ts:6

___

### signBatchP2SHTransaction

▸ **signBatchP2SHTransaction**(`inputs`, `addresses`, `tx`, `lockTime?`, `segwit?`): `Promise`<`Buffer`[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `inputs` | [{ `index`: `number` ; `inputTxHex`: `string` ; `outputScript`: `Buffer` ; `vout`: `any`  }] |
| `addresses` | `string` |
| `tx` | `any` |
| `lockTime?` | `number` |
| `segwit?` | `boolean` |

#### Returns

`Promise`<`Buffer`[]\>

#### Overrides

[BitcoinBaseWalletProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider).[signBatchP2SHTransaction](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#signbatchp2shtransaction)

#### Defined in

[bitcoin-ledger/lib/BitcoinLedgerProvider.ts:187](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin-ledger/lib/BitcoinLedgerProvider.ts#L187)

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

#### Overrides

[BitcoinBaseWalletProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider).[signMessage](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#signmessage)

#### Defined in

[bitcoin-ledger/lib/BitcoinLedgerProvider.ts:24](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin-ledger/lib/BitcoinLedgerProvider.ts#L24)

___

### signPSBT

▸ **signPSBT**(`data`, `inputs`): `Promise`<`string`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `data` | `string` |
| `inputs` | [`PsbtInputTarget`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.PsbtInputTarget)[] |

#### Returns

`Promise`<`string`\>

#### Overrides

[BitcoinBaseWalletProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider).[signPSBT](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#signpsbt)

#### Defined in

[bitcoin-ledger/lib/BitcoinLedgerProvider.ts:62](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/bitcoin-ledger/lib/BitcoinLedgerProvider.ts#L62)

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

#### Inherited from

[BitcoinBaseWalletProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider).[updateTransactionFee](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#updatetransactionfee)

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

#### Inherited from

[BitcoinBaseWalletProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider).[withCachedUtxos](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider#withcachedutxos)

#### Defined in

bitcoin/dist/lib/wallet/BitcoinBaseWallet.d.ts:54
