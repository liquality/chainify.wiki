# Namespace: <internal\>

[@liquality/bitcoin](../wiki/@liquality.bitcoin).<internal>

## Table of contents

### Enumerations

- [AddressSearchType](../wiki/@liquality.bitcoin.%3Cinternal%3E.AddressSearchType)
- [ChainId](../wiki/@liquality.bitcoin.%3Cinternal%3E.ChainId)
- [TxStatus](../wiki/@liquality.bitcoin.%3Cinternal%3E.TxStatus)

### Classes

- [Address](../wiki/@liquality.bitcoin.%3Cinternal%3E.Address)
- [Chain](../wiki/@liquality.bitcoin.%3Cinternal%3E.Chain)
- [Fee](../wiki/@liquality.bitcoin.%3Cinternal%3E.Fee)
- [HttpClient](../wiki/@liquality.bitcoin.%3Cinternal%3E.HttpClient)
- [JsonRpcProvider](../wiki/@liquality.bitcoin.%3Cinternal%3E.JsonRpcProvider)
- [Swap](../wiki/@liquality.bitcoin.%3Cinternal%3E.Swap)
- [Wallet](../wiki/@liquality.bitcoin.%3Cinternal%3E.Wallet)

### Interfaces

- [Asset](../wiki/@liquality.bitcoin.%3Cinternal%3E.Asset)
- [Block](../wiki/@liquality.bitcoin.%3Cinternal%3E.Block)
- [ChainProvider](../wiki/@liquality.bitcoin.%3Cinternal%3E.ChainProvider)
- [EIP1559Fee](../wiki/@liquality.bitcoin.%3Cinternal%3E.EIP1559Fee)
- [EsploraBatchApiProviderOptions](../wiki/@liquality.bitcoin.%3Cinternal%3E.EsploraBatchApiProviderOptions)
- [FeeDetail](../wiki/@liquality.bitcoin.%3Cinternal%3E.FeeDetail)
- [FeeDetails](../wiki/@liquality.bitcoin.%3Cinternal%3E.FeeDetails)
- [FeeProvider](../wiki/@liquality.bitcoin.%3Cinternal%3E.FeeProvider)
- [IBitcoinWallet](../wiki/@liquality.bitcoin.%3Cinternal%3E.IBitcoinWallet)
- [Network](../wiki/@liquality.bitcoin.%3Cinternal%3E.Network)
- [SwapParams](../wiki/@liquality.bitcoin.%3Cinternal%3E.SwapParams)
- [SwapProvider](../wiki/@liquality.bitcoin.%3Cinternal%3E.SwapProvider)
- [Transaction](../wiki/@liquality.bitcoin.%3Cinternal%3E.Transaction)
- [WalletProvider](../wiki/@liquality.bitcoin.%3Cinternal%3E.WalletProvider)

### Type aliases

- [AddressType](../wiki/@liquality.bitcoin.%3Cinternal%3E#addresstype)
- [AssetType](../wiki/@liquality.bitcoin.%3Cinternal%3E#assettype)
- [DerivationCache](../wiki/@liquality.bitcoin.%3Cinternal%3E#derivationcache)
- [FeeType](../wiki/@liquality.bitcoin.%3Cinternal%3E#feetype)
- [TransactionRequest](../wiki/@liquality.bitcoin.%3Cinternal%3E#transactionrequest)

## Type aliases

### AddressType

Ƭ **AddressType**: [`Address`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Address) \| `string`

#### Defined in

types/dist/lib/Address.d.ts:14

___

### AssetType

Ƭ **AssetType**: ``"native"`` \| ``"erc20"``

#### Defined in

types/dist/lib/Asset.d.ts:14

___

### DerivationCache

Ƭ **DerivationCache**: `Object`

#### Index signature

▪ [index: `string`]: [`Address`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Address)

#### Defined in

[bitcoin/lib/wallet/BitcoinBaseWallet.ts:31](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/bitcoin/lib/wallet/BitcoinBaseWallet.ts#L31)

___

### FeeType

Ƭ **FeeType**: [`EIP1559Fee`](../wiki/@liquality.bitcoin.%3Cinternal%3E.EIP1559Fee) \| `number`

#### Defined in

types/dist/lib/Fees.d.ts:8

___

### TransactionRequest

Ƭ **TransactionRequest**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `asset?` | [`Asset`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Asset) |
| `data?` | `string` |
| `fee?` | [`FeeType`](../wiki/@liquality.bitcoin.%3Cinternal%3E#feetype) |
| `feeAsset?` | [`Asset`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Asset) |
| `to?` | [`AddressType`](../wiki/@liquality.bitcoin.%3Cinternal%3E#addresstype) |
| `value?` | `BigNumber` |

#### Defined in

types/dist/lib/Transaction.d.ts:28
