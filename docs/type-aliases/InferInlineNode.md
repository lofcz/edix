[**API**](../API.md)

***

# Type Alias: InferInlineNode\<T\>

> **InferInlineNode**\<`T`\> = `T` *extends* `Parent` ? `Exclude`\<[`InferBlockNode`](InferBlockNode.md)\<`T`\>\[`"children"`\]\[`number`\], `Parent`\> : `T`

Defined in: [doc/types-infer.ts:31](https://github.com/lofcz/edix/blob/3352e302ac71df65881e2238152dfd96080b4c27/src/doc/types-infer.ts#L31)

## Type Parameters

### T

`T` *extends* `Node`
