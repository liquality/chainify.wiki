# Class: HttpClient

[@liquality/near](../wiki/@liquality.near).[<internal>](../wiki/@liquality.near.%3Cinternal%3E).HttpClient

## Table of contents

### Constructors

- [constructor](../wiki/@liquality.near.%3Cinternal%3E.HttpClient#constructor)

### Methods

- [nodeGet](../wiki/@liquality.near.%3Cinternal%3E.HttpClient#nodeget)
- [nodePost](../wiki/@liquality.near.%3Cinternal%3E.HttpClient#nodepost)

## Constructors

### constructor

• **new HttpClient**(`config`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `config` | `AxiosRequestConfig`<`any`\> |

#### Defined in

client/dist/lib/Http.d.ts:4

## Methods

### nodeGet

▸ **nodeGet**<`I`, `O`\>(`url`, `params?`): `Promise`<`O`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `I` | `any` |
| `O` | `any` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `url` | `string` |
| `params?` | `I` |

#### Returns

`Promise`<`O`\>

#### Defined in

client/dist/lib/Http.d.ts:5

___

### nodePost

▸ **nodePost**<`I`, `O`\>(`url`, `data`): `Promise`<`O`\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `I` | `any` |
| `O` | `any` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `url` | `string` |
| `data` | `I` |

#### Returns

`Promise`<`O`\>

#### Defined in

client/dist/lib/Http.d.ts:6
