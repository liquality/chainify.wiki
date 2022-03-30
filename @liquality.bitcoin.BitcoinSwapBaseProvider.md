# Class: BitcoinSwapBaseProvider

[@liquality/bitcoin](../wiki/@liquality.bitcoin).BitcoinSwapBaseProvider

## Hierarchy

- [`Swap`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Swap)<[`BitcoinBaseChainProvider`](../wiki/@liquality.bitcoin.BitcoinBaseChainProvider), ``null``, [`IBitcoinWallet`](../wiki/@liquality.bitcoin.%3Cinternal%3E.IBitcoinWallet)<[`BitcoinBaseChainProvider`](../wiki/@liquality.bitcoin.BitcoinBaseChainProvider)\>\>

  ↳ **`BitcoinSwapBaseProvider`**

  ↳↳ [`BitcoinSwapEsploraProvider`](../wiki/@liquality.bitcoin.BitcoinSwapEsploraProvider)

  ↳↳ [`BitcoinSwapRpcProvider`](../wiki/@liquality.bitcoin.BitcoinSwapRpcProvider)

## Table of contents

### Constructors

- [constructor](../wiki/@liquality.bitcoin.BitcoinSwapBaseProvider#constructor)

### Properties

- [\_mode](../wiki/@liquality.bitcoin.BitcoinSwapBaseProvider#_mode)
- [\_network](../wiki/@liquality.bitcoin.BitcoinSwapBaseProvider#_network)
- [walletProvider](../wiki/@liquality.bitcoin.BitcoinSwapBaseProvider#walletprovider)

### Methods

- [canUpdateFee](../wiki/@liquality.bitcoin.BitcoinSwapBaseProvider#canupdatefee)
- [claimSwap](../wiki/@liquality.bitcoin.BitcoinSwapBaseProvider#claimswap)
- [doesTransactionMatchInitiation](../wiki/@liquality.bitcoin.BitcoinSwapBaseProvider#doestransactionmatchinitiation)
- [doesTransactionMatchRedeem](../wiki/@liquality.bitcoin.BitcoinSwapBaseProvider#doestransactionmatchredeem)
- [extractSwapParams](../wiki/@liquality.bitcoin.BitcoinSwapBaseProvider#extractswapparams)
- [findClaimSwapTransaction](../wiki/@liquality.bitcoin.BitcoinSwapBaseProvider#findclaimswaptransaction)
- [findInitiateSwapTransaction](../wiki/@liquality.bitcoin.BitcoinSwapBaseProvider#findinitiateswaptransaction)
- [findRefundSwapTransaction](../wiki/@liquality.bitcoin.BitcoinSwapBaseProvider#findrefundswaptransaction)
- [findSwapTransaction](../wiki/@liquality.bitcoin.BitcoinSwapBaseProvider#findswaptransaction)
- [generateSecret](../wiki/@liquality.bitcoin.BitcoinSwapBaseProvider#generatesecret)
- [getInputScript](../wiki/@liquality.bitcoin.BitcoinSwapBaseProvider#getinputscript)
- [getSwapOutput](../wiki/@liquality.bitcoin.BitcoinSwapBaseProvider#getswapoutput)
- [getSwapPaymentVariants](../wiki/@liquality.bitcoin.BitcoinSwapBaseProvider#getswappaymentvariants)
- [getSwapSecret](../wiki/@liquality.bitcoin.BitcoinSwapBaseProvider#getswapsecret)
- [getWallet](../wiki/@liquality.bitcoin.BitcoinSwapBaseProvider#getwallet)
- [initiateSwap](../wiki/@liquality.bitcoin.BitcoinSwapBaseProvider#initiateswap)
- [refundSwap](../wiki/@liquality.bitcoin.BitcoinSwapBaseProvider#refundswap)
- [setWallet](../wiki/@liquality.bitcoin.BitcoinSwapBaseProvider#setwallet)
- [updateTransactionFee](../wiki/@liquality.bitcoin.BitcoinSwapBaseProvider#updatetransactionfee)
- [validateSwapParams](../wiki/@liquality.bitcoin.BitcoinSwapBaseProvider#validateswapparams)
- [verifyInitiateSwapTransaction](../wiki/@liquality.bitcoin.BitcoinSwapBaseProvider#verifyinitiateswaptransaction)

## Constructors

### constructor

• **new BitcoinSwapBaseProvider**(`options`, `walletProvider`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`BitcoinSwapProviderOptions`](../wiki/@liquality.bitcoin.BitcoinTypes.BitcoinSwapProviderOptions) |
| `walletProvider` | [`IBitcoinWallet`](../wiki/@liquality.bitcoin.%3Cinternal%3E.IBitcoinWallet)<[`BitcoinBaseChainProvider`](../wiki/@liquality.bitcoin.BitcoinBaseChainProvider), `any`\> |

#### Overrides

[Swap](../wiki/@liquality.bitcoin.%3Cinternal%3E.Swap).[constructor](../wiki/@liquality.bitcoin.%3Cinternal%3E.Swap#constructor)

#### Defined in

[bitcoin/lib/swap/BitcoinSwapBaseProvider.ts:22](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/bitcoin/lib/swap/BitcoinSwapBaseProvider.ts#L22)

## Properties

### \_mode

• `Protected` **\_mode**: [`SwapMode`](../wiki/@liquality.bitcoin.BitcoinTypes.SwapMode)

#### Defined in

[bitcoin/lib/swap/BitcoinSwapBaseProvider.ts:20](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/bitcoin/lib/swap/BitcoinSwapBaseProvider.ts#L20)

___

### \_network

• `Protected` **\_network**: [`BitcoinNetwork`](../wiki/@liquality.bitcoin.BitcoinTypes.BitcoinNetwork)

#### Defined in

[bitcoin/lib/swap/BitcoinSwapBaseProvider.ts:19](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/bitcoin/lib/swap/BitcoinSwapBaseProvider.ts#L19)

___

### walletProvider

• `Protected` **walletProvider**: [`IBitcoinWallet`](../wiki/@liquality.bitcoin.%3Cinternal%3E.IBitcoinWallet)<[`BitcoinBaseChainProvider`](../wiki/@liquality.bitcoin.BitcoinBaseChainProvider), `any`\>

#### Inherited from

[Swap](../wiki/@liquality.bitcoin.%3Cinternal%3E.Swap).[walletProvider](../wiki/@liquality.bitcoin.%3Cinternal%3E.Swap#walletprovider)

#### Defined in

client/dist/lib/Swap.d.ts:4

## Methods

### canUpdateFee

▸ **canUpdateFee**(): `boolean`

#### Returns

`boolean`

#### Overrides

[Swap](../wiki/@liquality.bitcoin.%3Cinternal%3E.Swap).[canUpdateFee](../wiki/@liquality.bitcoin.%3Cinternal%3E.Swap#canupdatefee)

#### Defined in

[bitcoin/lib/swap/BitcoinSwapBaseProvider.ts:355](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/bitcoin/lib/swap/BitcoinSwapBaseProvider.ts#L355)

___

### claimSwap

▸ **claimSwap**(`swapParams`, `initiationTxHash`, `secret`, `feePerByte`): `Promise`<[`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<[`Transaction`](../wiki/@liquality.bitcoin.BitcoinTypes.Transaction)\>\>

Claim the swap

#### Parameters

| Name | Type |
| :------ | :------ |
| `swapParams` | [`SwapParams`](../wiki/@liquality.bitcoin.%3Cinternal%3E.SwapParams) |
| `initiationTxHash` | `string` |
| `secret` | `string` |
| `feePerByte` | `number` |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<[`Transaction`](../wiki/@liquality.bitcoin.BitcoinTypes.Transaction)\>\>

#### Overrides

[Swap](../wiki/@liquality.bitcoin.%3Cinternal%3E.Swap).[claimSwap](../wiki/@liquality.bitcoin.%3Cinternal%3E.Swap#claimswap)

#### Defined in

[bitcoin/lib/swap/BitcoinSwapBaseProvider.ts:53](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/bitcoin/lib/swap/BitcoinSwapBaseProvider.ts#L53)

___

### doesTransactionMatchInitiation

▸ `Protected` **doesTransactionMatchInitiation**(`swapParams`, `transaction`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `swapParams` | [`SwapParams`](../wiki/@liquality.bitcoin.%3Cinternal%3E.SwapParams) |
| `transaction` | [`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<[`Transaction`](../wiki/@liquality.bitcoin.BitcoinTypes.Transaction)\> |

#### Returns

`boolean`

#### Overrides

[Swap](../wiki/@liquality.bitcoin.%3Cinternal%3E.Swap).[doesTransactionMatchInitiation](../wiki/@liquality.bitcoin.%3Cinternal%3E.Swap#doestransactionmatchinitiation)

#### Defined in

[bitcoin/lib/swap/BitcoinSwapBaseProvider.ts:410](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/bitcoin/lib/swap/BitcoinSwapBaseProvider.ts#L410)

___

### doesTransactionMatchRedeem

▸ `Protected` **doesTransactionMatchRedeem**(`initiationTxHash`, `tx`, `isRefund`): `boolean`

#### Parameters

| Name | Type |
| :------ | :------ |
| `initiationTxHash` | `string` |
| `tx` | [`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<[`Transaction`](../wiki/@liquality.bitcoin.BitcoinTypes.Transaction)\> |
| `isRefund` | `boolean` |

#### Returns

`boolean`

#### Defined in

[bitcoin/lib/swap/BitcoinSwapBaseProvider.ts:397](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/bitcoin/lib/swap/BitcoinSwapBaseProvider.ts#L397)

___

### extractSwapParams

▸ `Protected` **extractSwapParams**(`outputScript`): `Object`

#### Parameters

| Name | Type |
| :------ | :------ |
| `outputScript` | `string` |

#### Returns

`Object`

| Name | Type |
| :------ | :------ |
| `expiration` | `number` |
| `recipientPublicKey` | `string` |
| `refundPublicKey` | `string` |
| `secretHash` | `string` |

#### Defined in

[bitcoin/lib/swap/BitcoinSwapBaseProvider.ts:325](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/bitcoin/lib/swap/BitcoinSwapBaseProvider.ts#L325)

___

### findClaimSwapTransaction

▸ **findClaimSwapTransaction**(`swapParams`, `initTxHash`, `blockNumber?`): `Promise`<[`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<`any`\>\>

Find swap claim transaction from parameters

#### Parameters

| Name | Type |
| :------ | :------ |
| `swapParams` | [`SwapParams`](../wiki/@liquality.bitcoin.%3Cinternal%3E.SwapParams) |
| `initTxHash` | `string` |
| `blockNumber?` | `number` |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<`any`\>\>

#### Overrides

[Swap](../wiki/@liquality.bitcoin.%3Cinternal%3E.Swap).[findClaimSwapTransaction](../wiki/@liquality.bitcoin.%3Cinternal%3E.Swap#findclaimswaptransaction)

#### Defined in

[bitcoin/lib/swap/BitcoinSwapBaseProvider.ts:90](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/bitcoin/lib/swap/BitcoinSwapBaseProvider.ts#L90)

___

### findInitiateSwapTransaction

▸ **findInitiateSwapTransaction**(`swapParams`, `blockNumber?`): `Promise`<[`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<`any`\>\>

Find swap transaction from parameters

#### Parameters

| Name | Type |
| :------ | :------ |
| `swapParams` | [`SwapParams`](../wiki/@liquality.bitcoin.%3Cinternal%3E.SwapParams) |
| `blockNumber?` | `number` |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<`any`\>\>

#### Overrides

[Swap](../wiki/@liquality.bitcoin.%3Cinternal%3E.Swap).[findInitiateSwapTransaction](../wiki/@liquality.bitcoin.%3Cinternal%3E.Swap#findinitiateswaptransaction)

#### Defined in

[bitcoin/lib/swap/BitcoinSwapBaseProvider.ts:67](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/bitcoin/lib/swap/BitcoinSwapBaseProvider.ts#L67)

___

### findRefundSwapTransaction

▸ **findRefundSwapTransaction**(`swapParams`, `initiationTxHash`, `blockNumber?`): `Promise`<[`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<`any`\>\>

Refund the swap

#### Parameters

| Name | Type |
| :------ | :------ |
| `swapParams` | [`SwapParams`](../wiki/@liquality.bitcoin.%3Cinternal%3E.SwapParams) |
| `initiationTxHash` | `string` |
| `blockNumber?` | `number` |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<`any`\>\>

#### Overrides

[Swap](../wiki/@liquality.bitcoin.%3Cinternal%3E.Swap).[findRefundSwapTransaction](../wiki/@liquality.bitcoin.%3Cinternal%3E.Swap#findrefundswaptransaction)

#### Defined in

[bitcoin/lib/swap/BitcoinSwapBaseProvider.ts:111](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/bitcoin/lib/swap/BitcoinSwapBaseProvider.ts#L111)

___

### findSwapTransaction

▸ `Protected` `Abstract` **findSwapTransaction**(`swapParams`, `blockNumber`, `predicate`): `Promise`<[`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<[`Transaction`](../wiki/@liquality.bitcoin.BitcoinTypes.Transaction)\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `swapParams` | [`SwapParams`](../wiki/@liquality.bitcoin.%3Cinternal%3E.SwapParams) |
| `blockNumber` | `number` |
| `predicate` | [`TransactionMatchesFunction`](../wiki/@liquality.bitcoin.BitcoinTypes#transactionmatchesfunction) |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<[`Transaction`](../wiki/@liquality.bitcoin.BitcoinTypes.Transaction)\>\>

#### Defined in

[bitcoin/lib/swap/BitcoinSwapBaseProvider.ts:423](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/bitcoin/lib/swap/BitcoinSwapBaseProvider.ts#L423)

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

[Swap](../wiki/@liquality.bitcoin.%3Cinternal%3E.Swap).[generateSecret](../wiki/@liquality.bitcoin.%3Cinternal%3E.Swap#generatesecret)

#### Defined in

client/dist/lib/Swap.d.ts:10

___

### getInputScript

▸ `Protected` **getInputScript**(`vin`): `string`[]

#### Parameters

| Name | Type |
| :------ | :------ |
| `vin` | [`Input`](../wiki/@liquality.bitcoin.BitcoinTypes.Input) |

#### Returns

`string`[]

#### Defined in

[bitcoin/lib/swap/BitcoinSwapBaseProvider.ts:390](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/bitcoin/lib/swap/BitcoinSwapBaseProvider.ts#L390)

___

### getSwapOutput

▸ `Protected` **getSwapOutput**(`swapParams`): `Buffer`

#### Parameters

| Name | Type |
| :------ | :------ |
| `swapParams` | [`SwapParams`](../wiki/@liquality.bitcoin.%3Cinternal%3E.SwapParams) |

#### Returns

`Buffer`

#### Defined in

[bitcoin/lib/swap/BitcoinSwapBaseProvider.ts:124](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/bitcoin/lib/swap/BitcoinSwapBaseProvider.ts#L124)

___

### getSwapPaymentVariants

▸ `Protected` **getSwapPaymentVariants**(`swapOutput`): `Object`

#### Parameters

| Name | Type |
| :------ | :------ |
| `swapOutput` | `Buffer` |

#### Returns

`Object`

| Name | Type |
| :------ | :------ |
| `p2sh` | `Payment` |
| `p2shSegwit` | `Payment` |
| `p2wsh` | `Payment` |

#### Defined in

[bitcoin/lib/swap/BitcoinSwapBaseProvider.ts:169](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/bitcoin/lib/swap/BitcoinSwapBaseProvider.ts#L169)

___

### getSwapSecret

▸ **getSwapSecret**(`claimTxHash`, `initTxHash`): `Promise`<`string`\>

Get secret from claim transaction hash.

#### Parameters

| Name | Type |
| :------ | :------ |
| `claimTxHash` | `string` |
| `initTxHash` | `string` |

#### Returns

`Promise`<`string`\>

#### Overrides

[Swap](../wiki/@liquality.bitcoin.%3Cinternal%3E.Swap).[getSwapSecret](../wiki/@liquality.bitcoin.%3Cinternal%3E.Swap#getswapsecret)

#### Defined in

[bitcoin/lib/swap/BitcoinSwapBaseProvider.ts:74](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/bitcoin/lib/swap/BitcoinSwapBaseProvider.ts#L74)

___

### getWallet

▸ **getWallet**(): [`IBitcoinWallet`](../wiki/@liquality.bitcoin.%3Cinternal%3E.IBitcoinWallet)<[`BitcoinBaseChainProvider`](../wiki/@liquality.bitcoin.BitcoinBaseChainProvider), `any`\>

#### Returns

[`IBitcoinWallet`](../wiki/@liquality.bitcoin.%3Cinternal%3E.IBitcoinWallet)<[`BitcoinBaseChainProvider`](../wiki/@liquality.bitcoin.BitcoinBaseChainProvider), `any`\>

#### Inherited from

[Swap](../wiki/@liquality.bitcoin.%3Cinternal%3E.Swap).[getWallet](../wiki/@liquality.bitcoin.%3Cinternal%3E.Swap#getwallet)

#### Defined in

client/dist/lib/Swap.d.ts:7

___

### initiateSwap

▸ **initiateSwap**(`swapParams`, `feePerByte`): `Promise`<[`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<`any`\>\>

Initiate a swap

#### Parameters

| Name | Type |
| :------ | :------ |
| `swapParams` | [`SwapParams`](../wiki/@liquality.bitcoin.%3Cinternal%3E.SwapParams) |
| `feePerByte` | `number` |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<`any`\>\>

#### Overrides

[Swap](../wiki/@liquality.bitcoin.%3Cinternal%3E.Swap).[initiateSwap](../wiki/@liquality.bitcoin.%3Cinternal%3E.Swap#initiateswap)

#### Defined in

[bitcoin/lib/swap/BitcoinSwapBaseProvider.ts:41](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/bitcoin/lib/swap/BitcoinSwapBaseProvider.ts#L41)

___

### refundSwap

▸ **refundSwap**(`swapParams`, `initiationTxHash`, `feePerByte`): `Promise`<[`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<[`Transaction`](../wiki/@liquality.bitcoin.BitcoinTypes.Transaction)\>\>

Refund the swap

#### Parameters

| Name | Type |
| :------ | :------ |
| `swapParams` | [`SwapParams`](../wiki/@liquality.bitcoin.%3Cinternal%3E.SwapParams) |
| `initiationTxHash` | `string` |
| `feePerByte` | `number` |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<[`Transaction`](../wiki/@liquality.bitcoin.BitcoinTypes.Transaction)\>\>

#### Overrides

[Swap](../wiki/@liquality.bitcoin.%3Cinternal%3E.Swap).[refundSwap](../wiki/@liquality.bitcoin.%3Cinternal%3E.Swap#refundswap)

#### Defined in

[bitcoin/lib/swap/BitcoinSwapBaseProvider.ts:61](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/bitcoin/lib/swap/BitcoinSwapBaseProvider.ts#L61)

___

### setWallet

▸ **setWallet**(`wallet`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `wallet` | [`IBitcoinWallet`](../wiki/@liquality.bitcoin.%3Cinternal%3E.IBitcoinWallet)<[`BitcoinBaseChainProvider`](../wiki/@liquality.bitcoin.BitcoinBaseChainProvider), `any`\> |

#### Returns

`void`

#### Inherited from

[Swap](../wiki/@liquality.bitcoin.%3Cinternal%3E.Swap).[setWallet](../wiki/@liquality.bitcoin.%3Cinternal%3E.Swap#setwallet)

#### Defined in

client/dist/lib/Swap.d.ts:6

___

### updateTransactionFee

▸ **updateTransactionFee**(`tx`, `newFeePerByte`): `Promise`<[`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<`any`\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `tx` | `string` \| [`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<[`Transaction`](../wiki/@liquality.bitcoin.BitcoinTypes.Transaction)\> |
| `newFeePerByte` | `number` |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<`any`\>\>

#### Overrides

[Swap](../wiki/@liquality.bitcoin.%3Cinternal%3E.Swap).[updateTransactionFee](../wiki/@liquality.bitcoin.%3Cinternal%3E.Swap#updatetransactionfee)

#### Defined in

[bitcoin/lib/swap/BitcoinSwapBaseProvider.ts:359](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/bitcoin/lib/swap/BitcoinSwapBaseProvider.ts#L359)

___

### validateSwapParams

▸ **validateSwapParams**(`swapParams`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `swapParams` | [`SwapParams`](../wiki/@liquality.bitcoin.%3Cinternal%3E.SwapParams) |

#### Returns

`void`

#### Overrides

[Swap](../wiki/@liquality.bitcoin.%3Cinternal%3E.Swap).[validateSwapParams](../wiki/@liquality.bitcoin.%3Cinternal%3E.Swap#validateswapparams)

#### Defined in

[bitcoin/lib/swap/BitcoinSwapBaseProvider.ts:33](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/bitcoin/lib/swap/BitcoinSwapBaseProvider.ts#L33)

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

#### Inherited from

[Swap](../wiki/@liquality.bitcoin.%3Cinternal%3E.Swap).[verifyInitiateSwapTransaction](../wiki/@liquality.bitcoin.%3Cinternal%3E.Swap#verifyinitiateswaptransaction)

#### Defined in

client/dist/lib/Swap.d.ts:8
