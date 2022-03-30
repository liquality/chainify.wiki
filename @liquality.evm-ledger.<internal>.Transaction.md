# Interface: Transaction<TransactionType\>

[@liquality/evm-ledger](../wiki/@liquality.evm-ledger).[<internal>](../wiki/@liquality.evm-ledger.%3Cinternal%3E).Transaction

## Type parameters

| Name | Type |
| :------ | :------ |
| `TransactionType` | `any` |

## Table of contents

### Properties

- [\_raw](../wiki/@liquality.evm-ledger.%3Cinternal%3E.Transaction#_raw)
- [blockHash](../wiki/@liquality.evm-ledger.%3Cinternal%3E.Transaction#blockhash)
- [blockNumber](../wiki/@liquality.evm-ledger.%3Cinternal%3E.Transaction#blocknumber)
- [confirmations](../wiki/@liquality.evm-ledger.%3Cinternal%3E.Transaction#confirmations)
- [data](../wiki/@liquality.evm-ledger.%3Cinternal%3E.Transaction#data)
- [fee](../wiki/@liquality.evm-ledger.%3Cinternal%3E.Transaction#fee)
- [feeAssetCode](../wiki/@liquality.evm-ledger.%3Cinternal%3E.Transaction#feeassetcode)
- [feePrice](../wiki/@liquality.evm-ledger.%3Cinternal%3E.Transaction#feeprice)
- [from](../wiki/@liquality.evm-ledger.%3Cinternal%3E.Transaction#from)
- [hash](../wiki/@liquality.evm-ledger.%3Cinternal%3E.Transaction#hash)
- [logs](../wiki/@liquality.evm-ledger.%3Cinternal%3E.Transaction#logs)
- [secret](../wiki/@liquality.evm-ledger.%3Cinternal%3E.Transaction#secret)
- [status](../wiki/@liquality.evm-ledger.%3Cinternal%3E.Transaction#status)
- [to](../wiki/@liquality.evm-ledger.%3Cinternal%3E.Transaction#to)
- [value](../wiki/@liquality.evm-ledger.%3Cinternal%3E.Transaction#value)
- [valueAsset](../wiki/@liquality.evm-ledger.%3Cinternal%3E.Transaction#valueasset)

## Properties

### \_raw

• **\_raw**: `TransactionType`

#### Defined in

types/dist/lib/Transaction.d.ts:19

___

### blockHash

• `Optional` **blockHash**: `string`

#### Defined in

types/dist/lib/Transaction.d.ts:11

___

### blockNumber

• `Optional` **blockNumber**: `number`

#### Defined in

types/dist/lib/Transaction.d.ts:12

___

### confirmations

• `Optional` **confirmations**: `number`

#### Defined in

types/dist/lib/Transaction.d.ts:13

___

### data

• `Optional` **data**: `string`

#### Defined in

types/dist/lib/Transaction.d.ts:14

___

### fee

• `Optional` **fee**: `number`

#### Defined in

types/dist/lib/Transaction.d.ts:17

___

### feeAssetCode

• `Optional` **feeAssetCode**: `string`

#### Defined in

types/dist/lib/Transaction.d.ts:18

___

### feePrice

• `Optional` **feePrice**: `number`

#### Defined in

types/dist/lib/Transaction.d.ts:16

___

### from

• `Optional` **from**: [`AddressType`](../wiki/@liquality.evm-ledger.%3Cinternal%3E#addresstype)

#### Defined in

types/dist/lib/Transaction.d.ts:9

___

### hash

• **hash**: `string`

#### Defined in

types/dist/lib/Transaction.d.ts:5

___

### logs

• `Optional` **logs**: `any`

#### Defined in

types/dist/lib/Transaction.d.ts:20

___

### secret

• `Optional` **secret**: `string`

#### Defined in

types/dist/lib/Transaction.d.ts:15

___

### status

• `Optional` **status**: [`TxStatus`](../wiki/@liquality.evm-ledger.%3Cinternal%3E.TxStatus)

#### Defined in

types/dist/lib/Transaction.d.ts:10

___

### to

• `Optional` **to**: [`AddressType`](../wiki/@liquality.evm-ledger.%3Cinternal%3E#addresstype)

#### Defined in

types/dist/lib/Transaction.d.ts:8

___

### value

• **value**: `number`

#### Defined in

types/dist/lib/Transaction.d.ts:6

___

### valueAsset

• `Optional` **valueAsset**: `string`

#### Defined in

types/dist/lib/Transaction.d.ts:7
