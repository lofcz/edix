[**API**](../API.md)

***

# Function: ToggleFormat()

> **ToggleFormat**\<`T`\>(`editor`, `key`, `range?`): `void`

Defined in: [commands.ts:150](https://github.com/lofcz/edix/blob/3352e302ac71df65881e2238152dfd96080b4c27/src/commands.ts#L150)

Toggle formatting in the selection or specified range.

## Type Parameters

### T

`T` *extends* `DocNode`

## Parameters

### editor

[`Editor`](../interfaces/Editor.md)\<`T`\>

### key

`Extract`\<`ToggleableKey`\<[`InferTextNode`](../type-aliases/InferTextNode.md)\<`T`\>\>, `string`\>

### range?

`Range` = `...`

## Returns

`void`
