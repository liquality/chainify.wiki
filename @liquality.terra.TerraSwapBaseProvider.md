# Class: TerraSwapBaseProvider

[@liquality/terra](../wiki/@liquality.terra).TerraSwapBaseProvider

## Hierarchy

- [`Swap`](../wiki/@liquality.terra.%3Cinternal%3E.Swap)<`LCDClient`, `MnemonicKey`, [`TerraWalletProvider`](../wiki/@liquality.terra.TerraWalletProvider)\>

  ↳ **`TerraSwapBaseProvider`**

  ↳↳ [`TerraSwapProvider`](../wiki/@liquality.terra.TerraSwapProvider)

## Table of contents

### Constructors

- [constructor](../wiki/@liquality.terra.TerraSwapBaseProvider#constructor)

### Properties

- [walletProvider](../wiki/@liquality.terra.TerraSwapBaseProvider#walletprovider)

### Methods

- [canUpdateFee](../wiki/@liquality.terra.TerraSwapBaseProvider#canupdatefee)
- [claimSwap](../wiki/@liquality.terra.TerraSwapBaseProvider#claimswap)
- [doesTransactionMatchInitiation](../wiki/@liquality.terra.TerraSwapBaseProvider#doestransactionmatchinitiation)
- [findClaimSwapTransaction](../wiki/@liquality.terra.TerraSwapBaseProvider#findclaimswaptransaction)
- [findInitiateSwapTransaction](../wiki/@liquality.terra.TerraSwapBaseProvider#findinitiateswaptransaction)
- [findRefundSwapTransaction](../wiki/@liquality.terra.TerraSwapBaseProvider#findrefundswaptransaction)
- [generateSecret](../wiki/@liquality.terra.TerraSwapBaseProvider#generatesecret)
- [getSwapSecret](../wiki/@liquality.terra.TerraSwapBaseProvider#getswapsecret)
- [getWallet](../wiki/@liquality.terra.TerraSwapBaseProvider#getwallet)
- [initiateSwap](../wiki/@liquality.terra.TerraSwapBaseProvider#initiateswap)
- [refundSwap](../wiki/@liquality.terra.TerraSwapBaseProvider#refundswap)
- [setWallet](../wiki/@liquality.terra.TerraSwapBaseProvider#setwallet)
- [updateTransactionFee](../wiki/@liquality.terra.TerraSwapBaseProvider#updatetransactionfee)
- [validateSwapParams](../wiki/@liquality.terra.TerraSwapBaseProvider#validateswapparams)
- [verifyInitiateSwapTransaction](../wiki/@liquality.terra.TerraSwapBaseProvider#verifyinitiateswaptransaction)

## Constructors

### constructor

• **new TerraSwapBaseProvider**(`walletProvider?`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `walletProvider?` | [`TerraWalletProvider`](../wiki/@liquality.terra.TerraWalletProvider) |

#### Inherited from

[Swap](../wiki/@liquality.terra.%3Cinternal%3E.Swap).[constructor](../wiki/@liquality.terra.%3Cinternal%3E.Swap#constructor)

#### Defined in

client/dist/lib/Swap.d.ts:5

## Properties

### walletProvider

• `Protected` **walletProvider**: [`TerraWalletProvider`](../wiki/@liquality.terra.TerraWalletProvider)

#### Inherited from

[Swap](../wiki/@liquality.terra.%3Cinternal%3E.Swap).[walletProvider](../wiki/@liquality.terra.%3Cinternal%3E.Swap#walletprovider)

#### Defined in

client/dist/lib/Swap.d.ts:4

## Methods

### canUpdateFee

▸ **canUpdateFee**(): `boolean`

#### Returns

`boolean`

#### Overrides

[Swap](../wiki/@liquality.terra.%3Cinternal%3E.Swap).[canUpdateFee](../wiki/@liquality.terra.%3Cinternal%3E.Swap#canupdatefee)

#### Defined in

[terra/lib/swap/TerraSwapBaseProvider.ts:87](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/terra/lib/swap/TerraSwapBaseProvider.ts#L87)

___

### claimSwap

▸ **claimSwap**(`swapParams`, `initiationTxHash`, `secret`, `fee?`): `Promise`<[`Transaction`](../wiki/@liquality.terra.%3Cinternal%3E.Transaction)<[`TerraTxInfo`](../wiki/@liquality.terra.TerraTypes.TerraTxInfo)\>\>

Claim the swap

#### Parameters

| Name | Type |
| :------ | :------ |
| `swapParams` | [`SwapParams`](../wiki/@liquality.terra.%3Cinternal%3E.SwapParams) |
| `initiationTxHash` | `string` |
| `secret` | `string` |
| `fee?` | [`FeeType`](../wiki/@liquality.terra.%3Cinternal%3E#feetype) |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.terra.%3Cinternal%3E.Transaction)<[`TerraTxInfo`](../wiki/@liquality.terra.TerraTypes.TerraTxInfo)\>\>

#### Overrides

[Swap](../wiki/@liquality.terra.%3Cinternal%3E.Swap).[claimSwap](../wiki/@liquality.terra.%3Cinternal%3E.Swap#claimswap)

#### Defined in

[terra/lib/swap/TerraSwapBaseProvider.ts:42](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/terra/lib/swap/TerraSwapBaseProvider.ts#L42)

___

### doesTransactionMatchInitiation

▸ `Protected` **doesTransactionMatchInitiation**(`swapParams`, `initTx`): `Promise`<`boolean`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `swapParams` | [`SwapParams`](../wiki/@liquality.terra.%3Cinternal%3E.SwapParams) |
| `initTx` | [`Transaction`](../wiki/@liquality.terra.%3Cinternal%3E.Transaction)<[`TerraTxInfo`](../wiki/@liquality.terra.TerraTypes.TerraTxInfo)\> |

#### Returns

`Promise`<`boolean`\>

#### Overrides

[Swap](../wiki/@liquality.terra.%3Cinternal%3E.Swap).[doesTransactionMatchInitiation](../wiki/@liquality.terra.%3Cinternal%3E.Swap#doestransactionmatchinitiation)

#### Defined in

[terra/lib/swap/TerraSwapBaseProvider.ts:73](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/terra/lib/swap/TerraSwapBaseProvider.ts#L73)

___

### findClaimSwapTransaction

▸ `Abstract` **findClaimSwapTransaction**(`_swapParams`, `_initTxHash`, `_blockNumber?`): `Promise`<[`Transaction`](../wiki/@liquality.terra.%3Cinternal%3E.Transaction)<[`TerraTxInfo`](../wiki/@liquality.terra.TerraTypes.TerraTxInfo)\>\>

Find swap claim transaction from parameters

#### Parameters

| Name | Type |
| :------ | :------ |
| `_swapParams` | [`SwapParams`](../wiki/@liquality.terra.%3Cinternal%3E.SwapParams) |
| `_initTxHash` | `string` |
| `_blockNumber?` | `number` |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.terra.%3Cinternal%3E.Transaction)<[`TerraTxInfo`](../wiki/@liquality.terra.TerraTypes.TerraTxInfo)\>\>

#### Overrides

[Swap](../wiki/@liquality.terra.%3Cinternal%3E.Swap).[findClaimSwapTransaction](../wiki/@liquality.terra.%3Cinternal%3E.Swap#findclaimswaptransaction)

#### Defined in

[terra/lib/swap/TerraSwapBaseProvider.ts:97](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/terra/lib/swap/TerraSwapBaseProvider.ts#L97)

___

### findInitiateSwapTransaction

▸ `Abstract` **findInitiateSwapTransaction**(`_swapParams`, `_blockNumber?`): `Promise`<[`Transaction`](../wiki/@liquality.terra.%3Cinternal%3E.Transaction)<[`TerraTxInfo`](../wiki/@liquality.terra.TerraTypes.TerraTxInfo)\>\>

Find swap transaction from parameters

#### Parameters

| Name | Type |
| :------ | :------ |
| `_swapParams` | [`SwapParams`](../wiki/@liquality.terra.%3Cinternal%3E.SwapParams) |
| `_blockNumber?` | `number` |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.terra.%3Cinternal%3E.Transaction)<[`TerraTxInfo`](../wiki/@liquality.terra.TerraTypes.TerraTxInfo)\>\>

#### Overrides

[Swap](../wiki/@liquality.terra.%3Cinternal%3E.Swap).[findInitiateSwapTransaction](../wiki/@liquality.terra.%3Cinternal%3E.Swap#findinitiateswaptransaction)

#### Defined in

[terra/lib/swap/TerraSwapBaseProvider.ts:95](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/terra/lib/swap/TerraSwapBaseProvider.ts#L95)

___

### findRefundSwapTransaction

▸ `Abstract` **findRefundSwapTransaction**(`_swapParams`, `_initiationTxHash`, `_blockNumber?`): `Promise`<[`Transaction`](../wiki/@liquality.terra.%3Cinternal%3E.Transaction)<[`TerraTxInfo`](../wiki/@liquality.terra.TerraTypes.TerraTxInfo)\>\>

Refund the swap

#### Parameters

| Name | Type |
| :------ | :------ |
| `_swapParams` | [`SwapParams`](../wiki/@liquality.terra.%3Cinternal%3E.SwapParams) |
| `_initiationTxHash` | `string` |
| `_blockNumber?` | `number` |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.terra.%3Cinternal%3E.Transaction)<[`TerraTxInfo`](../wiki/@liquality.terra.TerraTypes.TerraTxInfo)\>\>

#### Overrides

[Swap](../wiki/@liquality.terra.%3Cinternal%3E.Swap).[findRefundSwapTransaction](../wiki/@liquality.terra.%3Cinternal%3E.Swap#findrefundswaptransaction)

#### Defined in

[terra/lib/swap/TerraSwapBaseProvider.ts:103](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/terra/lib/swap/TerraSwapBaseProvider.ts#L103)

___

### generateSecret

▸ **generateSecret**(`message`): `Promise`<`string`\>

Generate a secret.

#### Parameters

| Name | Type |
| :------ | :------ |
| `message` | `string` |

#### Returns

`Promise`<`string`\>

#### Inherited from

[Swap](../wiki/@liquality.terra.%3Cinternal%3E.Swap).[generateSecret](../wiki/@liquality.terra.%3Cinternal%3E.Swap#generatesecret)

#### Defined in

client/dist/lib/Swap.d.ts:10

___

### getSwapSecret

▸ **getSwapSecret**(`claimTxHash`, `_initTxHash?`): `Promise`<`string`\>

Get secret from claim transaction hash.

#### Parameters

| Name | Type |
| :------ | :------ |
| `claimTxHash` | `string` |
| `_initTxHash?` | `string` |

#### Returns

`Promise`<`string`\>

#### Overrides

[Swap](../wiki/@liquality.terra.%3Cinternal%3E.Swap).[getSwapSecret](../wiki/@liquality.terra.%3Cinternal%3E.Swap#getswapsecret)

#### Defined in

[terra/lib/swap/TerraSwapBaseProvider.ts:68](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/terra/lib/swap/TerraSwapBaseProvider.ts#L68)

___

### getWallet

▸ **getWallet**(): [`TerraWalletProvider`](../wiki/@liquality.terra.TerraWalletProvider)

#### Returns

[`TerraWalletProvider`](../wiki/@liquality.terra.TerraWalletProvider)

#### Inherited from

[Swap](../wiki/@liquality.terra.%3Cinternal%3E.Swap).[getWallet](../wiki/@liquality.terra.%3Cinternal%3E.Swap#getwallet)

#### Defined in

client/dist/lib/Swap.d.ts:7

___

### initiateSwap

▸ **initiateSwap**(`swapParams`, `fee?`): `Promise`<[`Transaction`](../wiki/@liquality.terra.%3Cinternal%3E.Transaction)<[`TerraTxInfo`](../wiki/@liquality.terra.TerraTypes.TerraTxInfo)\>\>

Initiate a swap

#### Parameters

| Name | Type |
| :------ | :------ |
| `swapParams` | [`SwapParams`](../wiki/@liquality.terra.%3Cinternal%3E.SwapParams) |
| `fee?` | [`FeeType`](../wiki/@liquality.terra.%3Cinternal%3E#feetype) |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.terra.%3Cinternal%3E.Transaction)<[`TerraTxInfo`](../wiki/@liquality.terra.TerraTypes.TerraTxInfo)\>\>

#### Overrides

[Swap](../wiki/@liquality.terra.%3Cinternal%3E.Swap).[initiateSwap](../wiki/@liquality.terra.%3Cinternal%3E.Swap#initiateswap)

#### Defined in

[terra/lib/swap/TerraSwapBaseProvider.ts:11](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/terra/lib/swap/TerraSwapBaseProvider.ts#L11)

___

### refundSwap

▸ **refundSwap**(`swapParams`, `initTx`, `fee?`): `Promise`<[`Transaction`](../wiki/@liquality.terra.%3Cinternal%3E.Transaction)<[`TerraTxInfo`](../wiki/@liquality.terra.TerraTypes.TerraTxInfo)\>\>

Refund the swap

#### Parameters

| Name | Type |
| :------ | :------ |
| `swapParams` | [`SwapParams`](../wiki/@liquality.terra.%3Cinternal%3E.SwapParams) |
| `initTx` | `string` |
| `fee?` | [`FeeType`](../wiki/@liquality.terra.%3Cinternal%3E#feetype) |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.terra.%3Cinternal%3E.Transaction)<[`TerraTxInfo`](../wiki/@liquality.terra.TerraTypes.TerraTxInfo)\>\>

#### Overrides

[Swap](../wiki/@liquality.terra.%3Cinternal%3E.Swap).[refundSwap](../wiki/@liquality.terra.%3Cinternal%3E.Swap#refundswap)

#### Defined in

[terra/lib/swap/TerraSwapBaseProvider.ts:59](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/terra/lib/swap/TerraSwapBaseProvider.ts#L59)

___

### setWallet

▸ **setWallet**(`wallet`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `wallet` | [`TerraWalletProvider`](../wiki/@liquality.terra.TerraWalletProvider) |

#### Returns

`void`

#### Inherited from

[Swap](../wiki/@liquality.terra.%3Cinternal%3E.Swap).[setWallet](../wiki/@liquality.terra.%3Cinternal%3E.Swap#setwallet)

#### Defined in

client/dist/lib/Swap.d.ts:6

___

### updateTransactionFee

▸ **updateTransactionFee**(`_tx`, `_newFee`): `Promise`<[`Transaction`](../wiki/@liquality.terra.%3Cinternal%3E.Transaction)<[`TerraTxInfo`](../wiki/@liquality.terra.TerraTypes.TerraTxInfo)\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `_tx` | `string` \| [`Transaction`](../wiki/@liquality.terra.%3Cinternal%3E.Transaction)<[`TerraTxInfo`](../wiki/@liquality.terra.TerraTypes.TerraTxInfo)\> |
| `_newFee` | [`FeeType`](../wiki/@liquality.terra.%3Cinternal%3E#feetype) |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.terra.%3Cinternal%3E.Transaction)<[`TerraTxInfo`](../wiki/@liquality.terra.TerraTypes.TerraTxInfo)\>\>

#### Overrides

[Swap](../wiki/@liquality.terra.%3Cinternal%3E.Swap).[updateTransactionFee](../wiki/@liquality.terra.%3Cinternal%3E.Swap#updatetransactionfee)

#### Defined in

[terra/lib/swap/TerraSwapBaseProvider.ts:91](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/terra/lib/swap/TerraSwapBaseProvider.ts#L91)

___

### validateSwapParams

▸ **validateSwapParams**(`swapParams`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `swapParams` | [`SwapParams`](../wiki/@liquality.terra.%3Cinternal%3E.SwapParams) |

#### Returns

`void`

#### Inherited from

[Swap](../wiki/@liquality.terra.%3Cinternal%3E.Swap).[validateSwapParams](../wiki/@liquality.terra.%3Cinternal%3E.Swap#validateswapparams)

#### Defined in

client/dist/lib/Swap.d.ts:9

___

### verifyInitiateSwapTransaction

▸ **verifyInitiateSwapTransaction**(`swapParams`, `initTx`): `Promise`<`boolean`\>

Verifies that the given initiation transaction matches the given swap params

#### Parameters

| Name | Type |
| :------ | :------ |
| `swapParams` | [`SwapParams`](../wiki/@liquality.terra.%3Cinternal%3E.SwapParams) |
| `initTx` | `string` \| [`Transaction`](../wiki/@liquality.terra.%3Cinternal%3E.Transaction)<`any`\> |

#### Returns

`Promise`<`boolean`\>

#### Inherited from

[Swap](../wiki/@liquality.terra.%3Cinternal%3E.Swap).[verifyInitiateSwapTransaction](../wiki/@liquality.terra.%3Cinternal%3E.Swap#verifyinitiateswaptransaction)

#### Defined in

client/dist/lib/Swap.d.ts:8
