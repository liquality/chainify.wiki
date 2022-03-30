# Interface: ChainProvider

[@liquality/types](../wiki/@liquality.types).ChainProvider

## Table of contents

### Methods

- [getBalance](../wiki/@liquality.types.ChainProvider#getbalance)
- [getBlockByHash](../wiki/@liquality.types.ChainProvider#getblockbyhash)
- [getBlockByNumber](../wiki/@liquality.types.ChainProvider#getblockbynumber)
- [getBlockHeight](../wiki/@liquality.types.ChainProvider#getblockheight)
- [getTransactionByHash](../wiki/@liquality.types.ChainProvider#gettransactionbyhash)

## Methods

### getBalance

▸ **getBalance**(`addresses`, `assets`): `Promise`<`BigNumber`[]\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `addresses` | [`AddressType`](../wiki/@liquality.types#addresstype)[] |
| `assets` | [`Asset`](../wiki/@liquality.types.Asset)[] |

#### Returns

`Promise`<`BigNumber`[]\>

#### Defined in

[types/lib/Chain.ts:15](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/types/lib/Chain.ts#L15)

___

### getBlockByHash

▸ **getBlockByHash**(`blockHash`, `includeTx?`): `Promise`<[`Block`](../wiki/@liquality.types.Block)<`any`, `any`\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `blockHash` | `string` |
| `includeTx?` | `boolean` |

#### Returns

`Promise`<[`Block`](../wiki/@liquality.types.Block)<`any`, `any`\>\>

#### Defined in

[types/lib/Chain.ts:7](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/types/lib/Chain.ts#L7)

___

### getBlockByNumber

▸ **getBlockByNumber**(`blockNumber`, `includeTx?`): `Promise`<[`Block`](../wiki/@liquality.types.Block)<`any`, `any`\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `blockNumber` | `number` |
| `includeTx?` | `boolean` |

#### Returns

`Promise`<[`Block`](../wiki/@liquality.types.Block)<`any`, `any`\>\>

#### Defined in

[types/lib/Chain.ts:9](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/types/lib/Chain.ts#L9)

___

### getBlockHeight

▸ **getBlockHeight**(): `Promise`<`number`\>

#### Returns

`Promise`<`number`\>

#### Defined in

[types/lib/Chain.ts:11](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/types/lib/Chain.ts#L11)

___

### getTransactionByHash

▸ **getTransactionByHash**(`txHash`): `Promise`<[`Transaction`](../wiki/@liquality.types.Transaction)<`any`\>\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `txHash` | `string` |

#### Returns

`Promise`<[`Transaction`](../wiki/@liquality.types.Transaction)<`any`\>\>

#### Defined in

[types/lib/Chain.ts:13](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/types/lib/Chain.ts#L13)
