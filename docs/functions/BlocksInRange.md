[**API**](../API.md)

***

# Function: BlocksInRange()

> **BlocksInRange**\<`T`\>(`editor`, `range?`): `Generator`\<\[`node`: [`InferLeafBlockNode`](../type-aliases/InferLeafBlockNode.md)\<`T`\>, `offset`: `number`, `range`: `Range`\], `void`, `void`\>

Defined in: [queries.ts:37](https://github.com/lofcz/edix/blob/3352e302ac71df65881e2238152dfd96080b4c27/src/queries.ts#L37)

Get leaf block nodes that intersect with the selection or specified range, with their offsets. An empty block is included wherever the range reaches it.

## Type Parameters

### T

`T` *extends* `DocNode`

## Parameters

### editor

[`Editor`](../interfaces/Editor.md)\<`T`\>

### range?

`Range` = `...`

## Returns

`Generator`\<\[`node`: [`InferLeafBlockNode`](../type-aliases/InferLeafBlockNode.md)\<`T`\>, `offset`: `number`, `range`: `Range`\], `void`, `void`\>
