# Class: NearSwapProvider

[@liquality/near](../wiki/@liquality.near).NearSwapProvider

## Hierarchy

- [`Swap`](../wiki/@liquality.near.%3Cinternal%3E.Swap)<`providers.JsonRpcProvider`, `InMemorySigner`\>

  ↳ **`NearSwapProvider`**

## Table of contents

### Constructors

- [constructor](../wiki/@liquality.near.NearSwapProvider#constructor)

### Properties

- [walletProvider](../wiki/@liquality.near.NearSwapProvider#walletprovider)

### Methods

- [canUpdateFee](../wiki/@liquality.near.NearSwapProvider#canupdatefee)
- [claimSwap](../wiki/@liquality.near.NearSwapProvider#claimswap)
- [doesTransactionMatchInitiation](../wiki/@liquality.near.NearSwapProvider#doestransactionmatchinitiation)
- [findClaimSwapTransaction](../wiki/@liquality.near.NearSwapProvider#findclaimswaptransaction)
- [findInitiateSwapTransaction](../wiki/@liquality.near.NearSwapProvider#findinitiateswaptransaction)
- [findRefundSwapTransaction](../wiki/@liquality.near.NearSwapProvider#findrefundswaptransaction)
- [generateSecret](../wiki/@liquality.near.NearSwapProvider#generatesecret)
- [getSwapSecret](../wiki/@liquality.near.NearSwapProvider#getswapsecret)
- [getWallet](../wiki/@liquality.near.NearSwapProvider#getwallet)
- [initiateSwap](../wiki/@liquality.near.NearSwapProvider#initiateswap)
- [refundSwap](../wiki/@liquality.near.NearSwapProvider#refundswap)
- [setWallet](../wiki/@liquality.near.NearSwapProvider#setwallet)
- [updateTransactionFee](../wiki/@liquality.near.NearSwapProvider#updatetransactionfee)
- [validateSwapParams](../wiki/@liquality.near.NearSwapProvider#validateswapparams)
- [verifyInitiateSwapTransaction](../wiki/@liquality.near.NearSwapProvider#verifyinitiateswaptransaction)

## Constructors

### constructor

• **new NearSwapProvider**(`httpConfig`, `walletProvider`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `httpConfig` | `AxiosRequestConfig`<`any`\> |
| `walletProvider` | [`Wallet`](../wiki/@liquality.near.%3Cinternal%3E.Wallet)<`JsonRpcProvider`, `InMemorySigner`\> |

#### Overrides

[Swap](../wiki/@liquality.near.%3Cinternal%3E.Swap).[constructor](../wiki/@liquality.near.%3Cinternal%3E.Swap#constructor)

#### Defined in

[near/lib/swap/NearSwapProvider.ts:14](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/near/lib/swap/NearSwapProvider.ts#L14)

## Properties

### walletProvider

• `Protected` **walletProvider**: `any`

#### Inherited from

[Swap](../wiki/@liquality.near.%3Cinternal%3E.Swap).[walletProvider](../wiki/@liquality.near.%3Cinternal%3E.Swap#walletprovider)

#### Defined in

client/dist/lib/Swap.d.ts:4

## Methods

### canUpdateFee

▸ **canUpdateFee**(): `boolean`

#### Returns

`boolean`

#### Overrides

[Swap](../wiki/@liquality.near.%3Cinternal%3E.Swap).[canUpdateFee](../wiki/@liquality.near.%3Cinternal%3E.Swap#canupdatefee)

#### Defined in

[near/lib/swap/NearSwapProvider.ts:147](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/near/lib/swap/NearSwapProvider.ts#L147)

___

### claimSwap

▸ **claimSwap**(`swapParams`, `initTxHash`, `secret`): `Promise`<[`Transaction`](../wiki/@liquality.near.%3Cinternal%3E.Transaction)<[`NearTxLog`](../wiki/@liquality.near.NearTypes.NearTxLog)\>\>

Claim the swap

#### Parameters

| Name | Type |
| :------ | :------ |
| `swapParams` | [`SwapParams`](../wiki/@liquality.near.%3Cinternal%3E.SwapParams) |
| `initTxHash` | `string` |
| `secret` | `string` |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.near.%3Cinternal%3E.Transaction)<[`NearTxLog`](../wiki/@liquality.near.NearTypes.NearTxLog)\>\>

#### Overrides

[Swap](../wiki/@liquality.near.%3Cinternal%3E.Swap).[claimSwap](../wiki/@liquality.near.%3Cinternal%3E.Swap#claimswap)

#### Defined in

[near/lib/swap/NearSwapProvider.ts:34](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/near/lib/swap/NearSwapProvider.ts#L34)

___

### doesTransactionMatchInitiation

▸ `Protected` **doesTransactionMatchInitiation**(`swapParams`, `transaction`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `swapParams` | [`SwapParams`](../wiki/@liquality.near.%3Cinternal%3E.SwapParams) |
| `transaction` | [`Transaction`](../wiki/@liquality.near.%3Cinternal%3E.Transaction)<[`NearTxLog`](../wiki/@liquality.near.NearTypes.NearTxLog)\> |

#### Returns

`boolean`

#### Overrides

[Swap](../wiki/@liquality.near.%3Cinternal%3E.Swap).[doesTransactionMatchInitiation](../wiki/@liquality.near.%3Cinternal%3E.Swap#doestransactionmatchinitiation)

#### Defined in

[near/lib/swap/NearSwapProvider.ts:94](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/near/lib/swap/NearSwapProvider.ts#L94)

___

### findClaimSwapTransaction

▸ **findClaimSwapTransaction**(`swapParams`, `initTxHash`): `Promise`<[`Transaction`](../wiki/@liquality.near.%3Cinternal%3E.Transaction)<[`NearTxLog`](../wiki/@liquality.near.NearTypes.NearTxLog)\>\>

Find swap claim transaction from parameters

#### Parameters

| Name | Type |
| :------ | :------ |
| `swapParams` | [`SwapParams`](../wiki/@liquality.near.%3Cinternal%3E.SwapParams) |
| `initTxHash` | `string` |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.near.%3Cinternal%3E.Transaction)<[`NearTxLog`](../wiki/@liquality.near.NearTypes.NearTxLog)\>\>

#### Overrides

[Swap](../wiki/@liquality.near.%3Cinternal%3E.Swap).[findClaimSwapTransaction](../wiki/@liquality.near.%3Cinternal%3E.Swap#findclaimswaptransaction)

#### Defined in

[near/lib/swap/NearSwapProvider.ts:48](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/near/lib/swap/NearSwapProvider.ts#L48)

___

### findInitiateSwapTransaction

▸ **findInitiateSwapTransaction**(`swapParams`, `_blockNumber?`): `Promise`<[`Transaction`](../wiki/@liquality.near.%3Cinternal%3E.Transaction)<[`NearTxLog`](../wiki/@liquality.near.NearTypes.NearTxLog)\>\>

Find swap transaction from parameters

#### Parameters

| Name | Type |
| :------ | :------ |
| `swapParams` | [`SwapParams`](../wiki/@liquality.near.%3Cinternal%3E.SwapParams) |
| `_blockNumber?` | `number` |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.near.%3Cinternal%3E.Transaction)<[`NearTxLog`](../wiki/@liquality.near.NearTypes.NearTxLog)\>\>

#### Overrides

[Swap](../wiki/@liquality.near.%3Cinternal%3E.Swap).[findInitiateSwapTransaction](../wiki/@liquality.near.%3Cinternal%3E.Swap#findinitiateswaptransaction)

#### Defined in

[near/lib/swap/NearSwapProvider.ts:28](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/near/lib/swap/NearSwapProvider.ts#L28)

___

### findRefundSwapTransaction

▸ **findRefundSwapTransaction**(`swapParams`, `initTxHash`): `Promise`<[`Transaction`](../wiki/@liquality.near.%3Cinternal%3E.Transaction)<[`NearTxLog`](../wiki/@liquality.near.NearTypes.NearTxLog)\>\>

Refund the swap

#### Parameters

| Name | Type |
| :------ | :------ |
| `swapParams` | [`SwapParams`](../wiki/@liquality.near.%3Cinternal%3E.SwapParams) |
| `initTxHash` | `string` |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.near.%3Cinternal%3E.Transaction)<[`NearTxLog`](../wiki/@liquality.near.NearTypes.NearTxLog)\>\>

#### Overrides

[Swap](../wiki/@liquality.near.%3Cinternal%3E.Swap).[findRefundSwapTransaction](../wiki/@liquality.near.%3Cinternal%3E.Swap#findrefundswaptransaction)

#### Defined in

[near/lib/swap/NearSwapProvider.ts:76](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/near/lib/swap/NearSwapProvider.ts#L76)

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

[Swap](../wiki/@liquality.near.%3Cinternal%3E.Swap).[generateSecret](../wiki/@liquality.near.%3Cinternal%3E.Swap#generatesecret)

#### Defined in

client/dist/lib/Swap.d.ts:10

___

### getSwapSecret

▸ **getSwapSecret**(`claimTxHash`): `Promise`<`string`\>

Get secret from claim transaction hash.

#### Parameters

| Name | Type |
| :------ | :------ |
| `claimTxHash` | `string` |

#### Returns

`Promise`<`string`\>

#### Overrides

[Swap](../wiki/@liquality.near.%3Cinternal%3E.Swap).[getSwapSecret](../wiki/@liquality.near.%3Cinternal%3E.Swap#getswapsecret)

#### Defined in

[near/lib/swap/NearSwapProvider.ts:86](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/near/lib/swap/NearSwapProvider.ts#L86)

___

### getWallet

▸ **getWallet**(): `any`

#### Returns

`any`

#### Inherited from

[Swap](../wiki/@liquality.near.%3Cinternal%3E.Swap).[getWallet](../wiki/@liquality.near.%3Cinternal%3E.Swap#getwallet)

#### Defined in

client/dist/lib/Swap.d.ts:7

___

### initiateSwap

▸ **initiateSwap**(`swapParams`): `Promise`<[`Transaction`](../wiki/@liquality.near.%3Cinternal%3E.Transaction)<[`NearTxLog`](../wiki/@liquality.near.NearTypes.NearTxLog)\>\>

Initiate a swap

#### Parameters

| Name | Type |
| :------ | :------ |
| `swapParams` | [`SwapParams`](../wiki/@liquality.near.%3Cinternal%3E.SwapParams) |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.near.%3Cinternal%3E.Transaction)<[`NearTxLog`](../wiki/@liquality.near.NearTypes.NearTxLog)\>\>

#### Overrides

[Swap](../wiki/@liquality.near.%3Cinternal%3E.Swap).[initiateSwap](../wiki/@liquality.near.%3Cinternal%3E.Swap#initiateswap)

#### Defined in

[near/lib/swap/NearSwapProvider.ts:19](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/near/lib/swap/NearSwapProvider.ts#L19)

___

### refundSwap

▸ **refundSwap**(`swapParams`, `initTxHash`): `Promise`<[`Transaction`](../wiki/@liquality.near.%3Cinternal%3E.Transaction)<[`NearTxLog`](../wiki/@liquality.near.NearTypes.NearTxLog)\>\>

Refund the swap

#### Parameters

| Name | Type |
| :------ | :------ |
| `swapParams` | [`SwapParams`](../wiki/@liquality.near.%3Cinternal%3E.SwapParams) |
| `initTxHash` | `string` |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.near.%3Cinternal%3E.Transaction)<[`NearTxLog`](../wiki/@liquality.near.NearTypes.NearTxLog)\>\>

#### Overrides

[Swap](../wiki/@liquality.near.%3Cinternal%3E.Swap).[refundSwap](../wiki/@liquality.near.%3Cinternal%3E.Swap#refundswap)

#### Defined in

[near/lib/swap/NearSwapProvider.ts:65](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/near/lib/swap/NearSwapProvider.ts#L65)

___

### setWallet

▸ **setWallet**(`wallet`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `wallet` | `any` |

#### Returns

`void`

#### Inherited from

[Swap](../wiki/@liquality.near.%3Cinternal%3E.Swap).[setWallet](../wiki/@liquality.near.%3Cinternal%3E.Swap#setwallet)

#### Defined in

client/dist/lib/Swap.d.ts:6

___

### updateTransactionFee

▸ **updateTransactionFee**(`_tx`, `_newFee`): `Promise`<[`Transaction`](../wiki/@liquality.near.%3Cinternal%3E.Transaction)<`any`\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `_tx` | `string` \| [`Transaction`](../wiki/@liquality.near.%3Cinternal%3E.Transaction)<`any`\> |
| `_newFee` | [`FeeType`](../wiki/@liquality.near.%3Cinternal%3E#feetype) |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.near.%3Cinternal%3E.Transaction)<`any`\>\>

#### Overrides

[Swap](../wiki/@liquality.near.%3Cinternal%3E.Swap).[updateTransactionFee](../wiki/@liquality.near.%3Cinternal%3E.Swap#updatetransactionfee)

#### Defined in

[near/lib/swap/NearSwapProvider.ts:151](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/near/lib/swap/NearSwapProvider.ts#L151)

___

### validateSwapParams

▸ **validateSwapParams**(`swapParams`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `swapParams` | [`SwapParams`](../wiki/@liquality.near.%3Cinternal%3E.SwapParams) |

#### Returns

`void`

#### Inherited from

[Swap](../wiki/@liquality.near.%3Cinternal%3E.Swap).[validateSwapParams](../wiki/@liquality.near.%3Cinternal%3E.Swap#validateswapparams)

#### Defined in

client/dist/lib/Swap.d.ts:9

___

### verifyInitiateSwapTransaction

▸ **verifyInitiateSwapTransaction**(`swapParams`, `initTx`): `Promise`<`boolean`\>

Verifies that the given initiation transaction matches the given swap params

#### Parameters

| Name | Type |
| :------ | :------ |
| `swapParams` | [`SwapParams`](../wiki/@liquality.near.%3Cinternal%3E.SwapParams) |
| `initTx` | `string` \| [`Transaction`](../wiki/@liquality.near.%3Cinternal%3E.Transaction)<`any`\> |

#### Returns

`Promise`<`boolean`\>

#### Inherited from

[Swap](../wiki/@liquality.near.%3Cinternal%3E.Swap).[verifyInitiateSwapTransaction](../wiki/@liquality.near.%3Cinternal%3E.Swap#verifyinitiateswaptransaction)

#### Defined in

client/dist/lib/Swap.d.ts:8
