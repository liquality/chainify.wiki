# Interface: OnEvent<TRes\>

[@liquality/evm](../wiki/@liquality.evm).[<internal>](../wiki/@liquality.evm.%3Cinternal%3E).OnEvent

## Type parameters

| Name |
| :------ |
| `TRes` |

## Callable

### OnEvent

▸ **OnEvent**<`TEvent`\>(`eventFilter`, `listener`): `TRes`

#### Type parameters

| Name | Type |
| :------ | :------ |
| `TEvent` | extends [`TypedEvent`](../wiki/@liquality.evm.%3Cinternal%3E.TypedEvent)<`any`, `any`, `TEvent`\> |

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventFilter` | [`TypedEventFilter`](../wiki/@liquality.evm.%3Cinternal%3E.TypedEventFilter)<`TEvent`\> |
| `listener` | [`TypedListener`](../wiki/@liquality.evm.%3Cinternal%3E.TypedListener)<`TEvent`\> |

#### Returns

`TRes`

#### Defined in

evm/lib/typechain/common.ts:24

### OnEvent

▸ **OnEvent**(`eventName`, `listener`): `TRes`

#### Parameters

| Name | Type |
| :------ | :------ |
| `eventName` | `string` |
| `listener` | `Listener` |

#### Returns

`TRes`

#### Defined in

evm/lib/typechain/common.ts:28
