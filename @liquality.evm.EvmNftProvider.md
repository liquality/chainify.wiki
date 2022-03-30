# Class: EvmNftProvider

[@liquality/evm](../wiki/@liquality.evm).EvmNftProvider

## Hierarchy

- [`default`](../wiki/@liquality.evm.%3Cinternal%3E.default)<`BaseProvider`, `Signer`\>

  ↳ **`EvmNftProvider`**

## Table of contents

### Constructors

- [constructor](../wiki/@liquality.evm.EvmNftProvider#constructor)

### Properties

- [walletProvider](../wiki/@liquality.evm.EvmNftProvider#walletprovider)

### Methods

- [approve](../wiki/@liquality.evm.EvmNftProvider#approve)
- [approveAll](../wiki/@liquality.evm.EvmNftProvider#approveall)
- [balanceOf](../wiki/@liquality.evm.EvmNftProvider#balanceof)
- [fetch](../wiki/@liquality.evm.EvmNftProvider#fetch)
- [getWallet](../wiki/@liquality.evm.EvmNftProvider#getwallet)
- [isApprovedForAll](../wiki/@liquality.evm.EvmNftProvider#isapprovedforall)
- [setWallet](../wiki/@liquality.evm.EvmNftProvider#setwallet)
- [transfer](../wiki/@liquality.evm.EvmNftProvider#transfer)

## Constructors

### constructor

• **new EvmNftProvider**(`walletProvider`, `httpConfig`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `walletProvider` | [`EvmBaseWalletProvider`](../wiki/@liquality.evm.EvmBaseWalletProvider)<`BaseProvider`, `Signer`\> |
| `httpConfig` | `AxiosRequestConfig`<`any`\> |

#### Overrides

[default](../wiki/@liquality.evm.%3Cinternal%3E.default).[constructor](../wiki/@liquality.evm.%3Cinternal%3E.default#constructor)

#### Defined in

[evm/lib/nft/EvmNftProvider.ts:22](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/evm/lib/nft/EvmNftProvider.ts#L22)

## Properties

### walletProvider

• `Protected` **walletProvider**: [`default`](../wiki/@liquality.evm.%3Cinternal%3E.default)<`BaseProvider`, `Signer`\>

#### Inherited from

[default](../wiki/@liquality.evm.%3Cinternal%3E.default).[walletProvider](../wiki/@liquality.evm.%3Cinternal%3E.default#walletprovider)

#### Defined in

client/dist/lib/Nft.d.ts:4

## Methods

### approve

▸ **approve**(`contractAddress`, `operator`, `tokenID`, `fee?`): `Promise`<[`Transaction`](../wiki/@liquality.evm.%3Cinternal%3E.Transaction)<`TransactionResponse`\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `contractAddress` | [`AddressType`](../wiki/@liquality.evm.%3Cinternal%3E#addresstype) |
| `operator` | [`AddressType`](../wiki/@liquality.evm.%3Cinternal%3E#addresstype) |
| `tokenID` | `number` |
| `fee?` | [`FeeType`](../wiki/@liquality.evm.%3Cinternal%3E#feetype) |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.evm.%3Cinternal%3E.Transaction)<`TransactionResponse`\>\>

#### Overrides

[default](../wiki/@liquality.evm.%3Cinternal%3E.default).[approve](../wiki/@liquality.evm.%3Cinternal%3E.default#approve)

#### Defined in

[evm/lib/nft/EvmNftProvider.ts:102](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/evm/lib/nft/EvmNftProvider.ts#L102)

___

### approveAll

▸ **approveAll**(`contractAddress`, `operator`, `state`, `fee?`): `Promise`<[`Transaction`](../wiki/@liquality.evm.%3Cinternal%3E.Transaction)<`TransactionResponse`\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `contractAddress` | [`AddressType`](../wiki/@liquality.evm.%3Cinternal%3E#addresstype) |
| `operator` | [`AddressType`](../wiki/@liquality.evm.%3Cinternal%3E#addresstype) |
| `state` | `boolean` |
| `fee?` | [`FeeType`](../wiki/@liquality.evm.%3Cinternal%3E#feetype) |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.evm.%3Cinternal%3E.Transaction)<`TransactionResponse`\>\>

#### Overrides

[default](../wiki/@liquality.evm.%3Cinternal%3E.default).[approveAll](../wiki/@liquality.evm.%3Cinternal%3E.default#approveall)

#### Defined in

[evm/lib/nft/EvmNftProvider.ts:138](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/evm/lib/nft/EvmNftProvider.ts#L138)

___

### balanceOf

▸ **balanceOf**(`contractAddress`, `owners`, `tokenIDs`): `Promise`<`BigNumber` \| `BigNumber`[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `contractAddress` | [`AddressType`](../wiki/@liquality.evm.%3Cinternal%3E#addresstype) |
| `owners` | [`AddressType`](../wiki/@liquality.evm.%3Cinternal%3E#addresstype)[] |
| `tokenIDs` | `number`[] |

#### Returns

`Promise`<`BigNumber` \| `BigNumber`[]\>

#### Overrides

[default](../wiki/@liquality.evm.%3Cinternal%3E.default).[balanceOf](../wiki/@liquality.evm.%3Cinternal%3E.default#balanceof)

#### Defined in

[evm/lib/nft/EvmNftProvider.ts:78](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/evm/lib/nft/EvmNftProvider.ts#L78)

___

### fetch

▸ **fetch**(): `Promise`<`any`\>

#### Returns

`Promise`<`any`\>

#### Overrides

[default](../wiki/@liquality.evm.%3Cinternal%3E.default).[fetch](../wiki/@liquality.evm.%3Cinternal%3E.default#fetch)

#### Defined in

[evm/lib/nft/EvmNftProvider.ts:149](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/evm/lib/nft/EvmNftProvider.ts#L149)

___

### getWallet

▸ **getWallet**(): [`default`](../wiki/@liquality.evm.%3Cinternal%3E.default)<`BaseProvider`, `Signer`\>

#### Returns

[`default`](../wiki/@liquality.evm.%3Cinternal%3E.default)<`BaseProvider`, `Signer`\>

#### Inherited from

[default](../wiki/@liquality.evm.%3Cinternal%3E.default).[getWallet](../wiki/@liquality.evm.%3Cinternal%3E.default#getwallet)

#### Defined in

client/dist/lib/Nft.d.ts:7

___

### isApprovedForAll

▸ **isApprovedForAll**(`contractAddress`, `operator`): `Promise`<`boolean`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `contractAddress` | [`AddressType`](../wiki/@liquality.evm.%3Cinternal%3E#addresstype) |
| `operator` | [`AddressType`](../wiki/@liquality.evm.%3Cinternal%3E#addresstype) |

#### Returns

`Promise`<`boolean`\>

#### Overrides

[default](../wiki/@liquality.evm.%3Cinternal%3E.default).[isApprovedForAll](../wiki/@liquality.evm.%3Cinternal%3E.default#isapprovedforall)

#### Defined in

[evm/lib/nft/EvmNftProvider.ts:132](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/evm/lib/nft/EvmNftProvider.ts#L132)

___

### setWallet

▸ **setWallet**(`wallet`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `wallet` | [`default`](../wiki/@liquality.evm.%3Cinternal%3E.default)<`BaseProvider`, `Signer`\> |

#### Returns

`void`

#### Inherited from

[default](../wiki/@liquality.evm.%3Cinternal%3E.default).[setWallet](../wiki/@liquality.evm.%3Cinternal%3E.default#setwallet)

#### Defined in

client/dist/lib/Nft.d.ts:6

___

### transfer

▸ **transfer**(`contractAddress`, `receiver`, `tokenIDs`, `amounts?`, `data?`, `fee?`): `Promise`<[`Transaction`](../wiki/@liquality.evm.%3Cinternal%3E.Transaction)<`TransactionResponse`\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `contractAddress` | [`AddressType`](../wiki/@liquality.evm.%3Cinternal%3E#addresstype) |
| `receiver` | [`AddressType`](../wiki/@liquality.evm.%3Cinternal%3E#addresstype) |
| `tokenIDs` | `number`[] |
| `amounts?` | `number`[] |
| `data?` | `string` |
| `fee?` | [`FeeType`](../wiki/@liquality.evm.%3Cinternal%3E#feetype) |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.evm.%3Cinternal%3E.Transaction)<`TransactionResponse`\>\>

#### Overrides

[default](../wiki/@liquality.evm.%3Cinternal%3E.default).[transfer](../wiki/@liquality.evm.%3Cinternal%3E.default#transfer)

#### Defined in

[evm/lib/nft/EvmNftProvider.ts:32](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/evm/lib/nft/EvmNftProvider.ts#L32)
