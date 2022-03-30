# Class: default

[@liquality/bitcoin](../wiki/@liquality.bitcoin).[<internal>](../wiki/@liquality.bitcoin.%3Cinternal%3E).default

## Table of contents

### Constructors

- [constructor](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#constructor)

### Methods

- [send](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#send)
- [defaultUrl](../wiki/@liquality.bitcoin.%3Cinternal%3E.default#defaulturl)

## Constructors

### constructor

• **new default**(`url?`, `username?`, `password?`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `url?` | `string` |
| `username?` | `string` |
| `password?` | `string` |

#### Defined in

client/dist/lib/JsonRpc.d.ts:4

## Methods

### send

▸ **send**(`method`, `params`): `Promise`<`any`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `method` | `string` |
| `params` | `any`[] |

#### Returns

`Promise`<`any`\>

#### Defined in

client/dist/lib/JsonRpc.d.ts:6

___

### defaultUrl

▸ `Static` **defaultUrl**(): `string`

#### Returns

`string`

#### Defined in

client/dist/lib/JsonRpc.d.ts:5
