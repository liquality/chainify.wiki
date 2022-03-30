# Interface: SwapProvider

[@liquality/bitcoin](../wiki/@liquality.bitcoin).[<internal>](../wiki/@liquality.bitcoin.%3Cinternal%3E).SwapProvider

## Implemented by

- [`default`](../wiki/@liquality.bitcoin.%3Cinternal%3E.default)

## Table of contents

### Methods

- [claimSwap](../wiki/@liquality.bitcoin.%3Cinternal%3E.SwapProvider#claimswap)
- [findClaimSwapTransaction](../wiki/@liquality.bitcoin.%3Cinternal%3E.SwapProvider#findclaimswaptransaction)
- [findInitiateSwapTransaction](../wiki/@liquality.bitcoin.%3Cinternal%3E.SwapProvider#findinitiateswaptransaction)
- [findRefundSwapTransaction](../wiki/@liquality.bitcoin.%3Cinternal%3E.SwapProvider#findrefundswaptransaction)
- [generateSecret](../wiki/@liquality.bitcoin.%3Cinternal%3E.SwapProvider#generatesecret)
- [getSwapSecret](../wiki/@liquality.bitcoin.%3Cinternal%3E.SwapProvider#getswapsecret)
- [initiateSwap](../wiki/@liquality.bitcoin.%3Cinternal%3E.SwapProvider#initiateswap)
- [refundSwap](../wiki/@liquality.bitcoin.%3Cinternal%3E.SwapProvider#refundswap)
- [verifyInitiateSwapTransaction](../wiki/@liquality.bitcoin.%3Cinternal%3E.SwapProvider#verifyinitiateswaptransaction)

## Methods

### claimSwap

▸ **claimSwap**(`swapParams`, `initiationTxHash`, `secret`, `fee`): `Promise`<[`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<`any`\>\>

Claim the swap

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `swapParams` | [`SwapParams`](../wiki/@liquality.bitcoin.%3Cinternal%3E.SwapParams) | The parameters of the swap |
| `initiationTxHash` | `string` | The transaction hash of the swap initiation. |
| `secret` | `string` | 32 byte secret for the swap in hex. |
| `fee` | [`FeeType`](../wiki/@liquality.bitcoin.%3Cinternal%3E#feetype) | - |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<`any`\>\>

Resolves with swap claim transaction.
 Rejects with InvalidProviderResponseError if provider's response is invalid.

#### Defined in

types/dist/lib/Swap.d.ts:89

___

### findClaimSwapTransaction

▸ **findClaimSwapTransaction**(`swapParams`, `initiationTxHash`, `blockNumber?`): `Promise`<[`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<`any`\>\>

Find swap claim transaction from parameters

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `swapParams` | [`SwapParams`](../wiki/@liquality.bitcoin.%3Cinternal%3E.SwapParams) | The parameters of the swap |
| `initiationTxHash` | `string` | Swap initiation transaction hash/identifier |
| `blockNumber?` | `number` | - |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<`any`\>\>

Resolves with the claim transaction if found, otherwise null.

#### Defined in

types/dist/lib/Swap.d.ts:42

___

### findInitiateSwapTransaction

▸ **findInitiateSwapTransaction**(`swapParams`, `blockNumber?`): `Promise`<[`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<`any`\>\>

Find swap transaction from parameters

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `swapParams` | [`SwapParams`](../wiki/@liquality.bitcoin.%3Cinternal%3E.SwapParams) | The parameters of the swap |
| `blockNumber?` | `number` | - |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<`any`\>\>

Resolves with the initiation transaction if found, otherwise null.

#### Defined in

types/dist/lib/Swap.d.ts:34

___

### findRefundSwapTransaction

▸ **findRefundSwapTransaction**(`swapParams`, `initiationTxHash`, `blockNumber?`): `Promise`<[`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<`any`\>\>

Refund the swap

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `swapParams` | [`SwapParams`](../wiki/@liquality.bitcoin.%3Cinternal%3E.SwapParams) | The parameters of the swap |
| `initiationTxHash` | `string` | The transaction hash of the swap initiation. |
| `blockNumber?` | `number` | The block number to find the transaction in |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<`any`\>\>

Resolves with the refund transaction if found, otherwise null.
 Rejects with InvalidProviderResponseError if provider's response is invalid.

#### Defined in

types/dist/lib/Swap.d.ts:51

___

### generateSecret

▸ **generateSecret**(`message`): `Promise`<`string`\>

Generate a secret.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `message` | `string` | Message to be used for generating secret. |

#### Returns

`Promise`<`string`\>

Resolves with a 32 byte secret

#### Defined in

types/dist/lib/Swap.d.ts:57

___

### getSwapSecret

▸ **getSwapSecret**(`claimTxHash`, `initTxHash?`): `Promise`<`string`\>

Get secret from claim transaction hash.

#### Parameters

| Name | Type |
| :------ | :------ |
| `claimTxHash` | `string` |
| `initTxHash?` | `string` |

#### Returns

`Promise`<`string`\>

Resolves with secret

#### Defined in

types/dist/lib/Swap.d.ts:63

___

### initiateSwap

▸ **initiateSwap**(`swapParams`, `fee`): `Promise`<[`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<`any`\>\>

Initiate a swap

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `swapParams` | [`SwapParams`](../wiki/@liquality.bitcoin.%3Cinternal%3E.SwapParams) | The parameters of the swap |
| `fee` | [`FeeType`](../wiki/@liquality.bitcoin.%3Cinternal%3E#feetype) | - |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<`any`\>\>

Resolves with swap initiation transaction.
Rejects with InvalidProviderResponseError if provider's response is invalid.

#### Defined in

types/dist/lib/Swap.d.ts:71

___

### refundSwap

▸ **refundSwap**(`swapParams`, `initiationTxHash`, `fee`): `Promise`<[`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<`any`\>\>

Refund the swap

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `swapParams` | [`SwapParams`](../wiki/@liquality.bitcoin.%3Cinternal%3E.SwapParams) | The parameters of the swap |
| `initiationTxHash` | `string` | The transaction hash of the swap initiation. |
| `fee` | [`FeeType`](../wiki/@liquality.bitcoin.%3Cinternal%3E#feetype) | - |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<`any`\>\>

Resolves with refund swap transaction hash.
 Rejects with InvalidProviderResponseError if provider's response is invalid.

#### Defined in

types/dist/lib/Swap.d.ts:98

___

### verifyInitiateSwapTransaction

▸ **verifyInitiateSwapTransaction**(`swapParams`, `initiationTxHash`): `Promise`<`boolean`\>

Verifies that the given initiation transaction matches the given swap params

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `swapParams` | [`SwapParams`](../wiki/@liquality.bitcoin.%3Cinternal%3E.SwapParams) | The parameters of the swap |
| `initiationTxHash` | `string` \| [`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<`any`\> | The transaction hash of the swap initiation. |

#### Returns

`Promise`<`boolean`\>

Resolves with true if verification has passed.
 Rejects with InvalidProviderResponseError if provider's response is invalid.

#### Defined in

types/dist/lib/Swap.d.ts:79
