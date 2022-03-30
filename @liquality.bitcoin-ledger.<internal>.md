# Namespace: <internal\>

[@liquality/bitcoin-ledger](../wiki/@liquality.bitcoin-ledger).<internal>

## Table of contents

### Enumerations

- [AddressSearchType](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.AddressSearchType)
- [AddressType](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.AddressType)
- [ChainId](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.ChainId)
- [TxStatus](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.TxStatus)

### Classes

- [Address](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Address)
- [BitcoinBaseChainProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseChainProvider)
- [BitcoinBaseWalletProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinBaseWalletProvider)
- [LedgerProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.LedgerProvider)
- [default](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.default)
- [default](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.default)
- [default](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.default)

### Interfaces

- [Asset](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Asset)
- [BitcoinNetwork](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinNetwork)
- [BitcoinNodeWalletOptions](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinNodeWalletOptions)
- [BitcoinWalletProviderOptions](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.BitcoinWalletProviderOptions)
- [Block](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Block)
- [ChainProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.ChainProvider)
- [CreateOptions](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.CreateOptions)
- [EIP1559Fee](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.EIP1559Fee)
- [FeeDetail](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.FeeDetail)
- [FeeDetails](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.FeeDetails)
- [FeeProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.FeeProvider)
- [IApp](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.IApp)
- [Input](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Input)
- [Network](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Network)
- [Output](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Output)
- [OutputTarget](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.OutputTarget)
- [P2SHInput](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.P2SHInput)
- [PsbtInputTarget](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.PsbtInputTarget)
- [ScriptPubKey](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.ScriptPubKey)
- [Transaction](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Transaction)
- [Transaction](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Transaction)
- [UTXO](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.UTXO)
- [WalletProvider](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.WalletProvider)

### Type aliases

- [AddressTxCounts](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E#addresstxcounts)
- [AddressType](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E#addresstype)
- [AssetType](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E#assettype)
- [CoinSelectTarget](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E#coinselecttarget)
- [DerivationCache](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E#derivationcache)
- [FeeType](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E#feetype)
- [GetAddressesFuncType](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E#getaddressesfunctype)
- [Newable](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E#newable)
- [TransactionRequest](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E#transactionrequest)

## Type aliases

### AddressTxCounts

Ƭ **AddressTxCounts**: `Object`

#### Index signature

▪ [index: `string`]: `number`

#### Defined in

bitcoin/dist/lib/types.d.ts:76

___

### AddressType

Ƭ **AddressType**: [`Address`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Address) \| `string`

#### Defined in

types/dist/lib/Address.d.ts:14

___

### AssetType

Ƭ **AssetType**: ``"native"`` \| ``"erc20"``

#### Defined in

types/dist/lib/Asset.d.ts:14

___

### CoinSelectTarget

Ƭ **CoinSelectTarget**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `id?` | `string` |
| `script?` | `Buffer` |
| `value` | `number` |

#### Defined in

bitcoin/dist/lib/utils.d.ts:18

___

### DerivationCache

Ƭ **DerivationCache**: `Object`

#### Index signature

▪ [index: `string`]: [`Address`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Address)

#### Defined in

bitcoin/dist/lib/wallet/BitcoinBaseWallet.d.ts:14

___

### FeeType

Ƭ **FeeType**: [`EIP1559Fee`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.EIP1559Fee) \| `number`

#### Defined in

types/dist/lib/Fees.d.ts:8

___

### GetAddressesFuncType

Ƭ **GetAddressesFuncType**: (`start?`: `number`, `numAddresses?`: `number`, `change?`: `boolean`) => `Promise`<[`Address`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Address)[]\>

#### Type declaration

▸ (`start?`, `numAddresses?`, `change?`): `Promise`<[`Address`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Address)[]\>

##### Parameters

| Name | Type |
| :------ | :------ |
| `start?` | `number` |
| `numAddresses?` | `number` |
| `change?` | `boolean` |

##### Returns

`Promise`<[`Address`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Address)[]\>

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
| `asset?` | [`Asset`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Asset) |
| `data?` | `string` |
| `fee?` | [`FeeType`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E#feetype) |
| `feeAsset?` | [`Asset`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Asset) |
| `to?` | [`AddressType`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E#addresstype) |
| `value?` | `BigNumber` |

#### Defined in

types/dist/lib/Transaction.d.ts:28
