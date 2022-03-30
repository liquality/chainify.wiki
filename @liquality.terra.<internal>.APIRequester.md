# Class: APIRequester

[@liquality/terra](../wiki/@liquality.terra).[<internal>](../wiki/@liquality.terra.%3Cinternal%3E).APIRequester

## Table of contents

### Constructors

- [constructor](../wiki/@liquality.terra.%3Cinternal%3E.APIRequester#constructor)

### Methods

- [get](../wiki/@liquality.terra.%3Cinternal%3E.APIRequester#get)
- [getRaw](../wiki/@liquality.terra.%3Cinternal%3E.APIRequester#getraw)
- [post](../wiki/@liquality.terra.%3Cinternal%3E.APIRequester#post)
- [postRaw](../wiki/@liquality.terra.%3Cinternal%3E.APIRequester#postraw)

## Constructors

### constructor

• **new APIRequester**(`baseURL`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `baseURL` | `string` |

#### Defined in

[terra/lib/chain/TerraChainProvider.ts:96](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/terra/lib/chain/TerraChainProvider.ts#L96)

## Methods

### get

▸ **get**<`T`\>(`endpoint`, `params?`): `Promise`<`T`\>

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `endpoint` | `string` |
| `params?` | `URLSearchParams` \| [`APIParams`](../wiki/@liquality.terra.%3Cinternal%3E#apiparams) |

#### Returns

`Promise`<`T`\>

#### Defined in

[terra/lib/chain/TerraChainProvider.ts:98](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/terra/lib/chain/TerraChainProvider.ts#L98)

___

### getRaw

▸ **getRaw**<`T`\>(`endpoint`, `params?`): `Promise`<`T`\>

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `endpoint` | `string` |
| `params?` | `URLSearchParams` \| [`APIParams`](../wiki/@liquality.terra.%3Cinternal%3E#apiparams) |

#### Returns

`Promise`<`T`\>

#### Defined in

[terra/lib/chain/TerraChainProvider.ts:97](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/terra/lib/chain/TerraChainProvider.ts#L97)

___

### post

▸ **post**<`T`\>(`endpoint`, `data?`): `Promise`<`T`\>

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `endpoint` | `string` |
| `data?` | `any` |

#### Returns

`Promise`<`T`\>

#### Defined in

[terra/lib/chain/TerraChainProvider.ts:100](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/terra/lib/chain/TerraChainProvider.ts#L100)

___

### postRaw

▸ **postRaw**<`T`\>(`endpoint`, `data?`): `Promise`<`T`\>

#### Type parameters

| Name |
| :------ |
| `T` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `endpoint` | `string` |
| `data?` | `any` |

#### Returns

`Promise`<`T`\>

#### Defined in

[terra/lib/chain/TerraChainProvider.ts:99](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/terra/lib/chain/TerraChainProvider.ts#L99)
