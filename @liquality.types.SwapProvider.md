# Interface: SwapProvider

[@liquality/types](../wiki/@liquality.types).SwapProvider

## Table of contents

### Methods

- [claimSwap](../wiki/@liquality.types.SwapProvider#claimswap)
- [findClaimSwapTransaction](../wiki/@liquality.types.SwapProvider#findclaimswaptransaction)
- [findInitiateSwapTransaction](../wiki/@liquality.types.SwapProvider#findinitiateswaptransaction)
- [findRefundSwapTransaction](../wiki/@liquality.types.SwapProvider#findrefundswaptransaction)
- [generateSecret](../wiki/@liquality.types.SwapProvider#generatesecret)
- [getSwapSecret](../wiki/@liquality.types.SwapProvider#getswapsecret)
- [initiateSwap](../wiki/@liquality.types.SwapProvider#initiateswap)
- [refundSwap](../wiki/@liquality.types.SwapProvider#refundswap)
- [verifyInitiateSwapTransaction](../wiki/@liquality.types.SwapProvider#verifyinitiateswaptransaction)

## Methods

### claimSwap

▸ **claimSwap**(`swapParams`, `initiationTxHash`, `secret`, `fee`): `Promise`<[`Transaction`](../wiki/@liquality.types.Transaction)<`any`\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `swapParams` | [`SwapParams`](../wiki/@liquality.types.SwapParams) |
| `initiationTxHash` | `string` |
| `secret` | `string` |
| `fee` | [`FeeType`](../wiki/@liquality.types#feetype) |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.types.Transaction)<`any`\>\>

#### Defined in

[types/lib/Swap.ts:44](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/types/lib/Swap.ts#L44)

___

### findClaimSwapTransaction

▸ **findClaimSwapTransaction**(`swapParams`, `initiationTxHash`, `blockNumber?`): `Promise`<[`Transaction`](../wiki/@liquality.types.Transaction)<`any`\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `swapParams` | [`SwapParams`](../wiki/@liquality.types.SwapParams) |
| `initiationTxHash` | `string` |
| `blockNumber?` | `number` |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.types.Transaction)<`any`\>\>

#### Defined in

[types/lib/Swap.ts:32](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/types/lib/Swap.ts#L32)

___

### findInitiateSwapTransaction

▸ **findInitiateSwapTransaction**(`swapParams`, `blockNumber?`): `Promise`<[`Transaction`](../wiki/@liquality.types.Transaction)<`any`\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `swapParams` | [`SwapParams`](../wiki/@liquality.types.SwapParams) |
| `blockNumber?` | `number` |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.types.Transaction)<`any`\>\>

#### Defined in

[types/lib/Swap.ts:30](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/types/lib/Swap.ts#L30)

___

### findRefundSwapTransaction

▸ **findRefundSwapTransaction**(`swapParams`, `initiationTxHash`, `blockNumber?`): `Promise`<[`Transaction`](../wiki/@liquality.types.Transaction)<`any`\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `swapParams` | [`SwapParams`](../wiki/@liquality.types.SwapParams) |
| `initiationTxHash` | `string` |
| `blockNumber?` | `number` |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.types.Transaction)<`any`\>\>

#### Defined in

[types/lib/Swap.ts:34](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/types/lib/Swap.ts#L34)

___

### generateSecret

▸ **generateSecret**(`message`): `Promise`<`string`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `message` | `string` |

#### Returns

`Promise`<`string`\>

#### Defined in

[types/lib/Swap.ts:36](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/types/lib/Swap.ts#L36)

___

### getSwapSecret

▸ **getSwapSecret**(`claimTxHash`, `initTxHash?`): `Promise`<`string`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `claimTxHash` | `string` |
| `initTxHash?` | `string` |

#### Returns

`Promise`<`string`\>

#### Defined in

[types/lib/Swap.ts:38](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/types/lib/Swap.ts#L38)

___

### initiateSwap

▸ **initiateSwap**(`swapParams`, `fee`): `Promise`<[`Transaction`](../wiki/@liquality.types.Transaction)<`any`\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `swapParams` | [`SwapParams`](../wiki/@liquality.types.SwapParams) |
| `fee` | [`FeeType`](../wiki/@liquality.types#feetype) |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.types.Transaction)<`any`\>\>

#### Defined in

[types/lib/Swap.ts:40](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/types/lib/Swap.ts#L40)

___

### refundSwap

▸ **refundSwap**(`swapParams`, `initiationTxHash`, `fee`): `Promise`<[`Transaction`](../wiki/@liquality.types.Transaction)<`any`\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `swapParams` | [`SwapParams`](../wiki/@liquality.types.SwapParams) |
| `initiationTxHash` | `string` |
| `fee` | [`FeeType`](../wiki/@liquality.types#feetype) |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.types.Transaction)<`any`\>\>

#### Defined in

[types/lib/Swap.ts:46](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/types/lib/Swap.ts#L46)

___

### verifyInitiateSwapTransaction

▸ **verifyInitiateSwapTransaction**(`swapParams`, `initiationTxHash`): `Promise`<`boolean`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `swapParams` | [`SwapParams`](../wiki/@liquality.types.SwapParams) |
| `initiationTxHash` | `string` \| [`Transaction`](../wiki/@liquality.types.Transaction)<`any`\> |

#### Returns

`Promise`<`boolean`\>

#### Defined in

[types/lib/Swap.ts:42](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/types/lib/Swap.ts#L42)
