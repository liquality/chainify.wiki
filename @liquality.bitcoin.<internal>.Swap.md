# Class: Swap<T, S, WalletProvider\>

[@liquality/bitcoin](../wiki/@liquality.bitcoin).[<internal>](../wiki/@liquality.bitcoin.%3Cinternal%3E).Swap

## Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `T` |
| `S` | `S` |
| `WalletProvider` | extends [`Wallet`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Wallet)<`T`, `S`\> = `any` |

## Hierarchy

- **`Swap`**

  ↳ [`BitcoinSwapBaseProvider`](../wiki/@liquality.bitcoin.BitcoinSwapBaseProvider)

## Implements

- [`SwapProvider`](../wiki/@liquality.bitcoin.%3Cinternal%3E.SwapProvider)

## Table of contents

### Constructors

- [constructor](../wiki/@liquality.bitcoin.%3Cinternal%3E.Swap#constructor)

### Properties

- [walletProvider](../wiki/@liquality.bitcoin.%3Cinternal%3E.Swap#walletprovider)

### Methods

- [canUpdateFee](../wiki/@liquality.bitcoin.%3Cinternal%3E.Swap#canupdatefee)
- [claimSwap](../wiki/@liquality.bitcoin.%3Cinternal%3E.Swap#claimswap)
- [doesTransactionMatchInitiation](../wiki/@liquality.bitcoin.%3Cinternal%3E.Swap#doestransactionmatchinitiation)
- [findClaimSwapTransaction](../wiki/@liquality.bitcoin.%3Cinternal%3E.Swap#findclaimswaptransaction)
- [findInitiateSwapTransaction](../wiki/@liquality.bitcoin.%3Cinternal%3E.Swap#findinitiateswaptransaction)
- [findRefundSwapTransaction](../wiki/@liquality.bitcoin.%3Cinternal%3E.Swap#findrefundswaptransaction)
- [generateSecret](../wiki/@liquality.bitcoin.%3Cinternal%3E.Swap#generatesecret)
- [getSwapSecret](../wiki/@liquality.bitcoin.%3Cinternal%3E.Swap#getswapsecret)
- [getWallet](../wiki/@liquality.bitcoin.%3Cinternal%3E.Swap#getwallet)
- [initiateSwap](../wiki/@liquality.bitcoin.%3Cinternal%3E.Swap#initiateswap)
- [refundSwap](../wiki/@liquality.bitcoin.%3Cinternal%3E.Swap#refundswap)
- [setWallet](../wiki/@liquality.bitcoin.%3Cinternal%3E.Swap#setwallet)
- [updateTransactionFee](../wiki/@liquality.bitcoin.%3Cinternal%3E.Swap#updatetransactionfee)
- [validateSwapParams](../wiki/@liquality.bitcoin.%3Cinternal%3E.Swap#validateswapparams)
- [verifyInitiateSwapTransaction](../wiki/@liquality.bitcoin.%3Cinternal%3E.Swap#verifyinitiateswaptransaction)

## Constructors

### constructor

• **new Swap**<`T`, `S`, `WalletProvider`\>(`walletProvider?`)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `T` | `T` |
| `S` | `S` |
| `WalletProvider` | extends [`Wallet`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Wallet)<`T`, `S`, `WalletProvider`\> = `any` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `walletProvider?` | `WalletProvider` |

#### Defined in

client/dist/lib/Swap.d.ts:5

## Properties

### walletProvider

• `Protected` **walletProvider**: `WalletProvider`

#### Defined in

client/dist/lib/Swap.d.ts:4

## Methods

### canUpdateFee

▸ `Abstract` **canUpdateFee**(): `boolean`

#### Returns

`boolean`

#### Defined in

client/dist/lib/Swap.d.ts:18

___

### claimSwap

▸ `Abstract` **claimSwap**(`swapParams`, `initTx`, `secret`, `fee?`): `Promise`<[`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<`any`\>\>

Claim the swap

#### Parameters

| Name | Type |
| :------ | :------ |
| `swapParams` | [`SwapParams`](../wiki/@liquality.bitcoin.%3Cinternal%3E.SwapParams) |
| `initTx` | `string` |
| `secret` | `string` |
| `fee?` | [`FeeType`](../wiki/@liquality.bitcoin.%3Cinternal%3E#feetype) |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<`any`\>\>

#### Implementation of

[SwapProvider](../wiki/@liquality.bitcoin.%3Cinternal%3E.SwapProvider).[claimSwap](../wiki/@liquality.bitcoin.%3Cinternal%3E.SwapProvider#claimswap)

#### Defined in

client/dist/lib/Swap.d.ts:13

___

### doesTransactionMatchInitiation

▸ `Protected` `Abstract` **doesTransactionMatchInitiation**(`swapParams`, `transaction`): `boolean` \| `Promise`<`boolean`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `swapParams` | [`SwapParams`](../wiki/@liquality.bitcoin.%3Cinternal%3E.SwapParams) |
| `transaction` | [`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<`any`\> |

#### Returns

`boolean` \| `Promise`<`boolean`\>

#### Defined in

client/dist/lib/Swap.d.ts:20

___

### findClaimSwapTransaction

▸ `Abstract` **findClaimSwapTransaction**(`swapParams`, `initTxHash`, `blockNumber?`): `Promise`<[`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<`any`\>\>

Find swap claim transaction from parameters

#### Parameters

| Name | Type |
| :------ | :------ |
| `swapParams` | [`SwapParams`](../wiki/@liquality.bitcoin.%3Cinternal%3E.SwapParams) |
| `initTxHash` | `string` |
| `blockNumber?` | `number` |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<`any`\>\>

#### Implementation of

[SwapProvider](../wiki/@liquality.bitcoin.%3Cinternal%3E.SwapProvider).[findClaimSwapTransaction](../wiki/@liquality.bitcoin.%3Cinternal%3E.SwapProvider#findclaimswaptransaction)

#### Defined in

client/dist/lib/Swap.d.ts:14

___

### findInitiateSwapTransaction

▸ `Abstract` **findInitiateSwapTransaction**(`swapParams`, `_blockNumber?`): `Promise`<[`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<`any`\>\>

Find swap transaction from parameters

#### Parameters

| Name | Type |
| :------ | :------ |
| `swapParams` | [`SwapParams`](../wiki/@liquality.bitcoin.%3Cinternal%3E.SwapParams) |
| `_blockNumber?` | `number` |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<`any`\>\>

#### Implementation of

[SwapProvider](../wiki/@liquality.bitcoin.%3Cinternal%3E.SwapProvider).[findInitiateSwapTransaction](../wiki/@liquality.bitcoin.%3Cinternal%3E.SwapProvider#findinitiateswaptransaction)

#### Defined in

client/dist/lib/Swap.d.ts:12

___

### findRefundSwapTransaction

▸ `Abstract` **findRefundSwapTransaction**(`swapParams`, `initiationTxHash`, `blockNumber?`): `Promise`<[`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<`any`\>\>

Refund the swap

#### Parameters

| Name | Type |
| :------ | :------ |
| `swapParams` | [`SwapParams`](../wiki/@liquality.bitcoin.%3Cinternal%3E.SwapParams) |
| `initiationTxHash` | `string` |
| `blockNumber?` | `number` |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<`any`\>\>

#### Implementation of

[SwapProvider](../wiki/@liquality.bitcoin.%3Cinternal%3E.SwapProvider).[findRefundSwapTransaction](../wiki/@liquality.bitcoin.%3Cinternal%3E.SwapProvider#findrefundswaptransaction)

#### Defined in

client/dist/lib/Swap.d.ts:16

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

#### Implementation of

[SwapProvider](../wiki/@liquality.bitcoin.%3Cinternal%3E.SwapProvider).[generateSecret](../wiki/@liquality.bitcoin.%3Cinternal%3E.SwapProvider#generatesecret)

#### Defined in

client/dist/lib/Swap.d.ts:10

___

### getSwapSecret

▸ `Abstract` **getSwapSecret**(`claimTxHash`, `initTxHash?`): `Promise`<`string`\>

Get secret from claim transaction hash.

#### Parameters

| Name | Type |
| :------ | :------ |
| `claimTxHash` | `string` |
| `initTxHash?` | `string` |

#### Returns

`Promise`<`string`\>

#### Implementation of

[SwapProvider](../wiki/@liquality.bitcoin.%3Cinternal%3E.SwapProvider).[getSwapSecret](../wiki/@liquality.bitcoin.%3Cinternal%3E.SwapProvider#getswapsecret)

#### Defined in

client/dist/lib/Swap.d.ts:17

___

### getWallet

▸ **getWallet**(): `WalletProvider`

#### Returns

`WalletProvider`

#### Defined in

client/dist/lib/Swap.d.ts:7

___

### initiateSwap

▸ `Abstract` **initiateSwap**(`swapParams`, `fee?`): `Promise`<[`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<`any`\>\>

Initiate a swap

#### Parameters

| Name | Type |
| :------ | :------ |
| `swapParams` | [`SwapParams`](../wiki/@liquality.bitcoin.%3Cinternal%3E.SwapParams) |
| `fee?` | [`FeeType`](../wiki/@liquality.bitcoin.%3Cinternal%3E#feetype) |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<`any`\>\>

#### Implementation of

[SwapProvider](../wiki/@liquality.bitcoin.%3Cinternal%3E.SwapProvider).[initiateSwap](../wiki/@liquality.bitcoin.%3Cinternal%3E.SwapProvider#initiateswap)

#### Defined in

client/dist/lib/Swap.d.ts:11

___

### refundSwap

▸ `Abstract` **refundSwap**(`swapParams`, `initTx`, `fee?`): `Promise`<[`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<`any`\>\>

Refund the swap

#### Parameters

| Name | Type |
| :------ | :------ |
| `swapParams` | [`SwapParams`](../wiki/@liquality.bitcoin.%3Cinternal%3E.SwapParams) |
| `initTx` | `string` |
| `fee?` | [`FeeType`](../wiki/@liquality.bitcoin.%3Cinternal%3E#feetype) |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<`any`\>\>

#### Implementation of

[SwapProvider](../wiki/@liquality.bitcoin.%3Cinternal%3E.SwapProvider).[refundSwap](../wiki/@liquality.bitcoin.%3Cinternal%3E.SwapProvider#refundswap)

#### Defined in

client/dist/lib/Swap.d.ts:15

___

### setWallet

▸ **setWallet**(`wallet`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `wallet` | `WalletProvider` |

#### Returns

`void`

#### Defined in

client/dist/lib/Swap.d.ts:6

___

### updateTransactionFee

▸ `Abstract` **updateTransactionFee**(`tx`, `newFee`): `Promise`<[`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<`any`\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `tx` | `string` \| [`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<`any`\> |
| `newFee` | [`FeeType`](../wiki/@liquality.bitcoin.%3Cinternal%3E#feetype) |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<`any`\>\>

#### Defined in

client/dist/lib/Swap.d.ts:19

___

### validateSwapParams

▸ **validateSwapParams**(`swapParams`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `swapParams` | [`SwapParams`](../wiki/@liquality.bitcoin.%3Cinternal%3E.SwapParams) |

#### Returns

`void`

#### Defined in

client/dist/lib/Swap.d.ts:9

___

### verifyInitiateSwapTransaction

▸ **verifyInitiateSwapTransaction**(`swapParams`, `initTx`): `Promise`<`boolean`\>

Verifies that the given initiation transaction matches the given swap params

#### Parameters

| Name | Type |
| :------ | :------ |
| `swapParams` | [`SwapParams`](../wiki/@liquality.bitcoin.%3Cinternal%3E.SwapParams) |
| `initTx` | `string` \| [`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<`any`\> |

#### Returns

`Promise`<`boolean`\>

#### Implementation of

[SwapProvider](../wiki/@liquality.bitcoin.%3Cinternal%3E.SwapProvider).[verifyInitiateSwapTransaction](../wiki/@liquality.bitcoin.%3Cinternal%3E.SwapProvider#verifyinitiateswaptransaction)

#### Defined in

client/dist/lib/Swap.d.ts:8
