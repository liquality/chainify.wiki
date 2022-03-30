# Interface: ERC721

[@liquality/evm](../wiki/@liquality.evm).[<internal>](../wiki/@liquality.evm.%3Cinternal%3E).ERC721

## Hierarchy

- `BaseContract`

  ↳ **`ERC721`**

## Table of contents

### Properties

- [callStatic](../wiki/@liquality.evm.%3Cinternal%3E.ERC721#callstatic)
- [contractName](../wiki/@liquality.evm.%3Cinternal%3E.ERC721#contractname)
- [estimateGas](../wiki/@liquality.evm.%3Cinternal%3E.ERC721#estimategas)
- [filters](../wiki/@liquality.evm.%3Cinternal%3E.ERC721#filters)
- [functions](../wiki/@liquality.evm.%3Cinternal%3E.ERC721#functions)
- [interface](../wiki/@liquality.evm.%3Cinternal%3E.ERC721#interface)
- [off](../wiki/@liquality.evm.%3Cinternal%3E.ERC721#off)
- [on](../wiki/@liquality.evm.%3Cinternal%3E.ERC721#on)
- [once](../wiki/@liquality.evm.%3Cinternal%3E.ERC721#once)
- [populateTransaction](../wiki/@liquality.evm.%3Cinternal%3E.ERC721#populatetransaction)
- [removeListener](../wiki/@liquality.evm.%3Cinternal%3E.ERC721#removelistener)

### Methods

- [approve](../wiki/@liquality.evm.%3Cinternal%3E.ERC721#approve)
- [attach](../wiki/@liquality.evm.%3Cinternal%3E.ERC721#attach)
- [balanceOf](../wiki/@liquality.evm.%3Cinternal%3E.ERC721#balanceof)
- [connect](../wiki/@liquality.evm.%3Cinternal%3E.ERC721#connect)
- [deployed](../wiki/@liquality.evm.%3Cinternal%3E.ERC721#deployed)
- [getApproved](../wiki/@liquality.evm.%3Cinternal%3E.ERC721#getapproved)
- [isApprovedForAll](../wiki/@liquality.evm.%3Cinternal%3E.ERC721#isapprovedforall)
- [listeners](../wiki/@liquality.evm.%3Cinternal%3E.ERC721#listeners)
- [name](../wiki/@liquality.evm.%3Cinternal%3E.ERC721#name)
- [ownerOf](../wiki/@liquality.evm.%3Cinternal%3E.ERC721#ownerof)
- [queryFilter](../wiki/@liquality.evm.%3Cinternal%3E.ERC721#queryfilter)
- [removeAllListeners](../wiki/@liquality.evm.%3Cinternal%3E.ERC721#removealllisteners)
- [safeTransferFrom(address,address,uint256)](../wiki/@liquality.evm.%3Cinternal%3E.ERC721#safetransferfrom(address,address,uint256))
- [safeTransferFrom(address,address,uint256,bytes)](../wiki/@liquality.evm.%3Cinternal%3E.ERC721#safetransferfrom(address,address,uint256,bytes))
- [setApprovalForAll](../wiki/@liquality.evm.%3Cinternal%3E.ERC721#setapprovalforall)
- [supportsInterface](../wiki/@liquality.evm.%3Cinternal%3E.ERC721#supportsinterface)
- [symbol](../wiki/@liquality.evm.%3Cinternal%3E.ERC721#symbol)
- [tokenURI](../wiki/@liquality.evm.%3Cinternal%3E.ERC721#tokenuri)
- [transferFrom](../wiki/@liquality.evm.%3Cinternal%3E.ERC721#transferfrom)

## Properties

### callStatic

• **callStatic**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `approve` | (`to`: `string`, `tokenId`: `BigNumberish`, `overrides?`: `CallOverrides`) => `Promise`<`void`\> |
| `balanceOf` | (`owner`: `string`, `overrides?`: `CallOverrides`) => `Promise`<`BigNumber`\> |
| `getApproved` | (`tokenId`: `BigNumberish`, `overrides?`: `CallOverrides`) => `Promise`<`string`\> |
| `isApprovedForAll` | (`owner`: `string`, `operator`: `string`, `overrides?`: `CallOverrides`) => `Promise`<`boolean`\> |
| `name` | (`overrides?`: `CallOverrides`) => `Promise`<`string`\> |
| `ownerOf` | (`tokenId`: `BigNumberish`, `overrides?`: `CallOverrides`) => `Promise`<`string`\> |
| `safeTransferFrom(address,address,uint256)` | (`from`: `string`, `to`: `string`, `tokenId`: `BigNumberish`, `overrides?`: `CallOverrides`) => `Promise`<`void`\> |
| `safeTransferFrom(address,address,uint256,bytes)` | (`from`: `string`, `to`: `string`, `tokenId`: `BigNumberish`, `_data`: `BytesLike`, `overrides?`: `CallOverrides`) => `Promise`<`void`\> |
| `setApprovalForAll` | (`operator`: `string`, `approved`: `boolean`, `overrides?`: `CallOverrides`) => `Promise`<`void`\> |
| `supportsInterface` | (`interfaceId`: `BytesLike`, `overrides?`: `CallOverrides`) => `Promise`<`boolean`\> |
| `symbol` | (`overrides?`: `CallOverrides`) => `Promise`<`string`\> |
| `tokenURI` | (`tokenId`: `BigNumberish`, `overrides?`: `CallOverrides`) => `Promise`<`string`\> |
| `transferFrom` | (`from`: `string`, `to`: `string`, `tokenId`: `BigNumberish`, `overrides?`: `CallOverrides`) => `Promise`<`void`\> |

#### Overrides

BaseContract.callStatic

#### Defined in

evm/lib/typechain/ERC721.ts:295

___

### contractName

• **contractName**: ``"ERC721"``

#### Defined in

evm/lib/typechain/ERC721.ts:141

___

### estimateGas

• **estimateGas**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `approve` | (`to`: `string`, `tokenId`: `BigNumberish`, `overrides?`: `Overrides` & { `from?`: `string` \| `Promise`<`string`\>  }) => `Promise`<`BigNumber`\> |
| `balanceOf` | (`owner`: `string`, `overrides?`: `CallOverrides`) => `Promise`<`BigNumber`\> |
| `getApproved` | (`tokenId`: `BigNumberish`, `overrides?`: `CallOverrides`) => `Promise`<`BigNumber`\> |
| `isApprovedForAll` | (`owner`: `string`, `operator`: `string`, `overrides?`: `CallOverrides`) => `Promise`<`BigNumber`\> |
| `name` | (`overrides?`: `CallOverrides`) => `Promise`<`BigNumber`\> |
| `ownerOf` | (`tokenId`: `BigNumberish`, `overrides?`: `CallOverrides`) => `Promise`<`BigNumber`\> |
| `safeTransferFrom(address,address,uint256)` | (`from`: `string`, `to`: `string`, `tokenId`: `BigNumberish`, `overrides?`: `Overrides` & { `from?`: `string` \| `Promise`<`string`\>  }) => `Promise`<`BigNumber`\> |
| `safeTransferFrom(address,address,uint256,bytes)` | (`from`: `string`, `to`: `string`, `tokenId`: `BigNumberish`, `_data`: `BytesLike`, `overrides?`: `Overrides` & { `from?`: `string` \| `Promise`<`string`\>  }) => `Promise`<`BigNumber`\> |
| `setApprovalForAll` | (`operator`: `string`, `approved`: `boolean`, `overrides?`: `Overrides` & { `from?`: `string` \| `Promise`<`string`\>  }) => `Promise`<`BigNumber`\> |
| `supportsInterface` | (`interfaceId`: `BytesLike`, `overrides?`: `CallOverrides`) => `Promise`<`BigNumber`\> |
| `symbol` | (`overrides?`: `CallOverrides`) => `Promise`<`BigNumber`\> |
| `tokenURI` | (`tokenId`: `BigNumberish`, `overrides?`: `CallOverrides`) => `Promise`<`BigNumber`\> |
| `transferFrom` | (`from`: `string`, `to`: `string`, `tokenId`: `BigNumberish`, `overrides?`: `Overrides` & { `from?`: `string` \| `Promise`<`string`\>  }) => `Promise`<`BigNumber`\> |

#### Overrides

BaseContract.estimateGas

#### Defined in

evm/lib/typechain/ERC721.ts:392

___

### filters

• **filters**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `Approval` | (`owner?`: `string`, `approved?`: `string`, `tokenId?`: `BigNumberish`) => [`ApprovalEventFilter`](../wiki/@liquality.evm.%3Cinternal%3E#approvaleventfilter) |
| `Approval(address,address,uint256)` | (`owner?`: `string`, `approved?`: `string`, `tokenId?`: `BigNumberish`) => [`ApprovalEventFilter`](../wiki/@liquality.evm.%3Cinternal%3E#approvaleventfilter) |
| `ApprovalForAll` | (`owner?`: `string`, `operator?`: `string`, `approved?`: ``null``) => [`ApprovalForAllEventFilter`](../wiki/@liquality.evm.%3Cinternal%3E#approvalforalleventfilter) |
| `ApprovalForAll(address,address,bool)` | (`owner?`: `string`, `operator?`: `string`, `approved?`: ``null``) => [`ApprovalForAllEventFilter`](../wiki/@liquality.evm.%3Cinternal%3E#approvalforalleventfilter) |
| `Transfer` | (`from?`: `string`, `to?`: `string`, `tokenId?`: `BigNumberish`) => [`TransferEventFilter`](../wiki/@liquality.evm.%3Cinternal%3E#transfereventfilter) |
| `Transfer(address,address,uint256)` | (`from?`: `string`, `to?`: `string`, `tokenId?`: `BigNumberish`) => [`TransferEventFilter`](../wiki/@liquality.evm.%3Cinternal%3E#transfereventfilter) |

#### Overrides

BaseContract.filters

#### Defined in

evm/lib/typechain/ERC721.ts:357

___

### functions

• **functions**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `approve` | (`to`: `string`, `tokenId`: `BigNumberish`, `overrides?`: `Overrides` & { `from?`: `string` \| `Promise`<`string`\>  }) => `Promise`<`ContractTransaction`\> |
| `balanceOf` | (`owner`: `string`, `overrides?`: `CallOverrides`) => `Promise`<[`BigNumber`]\> |
| `getApproved` | (`tokenId`: `BigNumberish`, `overrides?`: `CallOverrides`) => `Promise`<[`string`]\> |
| `isApprovedForAll` | (`owner`: `string`, `operator`: `string`, `overrides?`: `CallOverrides`) => `Promise`<[`boolean`]\> |
| `name` | (`overrides?`: `CallOverrides`) => `Promise`<[`string`]\> |
| `ownerOf` | (`tokenId`: `BigNumberish`, `overrides?`: `CallOverrides`) => `Promise`<[`string`]\> |
| `safeTransferFrom(address,address,uint256)` | (`from`: `string`, `to`: `string`, `tokenId`: `BigNumberish`, `overrides?`: `Overrides` & { `from?`: `string` \| `Promise`<`string`\>  }) => `Promise`<`ContractTransaction`\> |
| `safeTransferFrom(address,address,uint256,bytes)` | (`from`: `string`, `to`: `string`, `tokenId`: `BigNumberish`, `_data`: `BytesLike`, `overrides?`: `Overrides` & { `from?`: `string` \| `Promise`<`string`\>  }) => `Promise`<`ContractTransaction`\> |
| `setApprovalForAll` | (`operator`: `string`, `approved`: `boolean`, `overrides?`: `Overrides` & { `from?`: `string` \| `Promise`<`string`\>  }) => `Promise`<`ContractTransaction`\> |
| `supportsInterface` | (`interfaceId`: `BytesLike`, `overrides?`: `CallOverrides`) => `Promise`<[`boolean`]\> |
| `symbol` | (`overrides?`: `CallOverrides`) => `Promise`<[`string`]\> |
| `tokenURI` | (`tokenId`: `BigNumberish`, `overrides?`: `CallOverrides`) => `Promise`<[`string`]\> |
| `transferFrom` | (`from`: `string`, `to`: `string`, `tokenId`: `BigNumberish`, `overrides?`: `Overrides` & { `from?`: `string` \| `Promise`<`string`\>  }) => `Promise`<`ContractTransaction`\> |

#### Overrides

BaseContract.functions

#### Defined in

evm/lib/typechain/ERC721.ts:167

___

### interface

• **interface**: [`ERC721Interface`](../wiki/@liquality.evm.%3Cinternal%3E.ERC721Interface)

#### Overrides

BaseContract.interface

#### Defined in

evm/lib/typechain/ERC721.ts:146

___

### off

• **off**: [`OnEvent`](../wiki/@liquality.evm.%3Cinternal%3E.OnEvent)<[`ERC721`](../wiki/@liquality.evm.%3Cinternal%3E.ERC721)\>

#### Overrides

BaseContract.off

#### Defined in

evm/lib/typechain/ERC721.ts:162

___

### on

• **on**: [`OnEvent`](../wiki/@liquality.evm.%3Cinternal%3E.OnEvent)<[`ERC721`](../wiki/@liquality.evm.%3Cinternal%3E.ERC721)\>

#### Overrides

BaseContract.on

#### Defined in

evm/lib/typechain/ERC721.ts:163

___

### once

• **once**: [`OnEvent`](../wiki/@liquality.evm.%3Cinternal%3E.OnEvent)<[`ERC721`](../wiki/@liquality.evm.%3Cinternal%3E.ERC721)\>

#### Overrides

BaseContract.once

#### Defined in

evm/lib/typechain/ERC721.ts:164

___

### populateTransaction

• **populateTransaction**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `approve` | (`to`: `string`, `tokenId`: `BigNumberish`, `overrides?`: `Overrides` & { `from?`: `string` \| `Promise`<`string`\>  }) => `Promise`<`PopulatedTransaction`\> |
| `balanceOf` | (`owner`: `string`, `overrides?`: `CallOverrides`) => `Promise`<`PopulatedTransaction`\> |
| `getApproved` | (`tokenId`: `BigNumberish`, `overrides?`: `CallOverrides`) => `Promise`<`PopulatedTransaction`\> |
| `isApprovedForAll` | (`owner`: `string`, `operator`: `string`, `overrides?`: `CallOverrides`) => `Promise`<`PopulatedTransaction`\> |
| `name` | (`overrides?`: `CallOverrides`) => `Promise`<`PopulatedTransaction`\> |
| `ownerOf` | (`tokenId`: `BigNumberish`, `overrides?`: `CallOverrides`) => `Promise`<`PopulatedTransaction`\> |
| `safeTransferFrom(address,address,uint256)` | (`from`: `string`, `to`: `string`, `tokenId`: `BigNumberish`, `overrides?`: `Overrides` & { `from?`: `string` \| `Promise`<`string`\>  }) => `Promise`<`PopulatedTransaction`\> |
| `safeTransferFrom(address,address,uint256,bytes)` | (`from`: `string`, `to`: `string`, `tokenId`: `BigNumberish`, `_data`: `BytesLike`, `overrides?`: `Overrides` & { `from?`: `string` \| `Promise`<`string`\>  }) => `Promise`<`PopulatedTransaction`\> |
| `setApprovalForAll` | (`operator`: `string`, `approved`: `boolean`, `overrides?`: `Overrides` & { `from?`: `string` \| `Promise`<`string`\>  }) => `Promise`<`PopulatedTransaction`\> |
| `supportsInterface` | (`interfaceId`: `BytesLike`, `overrides?`: `CallOverrides`) => `Promise`<`PopulatedTransaction`\> |
| `symbol` | (`overrides?`: `CallOverrides`) => `Promise`<`PopulatedTransaction`\> |
| `tokenURI` | (`tokenId`: `BigNumberish`, `overrides?`: `CallOverrides`) => `Promise`<`PopulatedTransaction`\> |
| `transferFrom` | (`from`: `string`, `to`: `string`, `tokenId`: `BigNumberish`, `overrides?`: `Overrides` & { `from?`: `string` \| `Promise`<`string`\>  }) => `Promise`<`PopulatedTransaction`\> |

#### Overrides

BaseContract.populateTransaction

#### Defined in

evm/lib/typechain/ERC721.ts:460

___

### removeListener

• **removeListener**: [`OnEvent`](../wiki/@liquality.evm.%3Cinternal%3E.OnEvent)<[`ERC721`](../wiki/@liquality.evm.%3Cinternal%3E.ERC721)\>

#### Overrides

BaseContract.removeListener

#### Defined in

evm/lib/typechain/ERC721.ts:165

## Methods

### approve

▸ **approve**(`to`, `tokenId`, `overrides?`): `Promise`<`ContractTransaction`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `to` | `string` |
| `tokenId` | `BigNumberish` |
| `overrides?` | `Overrides` & { `from?`: `string` \| `Promise`<`string`\>  } |

#### Returns

`Promise`<`ContractTransaction`\>

#### Defined in

evm/lib/typechain/ERC721.ts:235

___

### attach

▸ **attach**(`addressOrName`): [`ERC721`](../wiki/@liquality.evm.%3Cinternal%3E.ERC721)

#### Parameters

| Name | Type |
| :------ | :------ |
| `addressOrName` | `string` |

#### Returns

[`ERC721`](../wiki/@liquality.evm.%3Cinternal%3E.ERC721)

#### Overrides

BaseContract.attach

#### Defined in

evm/lib/typechain/ERC721.ts:143

___

### balanceOf

▸ **balanceOf**(`owner`, `overrides?`): `Promise`<`BigNumber`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `owner` | `string` |
| `overrides?` | `CallOverrides` |

#### Returns

`Promise`<`BigNumber`\>

#### Defined in

evm/lib/typechain/ERC721.ts:241

___

### connect

▸ **connect**(`signerOrProvider`): [`ERC721`](../wiki/@liquality.evm.%3Cinternal%3E.ERC721)

#### Parameters

| Name | Type |
| :------ | :------ |
| `signerOrProvider` | `string` \| `Provider` \| `Signer` |

#### Returns

[`ERC721`](../wiki/@liquality.evm.%3Cinternal%3E.ERC721)

#### Overrides

BaseContract.connect

#### Defined in

evm/lib/typechain/ERC721.ts:142

___

### deployed

▸ **deployed**(): `Promise`<[`ERC721`](../wiki/@liquality.evm.%3Cinternal%3E.ERC721)\>

#### Returns

`Promise`<[`ERC721`](../wiki/@liquality.evm.%3Cinternal%3E.ERC721)\>

#### Overrides

BaseContract.deployed

#### Defined in

evm/lib/typechain/ERC721.ts:144

___

### getApproved

▸ **getApproved**(`tokenId`, `overrides?`): `Promise`<`string`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `tokenId` | `BigNumberish` |
| `overrides?` | `CallOverrides` |

#### Returns

`Promise`<`string`\>

#### Defined in

evm/lib/typechain/ERC721.ts:243

___

### isApprovedForAll

▸ **isApprovedForAll**(`owner`, `operator`, `overrides?`): `Promise`<`boolean`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `owner` | `string` |
| `operator` | `string` |
| `overrides?` | `CallOverrides` |

#### Returns

`Promise`<`boolean`\>

#### Defined in

evm/lib/typechain/ERC721.ts:248

___

### listeners

▸ **listeners**<`TEvent`\>(`eventFilter?`): [`TypedListener`](../wiki/@liquality.evm.%3Cinternal%3E.TypedListener)<`TEvent`\>[]

#### Type parameters

| Name | Type |
| :------ | :------ |
| `TEvent` | extends [`TypedEvent`](../wiki/@liquality.evm.%3Cinternal%3E.TypedEvent)<`any`, `any`, `TEvent`\> |

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventFilter?` | [`TypedEventFilter`](../wiki/@liquality.evm.%3Cinternal%3E.TypedEventFilter)<`TEvent`\> |

#### Returns

[`TypedListener`](../wiki/@liquality.evm.%3Cinternal%3E.TypedListener)<`TEvent`\>[]

#### Overrides

BaseContract.listeners

#### Defined in

evm/lib/typechain/ERC721.ts:154

▸ **listeners**(`eventName?`): `Listener`[]

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName?` | `string` |

#### Returns

`Listener`[]

#### Overrides

BaseContract.listeners

#### Defined in

evm/lib/typechain/ERC721.ts:157

___

### name

▸ **name**(`overrides?`): `Promise`<`string`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `overrides?` | `CallOverrides` |

#### Returns

`Promise`<`string`\>

#### Defined in

evm/lib/typechain/ERC721.ts:254

___

### ownerOf

▸ **ownerOf**(`tokenId`, `overrides?`): `Promise`<`string`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `tokenId` | `BigNumberish` |
| `overrides?` | `CallOverrides` |

#### Returns

`Promise`<`string`\>

#### Defined in

evm/lib/typechain/ERC721.ts:256

___

### queryFilter

▸ **queryFilter**<`TEvent`\>(`event`, `fromBlockOrBlockhash?`, `toBlock?`): `Promise`<`TEvent`[]\>

#### Type parameters

| Name | Type |
| :------ | :------ |
| `TEvent` | extends [`TypedEvent`](../wiki/@liquality.evm.%3Cinternal%3E.TypedEvent)<`any`, `any`, `TEvent`\> |

#### Parameters

| Name | Type |
| :------ | :------ |
| `event` | [`TypedEventFilter`](../wiki/@liquality.evm.%3Cinternal%3E.TypedEventFilter)<`TEvent`\> |
| `fromBlockOrBlockhash?` | `string` \| `number` |
| `toBlock?` | `string` \| `number` |

#### Returns

`Promise`<`TEvent`[]\>

#### Overrides

BaseContract.queryFilter

#### Defined in

evm/lib/typechain/ERC721.ts:148

___

### removeAllListeners

▸ **removeAllListeners**<`TEvent`\>(`eventFilter`): [`ERC721`](../wiki/@liquality.evm.%3Cinternal%3E.ERC721)

#### Type parameters

| Name | Type |
| :------ | :------ |
| `TEvent` | extends [`TypedEvent`](../wiki/@liquality.evm.%3Cinternal%3E.TypedEvent)<`any`, `any`, `TEvent`\> |

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventFilter` | [`TypedEventFilter`](../wiki/@liquality.evm.%3Cinternal%3E.TypedEventFilter)<`TEvent`\> |

#### Returns

[`ERC721`](../wiki/@liquality.evm.%3Cinternal%3E.ERC721)

#### Overrides

BaseContract.removeAllListeners

#### Defined in

evm/lib/typechain/ERC721.ts:158

▸ **removeAllListeners**(`eventName?`): [`ERC721`](../wiki/@liquality.evm.%3Cinternal%3E.ERC721)

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName?` | `string` |

#### Returns

[`ERC721`](../wiki/@liquality.evm.%3Cinternal%3E.ERC721)

#### Overrides

BaseContract.removeAllListeners

#### Defined in

evm/lib/typechain/ERC721.ts:161

___

### safeTransferFrom(address,address,uint256)

▸ **safeTransferFrom(address,address,uint256)**(`from`, `to`, `tokenId`, `overrides?`): `Promise`<`ContractTransaction`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `from` | `string` |
| `to` | `string` |
| `tokenId` | `BigNumberish` |
| `overrides?` | `Overrides` & { `from?`: `string` \| `Promise`<`string`\>  } |

#### Returns

`Promise`<`ContractTransaction`\>

#### Defined in

evm/lib/typechain/ERC721.ts:258

___

### safeTransferFrom(address,address,uint256,bytes)

▸ **safeTransferFrom(address,address,uint256,bytes)**(`from`, `to`, `tokenId`, `_data`, `overrides?`): `Promise`<`ContractTransaction`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `from` | `string` |
| `to` | `string` |
| `tokenId` | `BigNumberish` |
| `_data` | `BytesLike` |
| `overrides?` | `Overrides` & { `from?`: `string` \| `Promise`<`string`\>  } |

#### Returns

`Promise`<`ContractTransaction`\>

#### Defined in

evm/lib/typechain/ERC721.ts:265

___

### setApprovalForAll

▸ **setApprovalForAll**(`operator`, `approved`, `overrides?`): `Promise`<`ContractTransaction`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `operator` | `string` |
| `approved` | `boolean` |
| `overrides?` | `Overrides` & { `from?`: `string` \| `Promise`<`string`\>  } |

#### Returns

`Promise`<`ContractTransaction`\>

#### Defined in

evm/lib/typechain/ERC721.ts:273

___

### supportsInterface

▸ **supportsInterface**(`interfaceId`, `overrides?`): `Promise`<`boolean`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `interfaceId` | `BytesLike` |
| `overrides?` | `CallOverrides` |

#### Returns

`Promise`<`boolean`\>

#### Defined in

evm/lib/typechain/ERC721.ts:279

___

### symbol

▸ **symbol**(`overrides?`): `Promise`<`string`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `overrides?` | `CallOverrides` |

#### Returns

`Promise`<`string`\>

#### Defined in

evm/lib/typechain/ERC721.ts:284

___

### tokenURI

▸ **tokenURI**(`tokenId`, `overrides?`): `Promise`<`string`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `tokenId` | `BigNumberish` |
| `overrides?` | `CallOverrides` |

#### Returns

`Promise`<`string`\>

#### Defined in

evm/lib/typechain/ERC721.ts:286

___

### transferFrom

▸ **transferFrom**(`from`, `to`, `tokenId`, `overrides?`): `Promise`<`ContractTransaction`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `from` | `string` |
| `to` | `string` |
| `tokenId` | `BigNumberish` |
| `overrides?` | `Overrides` & { `from?`: `string` \| `Promise`<`string`\>  } |

#### Returns

`Promise`<`ContractTransaction`\>

#### Defined in

evm/lib/typechain/ERC721.ts:288
