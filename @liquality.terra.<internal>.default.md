# Class: default

[@liquality/terra](../wiki/@liquality.terra).[<internal>](../wiki/@liquality.terra.%3Cinternal%3E).default

## Table of contents

### Constructors

- [constructor](../wiki/@liquality.terra.%3Cinternal%3E.default#constructor)

### Methods

- [nodeGet](../wiki/@liquality.terra.%3Cinternal%3E.default#nodeget)
- [nodePost](../wiki/@liquality.terra.%3Cinternal%3E.default#nodepost)

## Constructors

### constructor

• **new default**(`config`)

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
