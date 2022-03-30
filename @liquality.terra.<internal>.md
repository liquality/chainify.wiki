# Namespace: <internal\>

[@liquality/terra](../wiki/@liquality.terra).<internal>

## Table of contents

### Enumerations

- [ChainId](../wiki/@liquality.terra.%3Cinternal%3E.ChainId)
- [TxStatus](../wiki/@liquality.terra.%3Cinternal%3E.TxStatus)

### Classes

- [APIRequester](../wiki/@liquality.terra.%3Cinternal%3E.APIRequester)
- [Address](../wiki/@liquality.terra.%3Cinternal%3E.Address)
- [default](../wiki/@liquality.terra.%3Cinternal%3E.default)
- [default](../wiki/@liquality.terra.%3Cinternal%3E.default)
- [default](../wiki/@liquality.terra.%3Cinternal%3E.default)
- [default](../wiki/@liquality.terra.%3Cinternal%3E.default)
- [default](../wiki/@liquality.terra.%3Cinternal%3E.default)

### Interfaces

- [Asset](../wiki/@liquality.terra.%3Cinternal%3E.Asset)
- [Block](../wiki/@liquality.terra.%3Cinternal%3E.Block)
- [ChainProvider](../wiki/@liquality.terra.%3Cinternal%3E.ChainProvider)
- [EIP1559Fee](../wiki/@liquality.terra.%3Cinternal%3E.EIP1559Fee)
- [Event](../wiki/@liquality.terra.%3Cinternal%3E.Event)
- [FeeDetail](../wiki/@liquality.terra.%3Cinternal%3E.FeeDetail)
- [FeeDetails](../wiki/@liquality.terra.%3Cinternal%3E.FeeDetails)
- [FeeProvider](../wiki/@liquality.terra.%3Cinternal%3E.FeeProvider)
- [LcdTx](../wiki/@liquality.terra.%3Cinternal%3E.LcdTx)
- [Log](../wiki/@liquality.terra.%3Cinternal%3E.Log)
- [Message](../wiki/@liquality.terra.%3Cinternal%3E.Message)
- [Network](../wiki/@liquality.terra.%3Cinternal%3E.Network)
- [Signature](../wiki/@liquality.terra.%3Cinternal%3E.Signature)
- [SwapParams](../wiki/@liquality.terra.%3Cinternal%3E.SwapParams)
- [SwapProvider](../wiki/@liquality.terra.%3Cinternal%3E.SwapProvider)
- [Transaction](../wiki/@liquality.terra.%3Cinternal%3E.Transaction)
- [Value](../wiki/@liquality.terra.%3Cinternal%3E.Value)
- [WalletProvider](../wiki/@liquality.terra.%3Cinternal%3E.WalletProvider)

### Type aliases

- [APIParams](../wiki/@liquality.terra.%3Cinternal%3E#apiparams)
- [AddressType](../wiki/@liquality.terra.%3Cinternal%3E#addresstype)
- [AssetType](../wiki/@liquality.terra.%3Cinternal%3E#assettype)
- [FeeType](../wiki/@liquality.terra.%3Cinternal%3E#feetype)
- [TransactionRequest](../wiki/@liquality.terra.%3Cinternal%3E#transactionrequest)

## Type aliases

### APIParams

Ƭ **APIParams**: `Record`<`string`, `string` \| `number` \| ``null`` \| `undefined`\>

#### Defined in

[terra/lib/chain/TerraChainProvider.ts:92](https://github.com/liquality/chainabstractionlayer/blob/af34b552/packages/terra/lib/chain/TerraChainProvider.ts#L92)

___

### AddressType

Ƭ **AddressType**: [`Address`](../wiki/@liquality.terra.%3Cinternal%3E.Address) \| `string`

#### Defined in

types/dist/lib/Address.d.ts:14

___

### AssetType

Ƭ **AssetType**: ``"native"`` \| ``"erc20"``

#### Defined in

types/dist/lib/Asset.d.ts:14

___

### FeeType

Ƭ **FeeType**: [`EIP1559Fee`](../wiki/@liquality.terra.%3Cinternal%3E.EIP1559Fee) \| `number`

#### Defined in

types/dist/lib/Fees.d.ts:8

___

### TransactionRequest

Ƭ **TransactionRequest**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `asset?` | [`Asset`](../wiki/@liquality.terra.%3Cinternal%3E.Asset) |
| `data?` | `string` |
| `fee?` | [`FeeType`](../wiki/@liquality.terra.%3Cinternal%3E#feetype) |
| `feeAsset?` | [`Asset`](../wiki/@liquality.terra.%3Cinternal%3E.Asset) |
| `to?` | [`AddressType`](../wiki/@liquality.terra.%3Cinternal%3E#addresstype) |
| `value?` | `BigNumber` |

#### Defined in

types/dist/lib/Transaction.d.ts:28
