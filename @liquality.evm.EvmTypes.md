# Namespace: EvmTypes

[@liquality/evm](../wiki/@liquality.evm).EvmTypes

## Table of contents

### Enumerations

- [NftTypes](../wiki/@liquality.evm.EvmTypes.NftTypes)

### Interfaces

- [EvmSwapOptions](../wiki/@liquality.evm.EvmTypes.EvmSwapOptions)

### Type aliases

- [EthereumFeeData](../wiki/@liquality.evm.EvmTypes#ethereumfeedata)
- [EthereumTransactionRequest](../wiki/@liquality.evm.EvmTypes#ethereumtransactionrequest)

## Type aliases

### EthereumFeeData

Ƭ **EthereumFeeData**: [`FeeType`](../wiki/@liquality.evm.%3Cinternal%3E#feetype) & { `gasPrice?`: ``null`` \| `number` ; `maxFeePerGas?`: ``null`` \| `number` ; `maxPriorityFeePerGas?`: ``null`` \| `number`  }

#### Defined in

[evm/lib/types.ts:21](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/evm/lib/types.ts#L21)

___

### EthereumTransactionRequest

Ƭ **EthereumTransactionRequest**: [`TransactionRequest`](../wiki/@liquality.evm.%3Cinternal%3E#transactionrequest) & { `chainId?`: `number` ; `from?`: [`AddressType`](../wiki/@liquality.evm.%3Cinternal%3E#addresstype) ; `gasLimit?`: `number` ; `gasPrice?`: `number` ; `maxFeePerGas?`: `number` ; `maxPriorityFeePerGas?`: `number` ; `nonce?`: `number` ; `type?`: `number`  }

#### Defined in

[evm/lib/types.ts:10](https://github.com/liquality/chainabstractionlayer/blob/51034fd3/packages/evm/lib/types.ts#L10)
