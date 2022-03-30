# Namespace: <internal\>

[@liquality/client](../wiki/@liquality.client).<internal>

## Table of contents

### Enumerations

- [ChainId](../wiki/@liquality.client.%3Cinternal%3E.ChainId)
- [TxStatus](../wiki/@liquality.client.%3Cinternal%3E.TxStatus)

### Classes

- [Address](../wiki/@liquality.client.%3Cinternal%3E.Address)

### Interfaces

- [Asset](../wiki/@liquality.client.%3Cinternal%3E.Asset)
- [Block](../wiki/@liquality.client.%3Cinternal%3E.Block)
- [ChainProvider](../wiki/@liquality.client.%3Cinternal%3E.ChainProvider)
- [EIP1559Fee](../wiki/@liquality.client.%3Cinternal%3E.EIP1559Fee)
- [FeeDetail](../wiki/@liquality.client.%3Cinternal%3E.FeeDetail)
- [FeeDetails](../wiki/@liquality.client.%3Cinternal%3E.FeeDetails)
- [FeeProvider](../wiki/@liquality.client.%3Cinternal%3E.FeeProvider)
- [Network](../wiki/@liquality.client.%3Cinternal%3E.Network)
- [SwapParams](../wiki/@liquality.client.%3Cinternal%3E.SwapParams)
- [SwapProvider](../wiki/@liquality.client.%3Cinternal%3E.SwapProvider)
- [Transaction](../wiki/@liquality.client.%3Cinternal%3E.Transaction)
- [WalletProvider](../wiki/@liquality.client.%3Cinternal%3E.WalletProvider)

### Type aliases

- [AddressType](../wiki/@liquality.client.%3Cinternal%3E#addresstype)
- [AssetType](../wiki/@liquality.client.%3Cinternal%3E#assettype)
- [FeeType](../wiki/@liquality.client.%3Cinternal%3E#feetype)
- [TransactionRequest](../wiki/@liquality.client.%3Cinternal%3E#transactionrequest)

## Type aliases

### AddressType

Ƭ **AddressType**: [`Address`](../wiki/@liquality.client.%3Cinternal%3E.Address) \| `string`

#### Defined in

types/dist/lib/Address.d.ts:14

___

### AssetType

Ƭ **AssetType**: ``"native"`` \| ``"erc20"``

#### Defined in

types/dist/lib/Asset.d.ts:14

___

### FeeType

Ƭ **FeeType**: [`EIP1559Fee`](../wiki/@liquality.client.%3Cinternal%3E.EIP1559Fee) \| `number`

#### Defined in

types/dist/lib/Fees.d.ts:8

___

### TransactionRequest

Ƭ **TransactionRequest**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `asset?` | [`Asset`](../wiki/@liquality.client.%3Cinternal%3E.Asset) |
| `data?` | `string` |
| `fee?` | [`FeeType`](../wiki/@liquality.client.%3Cinternal%3E#feetype) |
| `feeAsset?` | [`Asset`](../wiki/@liquality.client.%3Cinternal%3E.Asset) |
| `to?` | [`AddressType`](../wiki/@liquality.client.%3Cinternal%3E#addresstype) |
| `value?` | `BigNumber` |

#### Defined in

types/dist/lib/Transaction.d.ts:28
