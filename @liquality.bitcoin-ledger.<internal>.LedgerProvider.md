# Class: LedgerProvider<TApp\>

[@liquality/bitcoin-ledger](../wiki/@liquality.bitcoin-ledger).[<internal>](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E).LedgerProvider

## Type parameters

| Name | Type |
| :------ | :------ |
| `TApp` | extends [`IApp`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.IApp) |

## Table of contents

### Constructors

- [constructor](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.LedgerProvider#constructor)

### Properties

- [\_appInstance](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.LedgerProvider#_appinstance)
- [\_transport](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.LedgerProvider#_transport)

### Methods

- [errorProxy](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.LedgerProvider#errorproxy)
- [getApp](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.LedgerProvider#getapp)
- [getConnectedNetwork](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.LedgerProvider#getconnectednetwork)
- [getWalletAddress](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.LedgerProvider#getwalletaddress)
- [isWalletAvailable](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.LedgerProvider#iswalletavailable)

## Constructors

### constructor

• **new LedgerProvider**<`TApp`\>(`options`)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `TApp` | extends [`IApp`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.IApp) |

#### Parameters

| Name | Type |
| :------ | :------ |
| `options` | [`CreateOptions`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.CreateOptions)<`TApp`\> |

#### Defined in

hw-ledger/dist/lib/LedgerProvider.d.ts:11

## Properties

### \_appInstance

• `Protected` **\_appInstance**: `TApp`

#### Defined in

hw-ledger/dist/lib/LedgerProvider.d.ts:10

___

### \_transport

• `Protected` **\_transport**: `default`

#### Defined in

hw-ledger/dist/lib/LedgerProvider.d.ts:9

## Methods

### errorProxy

▸ `Protected` **errorProxy**(`target`, `func`): `any`

#### Parameters

| Name | Type |
| :------ | :------ |
| `target` | `any` |
| `func` | `string` |

#### Returns

`any`

#### Defined in

hw-ledger/dist/lib/LedgerProvider.d.ts:16

___

### getApp

▸ **getApp**(): `Promise`<`TApp`\>

#### Returns

`Promise`<`TApp`\>

#### Defined in

hw-ledger/dist/lib/LedgerProvider.d.ts:15

___

### getConnectedNetwork

▸ **getConnectedNetwork**(): `Promise`<[`Network`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Network)\>

#### Returns

`Promise`<[`Network`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Network)\>

#### Defined in

hw-ledger/dist/lib/LedgerProvider.d.ts:13

___

### getWalletAddress

▸ **getWalletAddress**(`address`, `getAddresses`): `Promise`<[`Address`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Address)\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `address` | `string` |
| `getAddresses` | [`GetAddressesFuncType`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E#getaddressesfunctype) |

#### Returns

`Promise`<[`Address`](../wiki/@liquality.bitcoin-ledger.%3Cinternal%3E.Address)\>

#### Defined in

hw-ledger/dist/lib/LedgerProvider.d.ts:14

___

### isWalletAvailable

▸ **isWalletAvailable**(): `Promise`<`boolean`\>

#### Returns

`Promise`<`boolean`\>

#### Defined in

hw-ledger/dist/lib/LedgerProvider.d.ts:12
