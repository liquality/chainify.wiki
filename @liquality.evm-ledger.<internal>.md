# Namespace: <internal\>

[@liquality/evm-ledger](../wiki/@liquality.evm-ledger).<internal>

## Table of contents

### Enumerations

- [ChainId](../wiki/@liquality.evm-ledger.%3Cinternal%3E.ChainId)
- [TxStatus](../wiki/@liquality.evm-ledger.%3Cinternal%3E.TxStatus)

### Classes

- [Address](../wiki/@liquality.evm-ledger.%3Cinternal%3E.Address)
- [EvmBaseWalletProvider](../wiki/@liquality.evm-ledger.%3Cinternal%3E.EvmBaseWalletProvider)
- [LedgerProvider](../wiki/@liquality.evm-ledger.%3Cinternal%3E.LedgerProvider)
- [default](../wiki/@liquality.evm-ledger.%3Cinternal%3E.default)
- [default](../wiki/@liquality.evm-ledger.%3Cinternal%3E.default)
- [default](../wiki/@liquality.evm-ledger.%3Cinternal%3E.default)

### Interfaces

- [Asset](../wiki/@liquality.evm-ledger.%3Cinternal%3E.Asset)
- [Block](../wiki/@liquality.evm-ledger.%3Cinternal%3E.Block)
- [ChainProvider](../wiki/@liquality.evm-ledger.%3Cinternal%3E.ChainProvider)
- [CreateOptions](../wiki/@liquality.evm-ledger.%3Cinternal%3E.CreateOptions)
- [EIP1559Fee](../wiki/@liquality.evm-ledger.%3Cinternal%3E.EIP1559Fee)
- [FeeDetail](../wiki/@liquality.evm-ledger.%3Cinternal%3E.FeeDetail)
- [FeeDetails](../wiki/@liquality.evm-ledger.%3Cinternal%3E.FeeDetails)
- [FeeProvider](../wiki/@liquality.evm-ledger.%3Cinternal%3E.FeeProvider)
- [IApp](../wiki/@liquality.evm-ledger.%3Cinternal%3E.IApp)
- [Network](../wiki/@liquality.evm-ledger.%3Cinternal%3E.Network)
- [Transaction](../wiki/@liquality.evm-ledger.%3Cinternal%3E.Transaction)
- [WalletProvider](../wiki/@liquality.evm-ledger.%3Cinternal%3E.WalletProvider)

### Type aliases

- [AddressType](../wiki/@liquality.evm-ledger.%3Cinternal%3E#addresstype)
- [AssetType](../wiki/@liquality.evm-ledger.%3Cinternal%3E#assettype)
- [EthereumTransactionRequest](../wiki/@liquality.evm-ledger.%3Cinternal%3E#ethereumtransactionrequest)
- [FeeType](../wiki/@liquality.evm-ledger.%3Cinternal%3E#feetype)
- [GetAddressesFuncType](../wiki/@liquality.evm-ledger.%3Cinternal%3E#getaddressesfunctype)
- [Newable](../wiki/@liquality.evm-ledger.%3Cinternal%3E#newable)
- [TransactionRequest](../wiki/@liquality.evm-ledger.%3Cinternal%3E#transactionrequest)

## Type aliases

### AddressType

Ƭ **AddressType**: [`Address`](../wiki/@liquality.evm-ledger.%3Cinternal%3E.Address) \| `string`

#### Defined in

types/dist/lib/Address.d.ts:14

___

### AssetType

Ƭ **AssetType**: ``"native"`` \| ``"erc20"``

#### Defined in

types/dist/lib/Asset.d.ts:14

___

### EthereumTransactionRequest

Ƭ **EthereumTransactionRequest**: [`TransactionRequest`](../wiki/@liquality.evm-ledger.%3Cinternal%3E#transactionrequest) & { `chainId?`: `number` ; `from?`: [`AddressType`](../wiki/@liquality.evm-ledger.%3Cinternal%3E#addresstype) ; `gasLimit?`: `number` ; `gasPrice?`: `number` ; `maxFeePerGas?`: `number` ; `maxPriorityFeePerGas?`: `number` ; `nonce?`: `number` ; `type?`: `number`  }

#### Defined in

evm/dist/lib/types.d.ts:8

___

### FeeType

Ƭ **FeeType**: [`EIP1559Fee`](../wiki/@liquality.evm-ledger.%3Cinternal%3E.EIP1559Fee) \| `number`

#### Defined in

types/dist/lib/Fees.d.ts:8

___

### GetAddressesFuncType

Ƭ **GetAddressesFuncType**: (`start?`: `number`, `numAddresses?`: `number`, `change?`: `boolean`) => `Promise`<[`Address`](../wiki/@liquality.evm-ledger.%3Cinternal%3E.Address)[]\>

#### Type declaration

▸ (`start?`, `numAddresses?`, `change?`): `Promise`<[`Address`](../wiki/@liquality.evm-ledger.%3Cinternal%3E.Address)[]\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `start?` | `number` |
| `numAddresses?` | `number` |
| `change?` | `boolean` |

##### Returns

`Promise`<[`Address`](../wiki/@liquality.evm-ledger.%3Cinternal%3E.Address)[]\>

#### Defined in

hw-ledger/dist/lib/types.d.ts:18

___

### Newable

Ƭ **Newable**<`T`\>: `Object`

#### Type parameters

| Name |
| :------ |
| `T` |

#### Defined in

hw-ledger/dist/lib/types.d.ts:12

___

### TransactionRequest

Ƭ **TransactionRequest**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `asset?` | [`Asset`](../wiki/@liquality.evm-ledger.%3Cinternal%3E.Asset) |
| `data?` | `string` |
| `fee?` | [`FeeType`](../wiki/@liquality.evm-ledger.%3Cinternal%3E#feetype) |
| `feeAsset?` | [`Asset`](../wiki/@liquality.evm-ledger.%3Cinternal%3E.Asset) |
| `to?` | [`AddressType`](../wiki/@liquality.evm-ledger.%3Cinternal%3E#addresstype) |
| `value?` | `BigNumber` |

#### Defined in

types/dist/lib/Transaction.d.ts:28
