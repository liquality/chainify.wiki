# Class: EvmBaseSwapProvider

[@liquality/evm](../wiki/@liquality.evm).EvmBaseSwapProvider

## Hierarchy

- [`default`](../wiki/@liquality.evm.%3Cinternal%3E.default)<`BaseProvider`, `Signer`\>

  ↳ **`EvmBaseSwapProvider`**

  ↳↳ [`EvmSwapProvider`](../wiki/@liquality.evm.EvmSwapProvider)

## Table of contents

### Constructors

- [constructor](../wiki/@liquality.evm.EvmBaseSwapProvider#constructor)

### Properties

- [contract](../wiki/@liquality.evm.EvmBaseSwapProvider#contract)
- [swapOptions](../wiki/@liquality.evm.EvmBaseSwapProvider#swapoptions)
- [walletProvider](../wiki/@liquality.evm.EvmBaseSwapProvider#walletprovider)

### Methods

- [canUpdateFee](../wiki/@liquality.evm.EvmBaseSwapProvider#canupdatefee)
- [claimSwap](../wiki/@liquality.evm.EvmBaseSwapProvider#claimswap)
- [doesTransactionMatchInitiation](../wiki/@liquality.evm.EvmBaseSwapProvider#doestransactionmatchinitiation)
- [findClaimSwapTransaction](../wiki/@liquality.evm.EvmBaseSwapProvider#findclaimswaptransaction)
- [findInitiateSwapTransaction](../wiki/@liquality.evm.EvmBaseSwapProvider#findinitiateswaptransaction)
- [findRefundSwapTransaction](../wiki/@liquality.evm.EvmBaseSwapProvider#findrefundswaptransaction)
- [generateSecret](../wiki/@liquality.evm.EvmBaseSwapProvider#generatesecret)
- [getSwapSecret](../wiki/@liquality.evm.EvmBaseSwapProvider#getswapsecret)
- [getWallet](../wiki/@liquality.evm.EvmBaseSwapProvider#getwallet)
- [initiateSwap](../wiki/@liquality.evm.EvmBaseSwapProvider#initiateswap)
- [refundSwap](../wiki/@liquality.evm.EvmBaseSwapProvider#refundswap)
- [setWallet](../wiki/@liquality.evm.EvmBaseSwapProvider#setwallet)
- [tryParseLog](../wiki/@liquality.evm.EvmBaseSwapProvider#tryparselog)
- [updateTransactionFee](../wiki/@liquality.evm.EvmBaseSwapProvider#updatetransactionfee)
- [validateSwapParams](../wiki/@liquality.evm.EvmBaseSwapProvider#validateswapparams)
- [verifyInitiateSwapTransaction](../wiki/@liquality.evm.EvmBaseSwapProvider#verifyinitiateswaptransaction)

## Constructors

### constructor

• **new EvmBaseSwapProvider**(`swapOptions`, `walletProvider?`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `swapOptions` | [`EvmSwapOptions`](../wiki/@liquality.evm.EvmTypes.EvmSwapOptions) |
| `walletProvider?` | [`EvmBaseWalletProvider`](../wiki/@liquality.evm.EvmBaseWalletProvider)<`BaseProvider`, `Signer`\> |

#### Overrides

[default](../wiki/@liquality.evm.%3Cinternal%3E.default).[constructor](../wiki/@liquality.evm.%3Cinternal%3E.default#constructor)

#### Defined in

[evm/lib/swap/EvmBaseSwapProvider.ts:19](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/evm/lib/swap/EvmBaseSwapProvider.ts#L19)

## Properties

### contract

• `Protected` **contract**: [`LiqualityHTLC`](../wiki/@liquality.evm.%3Cinternal%3E.LiqualityHTLC)

#### Defined in

[evm/lib/swap/EvmBaseSwapProvider.ts:16](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/evm/lib/swap/EvmBaseSwapProvider.ts#L16)

___

### swapOptions

• `Protected` **swapOptions**: [`EvmSwapOptions`](../wiki/@liquality.evm.EvmTypes.EvmSwapOptions)

#### Defined in

[evm/lib/swap/EvmBaseSwapProvider.ts:17](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/evm/lib/swap/EvmBaseSwapProvider.ts#L17)

___

### walletProvider

• `Protected` **walletProvider**: [`EvmBaseWalletProvider`](../wiki/@liquality.evm.EvmBaseWalletProvider)<`BaseProvider`, `Signer`\>

#### Overrides

[default](../wiki/@liquality.evm.%3Cinternal%3E.default).[walletProvider](../wiki/@liquality.evm.%3Cinternal%3E.default#walletprovider)

#### Defined in

[evm/lib/swap/EvmBaseSwapProvider.ts:15](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/evm/lib/swap/EvmBaseSwapProvider.ts#L15)

## Methods

### canUpdateFee

▸ **canUpdateFee**(): `boolean`

#### Returns

`boolean`

#### Overrides

[default](../wiki/@liquality.evm.%3Cinternal%3E.default).[canUpdateFee](../wiki/@liquality.evm.%3Cinternal%3E.default#canupdatefee)

#### Defined in

[evm/lib/swap/EvmBaseSwapProvider.ts:136](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/evm/lib/swap/EvmBaseSwapProvider.ts#L136)

___

### claimSwap

▸ **claimSwap**(`swapParams`, `initTxHash`, `secret`, `fee`): `Promise`<[`Transaction`](../wiki/@liquality.evm.%3Cinternal%3E.Transaction)<`TransactionResponse`\>\>

Claim the swap

#### Parameters

| Name | Type |
| :------ | :------ |
| `swapParams` | [`SwapParams`](../wiki/@liquality.evm.%3Cinternal%3E.SwapParams) |
| `initTxHash` | `string` |
| `secret` | `string` |
| `fee` | [`FeeType`](../wiki/@liquality.evm.%3Cinternal%3E#feetype) |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.evm.%3Cinternal%3E.Transaction)<`TransactionResponse`\>\>

#### Overrides

[default](../wiki/@liquality.evm.%3Cinternal%3E.default).[claimSwap](../wiki/@liquality.evm.%3Cinternal%3E.default#claimswap)

#### Defined in

[evm/lib/swap/EvmBaseSwapProvider.ts:50](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/evm/lib/swap/EvmBaseSwapProvider.ts#L50)

___

### doesTransactionMatchInitiation

▸ `Protected` **doesTransactionMatchInitiation**(`swapParams`, `transaction`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `swapParams` | [`SwapParams`](../wiki/@liquality.evm.%3Cinternal%3E.SwapParams) |
| `transaction` | [`Transaction`](../wiki/@liquality.evm.%3Cinternal%3E.Transaction)<[`InitiateEvent`](../wiki/@liquality.evm.%3Cinternal%3E#initiateevent)\> |

#### Returns

`boolean`

#### Overrides

[default](../wiki/@liquality.evm.%3Cinternal%3E.default).[doesTransactionMatchInitiation](../wiki/@liquality.evm.%3Cinternal%3E.default#doestransactionmatchinitiation)

#### Defined in

[evm/lib/swap/EvmBaseSwapProvider.ts:93](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/evm/lib/swap/EvmBaseSwapProvider.ts#L93)

___

### findClaimSwapTransaction

▸ `Abstract` **findClaimSwapTransaction**(`swapParams`, `initTxHash`, `_blockNumber?`): `Promise`<[`Transaction`](../wiki/@liquality.evm.%3Cinternal%3E.Transaction)<[`ClaimEvent`](../wiki/@liquality.evm.%3Cinternal%3E#claimevent)\>\>

Find swap claim transaction from parameters

#### Parameters

| Name | Type |
| :------ | :------ |
| `swapParams` | [`SwapParams`](../wiki/@liquality.evm.%3Cinternal%3E.SwapParams) |
| `initTxHash` | `string` |
| `_blockNumber?` | `number` |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.evm.%3Cinternal%3E.Transaction)<[`ClaimEvent`](../wiki/@liquality.evm.%3Cinternal%3E#claimevent)\>\>

#### Overrides

[default](../wiki/@liquality.evm.%3Cinternal%3E.default).[findClaimSwapTransaction](../wiki/@liquality.evm.%3Cinternal%3E.default#findclaimswaptransaction)

#### Defined in

[evm/lib/swap/EvmBaseSwapProvider.ts:160](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/evm/lib/swap/EvmBaseSwapProvider.ts#L160)

___

### findInitiateSwapTransaction

▸ `Abstract` **findInitiateSwapTransaction**(`swapParams`, `_blockNumber?`): `Promise`<[`Transaction`](../wiki/@liquality.evm.%3Cinternal%3E.Transaction)<[`InitiateEvent`](../wiki/@liquality.evm.%3Cinternal%3E#initiateevent)\>\>

Find swap transaction from parameters

#### Parameters

| Name | Type |
| :------ | :------ |
| `swapParams` | [`SwapParams`](../wiki/@liquality.evm.%3Cinternal%3E.SwapParams) |
| `_blockNumber?` | `number` |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.evm.%3Cinternal%3E.Transaction)<[`InitiateEvent`](../wiki/@liquality.evm.%3Cinternal%3E#initiateevent)\>\>

#### Overrides

[default](../wiki/@liquality.evm.%3Cinternal%3E.default).[findInitiateSwapTransaction](../wiki/@liquality.evm.%3Cinternal%3E.default#findinitiateswaptransaction)

#### Defined in

[evm/lib/swap/EvmBaseSwapProvider.ts:156](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/evm/lib/swap/EvmBaseSwapProvider.ts#L156)

___

### findRefundSwapTransaction

▸ `Abstract` **findRefundSwapTransaction**(`swapParams`, `initTxHash`, `blockNumber?`): `Promise`<[`Transaction`](../wiki/@liquality.evm.%3Cinternal%3E.Transaction)<[`RefundEvent`](../wiki/@liquality.evm.%3Cinternal%3E#refundevent)\>\>

Refund the swap

#### Parameters

| Name | Type |
| :------ | :------ |
| `swapParams` | [`SwapParams`](../wiki/@liquality.evm.%3Cinternal%3E.SwapParams) |
| `initTxHash` | `string` |
| `blockNumber?` | `number` |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.evm.%3Cinternal%3E.Transaction)<[`RefundEvent`](../wiki/@liquality.evm.%3Cinternal%3E#refundevent)\>\>

#### Overrides

[default](../wiki/@liquality.evm.%3Cinternal%3E.default).[findRefundSwapTransaction](../wiki/@liquality.evm.%3Cinternal%3E.default#findrefundswaptransaction)

#### Defined in

[evm/lib/swap/EvmBaseSwapProvider.ts:158](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/evm/lib/swap/EvmBaseSwapProvider.ts#L158)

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

[default](../wiki/@liquality.evm.%3Cinternal%3E.default).[generateSecret](../wiki/@liquality.evm.%3Cinternal%3E.default#generatesecret)

#### Defined in

client/dist/lib/Swap.d.ts:10

___

### getSwapSecret

▸ **getSwapSecret**(`claimTx`): `Promise`<`string`\>

Get secret from claim transaction hash.

#### Parameters

| Name | Type |
| :------ | :------ |
| `claimTx` | `string` |

#### Returns

`Promise`<`string`\>

#### Overrides

[default](../wiki/@liquality.evm.%3Cinternal%3E.default).[getSwapSecret](../wiki/@liquality.evm.%3Cinternal%3E.default#getswapsecret)

#### Defined in

[evm/lib/swap/EvmBaseSwapProvider.ts:119](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/evm/lib/swap/EvmBaseSwapProvider.ts#L119)

___

### getWallet

▸ **getWallet**(): `any`

#### Returns

`any`

#### Inherited from

[default](../wiki/@liquality.evm.%3Cinternal%3E.default).[getWallet](../wiki/@liquality.evm.%3Cinternal%3E.default#getwallet)

#### Defined in

client/dist/lib/Swap.d.ts:7

___

### initiateSwap

▸ **initiateSwap**(`swapParams`, `fee`): `Promise`<[`Transaction`](../wiki/@liquality.evm.%3Cinternal%3E.Transaction)<`TransactionResponse`\>\>

Initiate a swap

#### Parameters

| Name | Type |
| :------ | :------ |
| `swapParams` | [`SwapParams`](../wiki/@liquality.evm.%3Cinternal%3E.SwapParams) |
| `fee` | [`FeeType`](../wiki/@liquality.evm.%3Cinternal%3E#feetype) |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.evm.%3Cinternal%3E.Transaction)<`TransactionResponse`\>\>

#### Overrides

[default](../wiki/@liquality.evm.%3Cinternal%3E.default).[initiateSwap](../wiki/@liquality.evm.%3Cinternal%3E.default#initiateswap)

#### Defined in

[evm/lib/swap/EvmBaseSwapProvider.ts:29](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/evm/lib/swap/EvmBaseSwapProvider.ts#L29)

___

### refundSwap

▸ **refundSwap**(`swapParams`, `initTxHash`, `fee`): `Promise`<[`Transaction`](../wiki/@liquality.evm.%3Cinternal%3E.Transaction)<`TransactionResponse`\>\>

Refund the swap

#### Parameters

| Name | Type |
| :------ | :------ |
| `swapParams` | [`SwapParams`](../wiki/@liquality.evm.%3Cinternal%3E.SwapParams) |
| `initTxHash` | `string` |
| `fee` | [`FeeType`](../wiki/@liquality.evm.%3Cinternal%3E#feetype) |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.evm.%3Cinternal%3E.Transaction)<`TransactionResponse`\>\>

#### Overrides

[default](../wiki/@liquality.evm.%3Cinternal%3E.default).[refundSwap](../wiki/@liquality.evm.%3Cinternal%3E.default#refundswap)

#### Defined in

[evm/lib/swap/EvmBaseSwapProvider.ts:75](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/evm/lib/swap/EvmBaseSwapProvider.ts#L75)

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

[default](../wiki/@liquality.evm.%3Cinternal%3E.default).[setWallet](../wiki/@liquality.evm.%3Cinternal%3E.default#setwallet)

#### Defined in

client/dist/lib/Swap.d.ts:6

___

### tryParseLog

▸ `Protected` **tryParseLog**(`log`): `LogDescription`

#### Parameters

| Name | Type |
| :------ | :------ |
| `log` | `Log` |

#### Returns

`LogDescription`

#### Defined in

[evm/lib/swap/EvmBaseSwapProvider.ts:144](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/evm/lib/swap/EvmBaseSwapProvider.ts#L144)

___

### updateTransactionFee

▸ **updateTransactionFee**(`_tx`, `_newFee`): `Promise`<[`Transaction`](../wiki/@liquality.evm.%3Cinternal%3E.Transaction)<`any`\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `_tx` | `string` \| [`Transaction`](../wiki/@liquality.evm.%3Cinternal%3E.Transaction)<`any`\> |
| `_newFee` | [`FeeType`](../wiki/@liquality.evm.%3Cinternal%3E#feetype) |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.evm.%3Cinternal%3E.Transaction)<`any`\>\>

#### Overrides

[default](../wiki/@liquality.evm.%3Cinternal%3E.default).[updateTransactionFee](../wiki/@liquality.evm.%3Cinternal%3E.default#updatetransactionfee)

#### Defined in

[evm/lib/swap/EvmBaseSwapProvider.ts:140](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/evm/lib/swap/EvmBaseSwapProvider.ts#L140)

___

### validateSwapParams

▸ **validateSwapParams**(`swapParams`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `swapParams` | [`SwapParams`](../wiki/@liquality.evm.%3Cinternal%3E.SwapParams) |

#### Returns

`void`

#### Inherited from

[default](../wiki/@liquality.evm.%3Cinternal%3E.default).[validateSwapParams](../wiki/@liquality.evm.%3Cinternal%3E.default#validateswapparams)

#### Defined in

client/dist/lib/Swap.d.ts:9

___

### verifyInitiateSwapTransaction

▸ **verifyInitiateSwapTransaction**(`swapParams`, `initTx`): `Promise`<`boolean`\>

Verifies that the given initiation transaction matches the given swap params

#### Parameters

| Name | Type |
| :------ | :------ |
| `swapParams` | [`SwapParams`](../wiki/@liquality.evm.%3Cinternal%3E.SwapParams) |
| `initTx` | `string` \| [`Transaction`](../wiki/@liquality.evm.%3Cinternal%3E.Transaction)<`any`\> |

#### Returns

`Promise`<`boolean`\>

#### Inherited from

[default](../wiki/@liquality.evm.%3Cinternal%3E.default).[verifyInitiateSwapTransaction](../wiki/@liquality.evm.%3Cinternal%3E.default#verifyinitiateswaptransaction)

#### Defined in

client/dist/lib/Swap.d.ts:8
