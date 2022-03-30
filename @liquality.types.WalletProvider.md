# Interface: WalletProvider

[@liquality/types](../wiki/@liquality.types).WalletProvider

## Table of contents

### Properties

- [canUpdateFee](../wiki/@liquality.types.WalletProvider#canupdatefee)

### Methods

- [exportPrivateKey](../wiki/@liquality.types.WalletProvider#exportprivatekey)
- [getAddresses](../wiki/@liquality.types.WalletProvider#getaddresses)
- [getConnectedNetwork](../wiki/@liquality.types.WalletProvider#getconnectednetwork)
- [getUnusedAddress](../wiki/@liquality.types.WalletProvider#getunusedaddress)
- [getUsedAddresses](../wiki/@liquality.types.WalletProvider#getusedaddresses)
- [isWalletAvailable](../wiki/@liquality.types.WalletProvider#iswalletavailable)
- [sendBatchTransaction](../wiki/@liquality.types.WalletProvider#sendbatchtransaction)
- [sendSweepTransaction](../wiki/@liquality.types.WalletProvider#sendsweeptransaction)
- [sendTransaction](../wiki/@liquality.types.WalletProvider#sendtransaction)
- [signMessage](../wiki/@liquality.types.WalletProvider#signmessage)
- [updateTransactionFee](../wiki/@liquality.types.WalletProvider#updatetransactionfee)

## Properties

### canUpdateFee

• `Optional` **canUpdateFee**: `boolean` \| () => `boolean`

#### Defined in

[types/lib/Wallet.ts:34](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/types/lib/Wallet.ts#L34)

## Methods

### exportPrivateKey

▸ `Optional` **exportPrivateKey**(): `Promise`<`string`\>

#### Returns

`Promise`<`string`\>

#### Defined in

[types/lib/Wallet.ts:36](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/types/lib/Wallet.ts#L36)

___

### getAddresses

▸ **getAddresses**(`startingIndex?`, `numAddresses?`, `change?`): `Promise`<[`Address`](../wiki/@liquality.types.Address)[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `startingIndex?` | `number` |
| `numAddresses?` | `number` |
| `change?` | `boolean` |

#### Returns

`Promise`<[`Address`](../wiki/@liquality.types.Address)[]\>

#### Defined in

[types/lib/Wallet.ts:14](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/types/lib/Wallet.ts#L14)

___

### getConnectedNetwork

▸ **getConnectedNetwork**(): `Promise`<`any`\>

#### Returns

`Promise`<`any`\>

#### Defined in

[types/lib/Wallet.ts:30](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/types/lib/Wallet.ts#L30)

___

### getUnusedAddress

▸ **getUnusedAddress**(`change?`, `numAddressPerCall?`): `Promise`<[`Address`](../wiki/@liquality.types.Address)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `change?` | `boolean` |
| `numAddressPerCall?` | `number` |

#### Returns

`Promise`<[`Address`](../wiki/@liquality.types.Address)\>

#### Defined in

[types/lib/Wallet.ts:26](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/types/lib/Wallet.ts#L26)

___

### getUsedAddresses

▸ **getUsedAddresses**(`numAddressPerCall?`): `Promise`<[`Address`](../wiki/@liquality.types.Address)[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `numAddressPerCall?` | `number` |

#### Returns

`Promise`<[`Address`](../wiki/@liquality.types.Address)[]\>

#### Defined in

[types/lib/Wallet.ts:16](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/types/lib/Wallet.ts#L16)

___

### isWalletAvailable

▸ **isWalletAvailable**(): `Promise`<`boolean`\>

#### Returns

`Promise`<`boolean`\>

#### Defined in

[types/lib/Wallet.ts:32](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/types/lib/Wallet.ts#L32)

___

### sendBatchTransaction

▸ **sendBatchTransaction**(`transactions`): `Promise`<[`Transaction`](../wiki/@liquality.types.Transaction)<`any`\>[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `transactions` | [`TransactionRequest`](../wiki/@liquality.types#transactionrequest)[] |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.types.Transaction)<`any`\>[]\>

#### Defined in

[types/lib/Wallet.ts:24](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/types/lib/Wallet.ts#L24)

___

### sendSweepTransaction

▸ **sendSweepTransaction**(`address`, `asset`, `fee?`): `Promise`<[`Transaction`](../wiki/@liquality.types.Transaction)<`any`\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `address` | [`AddressType`](../wiki/@liquality.types#addresstype) |
| `asset` | [`Asset`](../wiki/@liquality.types.Asset) |
| `fee?` | [`FeeType`](../wiki/@liquality.types#feetype) |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.types.Transaction)<`any`\>\>

#### Defined in

[types/lib/Wallet.ts:20](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/types/lib/Wallet.ts#L20)

___

### sendTransaction

▸ **sendTransaction**(`options`): `Promise`<[`Transaction`](../wiki/@liquality.types.Transaction)<`any`\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`TransactionRequest`](../wiki/@liquality.types#transactionrequest) |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.types.Transaction)<`any`\>\>

#### Defined in

[types/lib/Wallet.ts:18](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/types/lib/Wallet.ts#L18)

___

### signMessage

▸ **signMessage**(`message`, `from`): `Promise`<`string`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `message` | `string` |
| `from` | `string` |

#### Returns

`Promise`<`string`\>

#### Defined in

[types/lib/Wallet.ts:28](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/types/lib/Wallet.ts#L28)

___

### updateTransactionFee

▸ **updateTransactionFee**(`tx`, `newFee`): `Promise`<[`Transaction`](../wiki/@liquality.types.Transaction)<`any`\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `tx` | `string` \| [`Transaction`](../wiki/@liquality.types.Transaction)<`any`\> |
| `newFee` | [`FeeType`](../wiki/@liquality.types#feetype) |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.types.Transaction)<`any`\>\>

#### Defined in

[types/lib/Wallet.ts:22](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/types/lib/Wallet.ts#L22)
