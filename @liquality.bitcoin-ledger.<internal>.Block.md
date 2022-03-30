# Interface: Block<BlockType, TransactionType\>

[@liquality/bitcoin-ledger](../wiki/@liquality.bitcoin-ledger).[<internal>](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E).Block

## Type parameters

| Name | Type |
| :------ | :------ |
| `BlockType` | `any` |
| `TransactionType` | `any` |

## Table of contents

### Properties

- [\_raw](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Block#_raw)
- [difficulty](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Block#difficulty)
- [hash](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Block#hash)
- [nonce](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Block#nonce)
- [number](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Block#number)
- [parentHash](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Block#parenthash)
- [size](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Block#size)
- [timestamp](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Block#timestamp)
- [transactions](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Block#transactions)

## Properties

### \_raw

• **\_raw**: `BlockType`

#### Defined in

types/dist/lib/Block.d.ts:11

___

### difficulty

• `Optional` **difficulty**: `number`

#### Defined in

types/dist/lib/Block.d.ts:7

___

### hash

• **hash**: `string`

#### Defined in

types/dist/lib/Block.d.ts:4

___

### nonce

• `Optional` **nonce**: `number`

#### Defined in

types/dist/lib/Block.d.ts:8

___

### number

• **number**: `number`

#### Defined in

types/dist/lib/Block.d.ts:3

___

### parentHash

• `Optional` **parentHash**: `string`

#### Defined in

types/dist/lib/Block.d.ts:6

___

### size

• `Optional` **size**: `number`

#### Defined in

types/dist/lib/Block.d.ts:9

___

### timestamp

• **timestamp**: `number`

#### Defined in

types/dist/lib/Block.d.ts:5

___

### transactions

• `Optional` **transactions**: [`Transaction`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Transaction)<`TransactionType`\>[]

#### Defined in

types/dist/lib/Block.d.ts:10
