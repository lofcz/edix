[**API**](../API.md)

***

# Interface: Editor\<T\>

Defined in: [editor.ts:229](https://github.com/lofcz/edix/blob/3352e302ac71df65881e2238152dfd96080b4c27/src/editor.ts#L229)

The editor instance.

## Type Parameters

### T

`T` *extends* `DocNode` = `DocNode`

## Methods

### apply()

> **apply**(`op`): `this`

Defined in: [editor.ts:253](https://github.com/lofcz/edix/blob/3352e302ac71df65881e2238152dfd96080b4c27/src/editor.ts#L253)

Applies editing operations as a transaction, which is discarded if one of them is cancelled or throws, or the result is rejected by the schema.

#### Parameters

##### op

[`Operation`](../type-aliases/Operation.md) \| readonly [`Operation`](../type-aliases/Operation.md)[]

[Operation](../type-aliases/Operation.md)

#### Returns

`this`

***

### exec()

#### Call Signature

> **exec**\<`A`\>(`fn`, ...`args`): `this`

Defined in: [editor.ts:259](https://github.com/lofcz/edix/blob/3352e302ac71df65881e2238152dfd96080b4c27/src/editor.ts#L259)

Executes a function with editor bound as context.

##### Type Parameters

###### A

`A` *extends* `unknown`[]

##### Parameters

###### fn

`EditorCommandOrPlugin`\<`A`, `T`\>

EditorCommandOrPlugin or EditorQuery

###### args

...`A`

arguments of the function

##### Returns

`this`

#### Call Signature

> **exec**\<`A`, `V`\>(`fn`, ...`args`): `V`

Defined in: [editor.ts:263](https://github.com/lofcz/edix/blob/3352e302ac71df65881e2238152dfd96080b4c27/src/editor.ts#L263)

##### Type Parameters

###### A

`A` *extends* `unknown`[]

###### V

`V`

##### Parameters

###### fn

`EditorQuery`\<`A`, `V`, `T`\>

###### args

...`A`

##### Returns

`V`

***

### on()

> **on**\<`K`\>(`key`, `callback`): () => `void`

Defined in: [editor.ts:268](https://github.com/lofcz/edix/blob/3352e302ac71df65881e2238152dfd96080b4c27/src/editor.ts#L268)

A function to subscribe editor events.

#### Type Parameters

##### K

`K` *extends* keyof `EditorEventMap`

#### Parameters

##### key

`K`

##### callback

`EditorEventMap`\[`K`\]

#### Returns

cleanup function

() => `void`

***

### hook()

> **hook**\<`K`\>(`key`, `callback`): () => `void`

Defined in: [editor.ts:276](https://github.com/lofcz/edix/blob/3352e302ac71df65881e2238152dfd96080b4c27/src/editor.ts#L276)

A function to register editor hooks.

#### Type Parameters

##### K

`K` *extends* keyof `EditorHookMap`

#### Parameters

##### key

`K`

##### callback

`EditorHookMap`\[`K`\]

#### Returns

cleanup function

() => `void`

***

### get()

> **get**\<`V`\>(`key`): `V`

Defined in: [editor.ts:283](https://github.com/lofcz/edix/blob/3352e302ac71df65881e2238152dfd96080b4c27/src/editor.ts#L283)

Get a value from the context.

#### Type Parameters

##### V

`V`

#### Parameters

##### key

[`EditorContext`](../type-aliases/EditorContext.md)\<`V`\>

#### Returns

`V`

***

### set()

> **set**\<`V`\>(`key`, `value`): `this`

Defined in: [editor.ts:287](https://github.com/lofcz/edix/blob/3352e302ac71df65881e2238152dfd96080b4c27/src/editor.ts#L287)

Set a value for the context.

#### Type Parameters

##### V

`V`

#### Parameters

##### key

[`EditorContext`](../type-aliases/EditorContext.md)\<`V`\>

##### value

`V`

#### Returns

`this`

***

### domUpdate()

> **domUpdate**(`fn`): `this`

Defined in: [editor.ts:300](https://github.com/lofcz/edix/blob/3352e302ac71df65881e2238152dfd96080b4c27/src/editor.ts#L300)

Run a host-driven DOM paint. Mutations inside are accepted by the
MutationObserver.

Required when [EditorOptions.revertForeignMutations](EditorOptions.md#revertforeignmutations) is `true`.
Safe to call when unmounted (runs `fn` only) or when the option is off.

#### Parameters

##### fn

() => `void`

#### Returns

`this`

## Properties

### doc

> `readonly` **doc**: `T`

Defined in: [editor.ts:230](https://github.com/lofcz/edix/blob/3352e302ac71df65881e2238152dfd96080b4c27/src/editor.ts#L230)

***

### isEmpty

> `readonly` **isEmpty**: `boolean`

Defined in: [editor.ts:235](https://github.com/lofcz/edix/blob/3352e302ac71df65881e2238152dfd96080b4c27/src/editor.ts#L235)

Whether the document is empty (no text content, no void nodes).
Recomputed once per commit so reads stay O(1).

***

### selection

> **selection**: `Selection`

Defined in: [editor.ts:236](https://github.com/lofcz/edix/blob/3352e302ac71df65881e2238152dfd96080b4c27/src/editor.ts#L236)

***

### readonly

> **readonly**: `boolean`

Defined in: [editor.ts:241](https://github.com/lofcz/edix/blob/3352e302ac71df65881e2238152dfd96080b4c27/src/editor.ts#L241)

The getter/setter for the editor's read-only state.
`true` to read-only. `false` to editable.

***

### autoScroll

> **autoScroll**: `boolean`

Defined in: [editor.ts:248](https://github.com/lofcz/edix/blob/3352e302ac71df65881e2238152dfd96080b4c27/src/editor.ts#L248)

Enable/disable native-textarea-like auto-scroll: scroll the mounted
element only when needed to keep the caret visible.

#### See

[EditorOptions.autoScroll](EditorOptions.md#autoscroll)

***

### input

> **input**: (`element`) => () => `void`

Defined in: [editor.ts:292](https://github.com/lofcz/edix/blob/3352e302ac71df65881e2238152dfd96080b4c27/src/editor.ts#L292)

A function to make DOM editable.

#### Parameters

##### element

`HTMLElement`

#### Returns

A function to stop subscribing DOM changes and restores previous DOM state.

() => `void`
