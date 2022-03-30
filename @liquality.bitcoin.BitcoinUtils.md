# Namespace: BitcoinUtils

[@liquality/bitcoin](../wiki/@liquality.bitcoin).BitcoinUtils

## Table of contents

### Type aliases

- [CoinSelectTarget](../wiki/@liquality.bitcoin.BitcoinUtils#coinselecttarget)

### Variables

- [AddressTypes](../wiki/@liquality.bitcoin.BitcoinUtils#addresstypes)

### Functions

- [calculateFee](../wiki/@liquality.bitcoin.BitcoinUtils#calculatefee)
- [compressPubKey](../wiki/@liquality.bitcoin.BitcoinUtils#compresspubkey)
- [decodeRawTransaction](../wiki/@liquality.bitcoin.BitcoinUtils#decoderawtransaction)
- [getPubKeyHash](../wiki/@liquality.bitcoin.BitcoinUtils#getpubkeyhash)
- [normalizeTransactionObject](../wiki/@liquality.bitcoin.BitcoinUtils#normalizetransactionobject)
- [selectCoins](../wiki/@liquality.bitcoin.BitcoinUtils#selectcoins)
- [validateAddress](../wiki/@liquality.bitcoin.BitcoinUtils#validateaddress)
- [witnessStackToScriptWitness](../wiki/@liquality.bitcoin.BitcoinUtils#witnessstacktoscriptwitness)

## Type aliases

### CoinSelectTarget

Ƭ **CoinSelectTarget**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `id?` | `string` |
| `script?` | `Buffer` |
| `value` | `number` |

#### Defined in

[bitcoin/lib/utils.ts:30](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/bitcoin/lib/utils.ts#L30)

## Variables

### AddressTypes

• `Const` **AddressTypes**: `string`[]

#### Defined in

[bitcoin/lib/utils.ts:10](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/bitcoin/lib/utils.ts#L10)

## Functions

### calculateFee

▸ **calculateFee**(`numInputs`, `numOutputs`, `feePerByte`): `number`

#### Parameters

| Name | Type |
| :------ | :------ |
| `numInputs` | `number` |
| `numOutputs` | `number` |
| `feePerByte` | `number` |

#### Returns

`number`

#### Defined in

[bitcoin/lib/utils.ts:12](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/bitcoin/lib/utils.ts#L12)

___

### compressPubKey

▸ **compressPubKey**(`pubKey`): `string`

Get compressed pubKey from pubKey.

#### Parameters

| Name | Type | Description |
| :------ | :------ | :------ |
| `pubKey` | `string` | 65 byte string with prefix, x, y. |

#### Returns

`string`

the compressed pubKey of uncompressed pubKey.

#### Defined in

[bitcoin/lib/utils.ts:21](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/bitcoin/lib/utils.ts#L21)

___

### decodeRawTransaction

▸ **decodeRawTransaction**(`hex`, `network`): [`Transaction`](../wiki/@liquality.bitcoin.BitcoinTypes.Transaction)

#### Parameters

| Name | Type |
| :------ | :------ |
| `hex` | `string` |
| `network` | [`BitcoinNetwork`](../wiki/@liquality.bitcoin.BitcoinTypes.BitcoinNetwork) |

#### Returns

[`Transaction`](../wiki/@liquality.bitcoin.BitcoinTypes.Transaction)

#### Defined in

[bitcoin/lib/utils.ts:74](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/bitcoin/lib/utils.ts#L74)

___

### getPubKeyHash

▸ **getPubKeyHash**(`address`, `network`): `Buffer`

#### Parameters

| Name | Type |
| :------ | :------ |
| `address` | `string` |
| `network` | [`BitcoinNetwork`](../wiki/@liquality.bitcoin.BitcoinTypes.BitcoinNetwork) |

#### Returns

`Buffer`

#### Defined in

[bitcoin/lib/utils.ts:194](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/bitcoin/lib/utils.ts#L194)

___

### normalizeTransactionObject

▸ **normalizeTransactionObject**(`tx`, `fee`, `block?`): [`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<[`Transaction`](../wiki/@liquality.bitcoin.BitcoinTypes.Transaction)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `tx` | [`Transaction`](../wiki/@liquality.bitcoin.BitcoinTypes.Transaction) |
| `fee` | `number` |
| `block?` | `Object` |
| `block.hash` | `string` |
| `block.number` | `number` |

#### Returns

[`Transaction`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)<[`Transaction`](../wiki/@liquality.bitcoin.BitcoinTypes.Transaction)\>

#### Defined in

[bitcoin/lib/utils.ts:129](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/bitcoin/lib/utils.ts#L129)

___

### selectCoins

▸ **selectCoins**(`utxos`, `targets`, `feePerByte`, `fixedInputs?`): `Object`

#### Parameters

| Name | Type | Default value |
| :------ | :------ | :------ |
| `utxos` | [`UTXO`](../wiki/@liquality.bitcoin.BitcoinTypes.UTXO)[] | `undefined` |
| `targets` | [`CoinSelectTarget`](../wiki/@liquality.bitcoin.BitcoinUtils#coinselecttarget)[] | `undefined` |
| `feePerByte` | `number` | `undefined` |
| `fixedInputs` | [`UTXO`](../wiki/@liquality.bitcoin.BitcoinTypes.UTXO)[] | `[]` |

#### Returns

`Object`

| Name | Type |
| :------ | :------ |
| `change` | [`CoinSelectTarget`](../wiki/@liquality.bitcoin.BitcoinUtils#coinselecttarget) |
| `fee` | `number` |
| `inputs` | [`UTXO`](../wiki/@liquality.bitcoin.BitcoinTypes.UTXO)[] |
| `outputs` | [`CoinSelectTarget`](../wiki/@liquality.bitcoin.BitcoinUtils#coinselecttarget)[] |

#### Defined in

[bitcoin/lib/utils.ts:45](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/bitcoin/lib/utils.ts#L45)

___

### validateAddress

▸ **validateAddress**(`_address`, `network`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `_address` | [`AddressType`](../wiki/@liquality.bitcoin.%3Cinternal%3E#addresstype) |
| `network` | [`BitcoinNetwork`](../wiki/@liquality.bitcoin.BitcoinTypes.BitcoinNetwork) |

#### Returns

`void`

#### Defined in

[bitcoin/lib/utils.ts:210](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/bitcoin/lib/utils.ts#L210)

___

### witnessStackToScriptWitness

▸ **witnessStackToScriptWitness**(`witness`): `Buffer`

#### Parameters

| Name | Type |
| :------ | :------ |
| `witness` | `Buffer`[] |

#### Returns

`Buffer`

#### Defined in

[bitcoin/lib/utils.ts:164](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/bitcoin/lib/utils.ts#L164)
