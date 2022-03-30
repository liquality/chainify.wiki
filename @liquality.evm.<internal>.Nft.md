# Class: Nft<T, S\>

[@liquality/evm](../wiki/@liquality.evm).[<internal>](../wiki/@liquality.evm.%3Cinternal%3E).Nft

## Type parameters

| Name |
| :------ |
| `T` |
| `S` |

## Hierarchy

- **`Nft`**

  ↳ [`EvmNftProvider`](../wiki/@liquality.evm.EvmNftProvider)

## Table of contents

### Constructors

- [constructor](../wiki/@liquality.evm.%3Cinternal%3E.Nft#constructor)

### Properties

- [walletProvider](../wiki/@liquality.evm.%3Cinternal%3E.Nft#walletprovider)

### Methods

- [approve](../wiki/@liquality.evm.%3Cinternal%3E.Nft#approve)
- [approveAll](../wiki/@liquality.evm.%3Cinternal%3E.Nft#approveall)
- [balanceOf](../wiki/@liquality.evm.%3Cinternal%3E.Nft#balanceof)
- [fetch](../wiki/@liquality.evm.%3Cinternal%3E.Nft#fetch)
- [getWallet](../wiki/@liquality.evm.%3Cinternal%3E.Nft#getwallet)
- [isApprovedForAll](../wiki/@liquality.evm.%3Cinternal%3E.Nft#isapprovedforall)
- [setWallet](../wiki/@liquality.evm.%3Cinternal%3E.Nft#setwallet)
- [transfer](../wiki/@liquality.evm.%3Cinternal%3E.Nft#transfer)

## Constructors

### constructor

• **new Nft**<`T`, `S`\>(`walletProvider?`)

#### Type parameters

| Name |
| :------ |
| `T` |
| `S` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `walletProvider?` | [`Wallet`](../wiki/@liquality.evm.%3Cinternal%3E.Wallet)<`T`, `S`\> |

#### Defined in

client/dist/lib/Nft.d.ts:5

## Properties

### walletProvider

• `Protected` **walletProvider**: [`Wallet`](../wiki/@liquality.evm.%3Cinternal%3E.Wallet)<`T`, `S`\>

#### Defined in

client/dist/lib/Nft.d.ts:4

## Methods

### approve

▸ `Abstract` **approve**(`contract`, `operator`, `tokenID`): `Promise`<[`Transaction`](../wiki/@liquality.evm.%3Cinternal%3E.Transaction)<`any`\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `contract` | [`AddressType`](../wiki/@liquality.evm.%3Cinternal%3E#addresstype) |
| `operator` | [`AddressType`](../wiki/@liquality.evm.%3Cinternal%3E#addresstype) |
| `tokenID` | `number` |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.evm.%3Cinternal%3E.Transaction)<`any`\>\>

#### Defined in

client/dist/lib/Nft.d.ts:10

___

### approveAll

▸ `Abstract` **approveAll**(`contract`, `operator`, `state`): `Promise`<[`Transaction`](../wiki/@liquality.evm.%3Cinternal%3E.Transaction)<`any`\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `contract` | [`AddressType`](../wiki/@liquality.evm.%3Cinternal%3E#addresstype) |
| `operator` | [`AddressType`](../wiki/@liquality.evm.%3Cinternal%3E#addresstype) |
| `state` | `boolean` |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.evm.%3Cinternal%3E.Transaction)<`any`\>\>

#### Defined in

client/dist/lib/Nft.d.ts:11

___

### balanceOf

▸ `Abstract` **balanceOf**(`contractAddress`, `owners`, `tokenIDs`): `Promise`<`BigNumber` \| `BigNumber`[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `contractAddress` | [`AddressType`](../wiki/@liquality.evm.%3Cinternal%3E#addresstype) |
| `owners` | [`AddressType`](../wiki/@liquality.evm.%3Cinternal%3E#addresstype)[] |
| `tokenIDs` | `number`[] |

#### Returns

`Promise`<`BigNumber` \| `BigNumber`[]\>

#### Defined in

client/dist/lib/Nft.d.ts:9

___

### fetch

▸ `Abstract` **fetch**(): `void`

#### Returns

`void`

#### Defined in

client/dist/lib/Nft.d.ts:13

___

### getWallet

▸ **getWallet**(): [`Wallet`](../wiki/@liquality.evm.%3Cinternal%3E.Wallet)<`T`, `S`\>

#### Returns

[`Wallet`](../wiki/@liquality.evm.%3Cinternal%3E.Wallet)<`T`, `S`\>

#### Defined in

client/dist/lib/Nft.d.ts:7

___

### isApprovedForAll

▸ `Abstract` **isApprovedForAll**(`contract`, `operator`): `Promise`<`boolean`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `contract` | [`AddressType`](../wiki/@liquality.evm.%3Cinternal%3E#addresstype) |
| `operator` | [`AddressType`](../wiki/@liquality.evm.%3Cinternal%3E#addresstype) |

#### Returns

`Promise`<`boolean`\>

#### Defined in

client/dist/lib/Nft.d.ts:12

___

### setWallet

▸ **setWallet**(`wallet`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `wallet` | [`Wallet`](../wiki/@liquality.evm.%3Cinternal%3E.Wallet)<`T`, `S`\> |

#### Returns

`void`

#### Defined in

client/dist/lib/Nft.d.ts:6

___

### transfer

▸ `Abstract` **transfer**(`contract`, `receiver`, `tokenIDs`, `values?`, `data?`, `fee?`): `Promise`<[`Transaction`](../wiki/@liquality.evm.%3Cinternal%3E.Transaction)<`any`\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `contract` | [`AddressType`](../wiki/@liquality.evm.%3Cinternal%3E#addresstype) |
| `receiver` | [`AddressType`](../wiki/@liquality.evm.%3Cinternal%3E#addresstype) |
| `tokenIDs` | `number`[] |
| `values?` | `number`[] |
| `data?` | `string` |
| `fee?` | [`FeeType`](../wiki/@liquality.evm.%3Cinternal%3E#feetype) |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.evm.%3Cinternal%3E.Transaction)<`any`\>\>

#### Defined in

client/dist/lib/Nft.d.ts:8
