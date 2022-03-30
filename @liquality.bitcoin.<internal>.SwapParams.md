# Interface: SwapParams

[@liquality/bitcoin](../wiki/@liquality.bitcoin).[<internal>](../wiki/@liquality.bitcoin.%3Cinternal%3E).SwapParams

## Table of contents

### Properties

- [asset](../wiki/@liquality.bitcoin.%3Cinternal%3E.SwapParams#asset)
- [expiration](../wiki/@liquality.bitcoin.%3Cinternal%3E.SwapParams#expiration)
- [recipientAddress](../wiki/@liquality.bitcoin.%3Cinternal%3E.SwapParams#recipientaddress)
- [refundAddress](../wiki/@liquality.bitcoin.%3Cinternal%3E.SwapParams#refundaddress)
- [secretHash](../wiki/@liquality.bitcoin.%3Cinternal%3E.SwapParams#secrethash)
- [value](../wiki/@liquality.bitcoin.%3Cinternal%3E.SwapParams#value)

## Properties

### asset

• **asset**: [`Asset`](../wiki/@liquality.bitcoin.%3Cinternal%3E.Asset)

#### Defined in

types/dist/lib/Swap.d.ts:5

___

### expiration

• **expiration**: `number`

Expiration of the swap

#### Defined in

types/dist/lib/Swap.d.ts:25

___

### recipientAddress

• **recipientAddress**: [`AddressType`](../wiki/@liquality.bitcoin.%3Cinternal%3E#addresstype)

Recepient address of the swap

#### Defined in

types/dist/lib/Swap.d.ts:13

___

### refundAddress

• **refundAddress**: [`AddressType`](../wiki/@liquality.bitcoin.%3Cinternal%3E#addresstype)

Refund address of the swap

#### Defined in

types/dist/lib/Swap.d.ts:17

___

### secretHash

• **secretHash**: `string`

Secret Hash

#### Defined in

types/dist/lib/Swap.d.ts:21

___

### value

• **value**: `BigNumber`

The amount of native value locked in the swap

#### Defined in

types/dist/lib/Swap.d.ts:9
