Intelephense will make use of declared types, documented types and inferred types when providing language intelligence. Inferred types will only be computed when a declared or documented type is not found. Where both a documented type and declared type is provided, Intelephense will prefer the documented type. This is because richer type information can be provided via documented types than is currently available in PHP declared types.

Intelephense will type check declared types only and emit diagnostics if there is a type error. In a hierarchy of types, a subtype can be assigned to a supertype constraint. By default, Intelephense also permits the reverse. That is, a super or wider type can be assigned to a sub or narrower type contraint. This behaviour was implemented due to there being no way to inline cast an expression or variable in PHP or PHPDoc. If this behaviour is undesirable, it can be switched off by setting `intelephense.diagnostics.relaxedTypeCheck` to `false`, making the type checking more robust.

## Top Type
`mixed` is the supertype of all types. Any other type can be assigned to a type constraint of `mixed`. If intelephense cannot determine a more specific type for a symbol then it is assigned `mixed`. Because of this, Intelephense also allows `mixed` to be assigned to any other type constraint as well, effectively turning off type checking for that particular symbol or expression. To switch off this behaviour you can set `intelephense.diagnostics.relaxedTypeCheck` and `intelephense.diagnostics.noMixedTypeCheck` to `false`. 

## Bottom Type
`never` is the subtype of all types. This type can be assigned to any other type constraint. It is used to represent an imposibility in the code and can be used as the return type of a function that exits or always throws an exception.

## Scalar Types
Any of these types can be assigned to the other unless the `strict_types` directive is used in the file -- `declare(strict_types=1);`. 
* `int`
* `float`
* `bool`
* `string`

## Unit Types
* `void`
* `null`
* `true`
* `false`
* `unset` -- Intelephense borrows the PHP `unset` keyword to use as a type that indicates an undefined variable.

## Object Types
* `object`
* `A` -- Classes, interfaces, enums can be fully qualified (`\A`) or not. If not fully qualified then the standard PHP name resolution rules apply to determine the fully qualified name. See note on `intelephense.diagnostics.relaxedTypeCheck` at the top of this page.
* `object{name: string, optional?: string}` -- Object shapes can be used to provide further information on dynamic object properties. This improves completion suggestions and type inference when accessing these properties. Optional properties can be declared by adding a `?` at the end of the name.
* `static`
* `self`
* `$this`

## Array Types
* `array`
* `array<TKey, TValue>` -- Generic form for an array where the type arguments represent the array key and value types respectively. If only a single type argument is provided then it will be normalised to `array<string|int, TValue>`.
* `TValue[]` -- Represents a numeric indexed array where the element type is `TValue`.
* `array{name: string, 'height (cm)': float, optional?: string, ...<int, string>}` -- Array shapes can be used to provide further information on array element keys and types. This improves completion suggestions and type inference when accessing these elements. Keys with non alphanumeric characters need to be in quotes. Optional keys can be declared by adding a `?` at the end of the key. Unspecified extra elements can be declared by adding an element of form `...<TKey, TValue>`. Keys are optional and default to numerically indexed. For example a two element tuple would be `array{Type0, Type1}`. A mix of keyed and unkeyed elements is not supported.

## Callable Types
* `callable` -- Base callable type that represents a callable `string`, callable `array` or a class that implements `__invoke`.
* `callable(TParamA $a, TParamB $b): TReturn` -- Callable type signatures can be defined to improve language intelligence. Parameter names are optional. The callable type should be wrapped in parentheses if it forms part of a union. `Closure` can be used instead of `callable` for a more specific type.

## Alias Types
* `iterable` -- Alias for `Traversable|array`.
* `?A` -- Nullable type that is shorthand for `null|A`. Can not be used as part of a union or intersection type.

## Union Types
`Type1|Type2|Type3`. A type which may have multiple atomic type representations. For example a type constraint of `A|B` can be assigned type `A` or `B`. See note on `intelephense.diagnostics.relaxedTypeCheck` at the top of this page.

## Intersection Types
`Type1&Type2&Type3`. A composite type which consists of multiple atomic types. For example a type of `A&B` can be assigned to type `A` and to type `B`. See note on `intelephense.diagnostics.relaxedTypeCheck` at the top of this page.

