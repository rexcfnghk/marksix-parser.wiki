Validation
===
This project makes use of a monad similar to Haskell's `Either` monad to perform validation. It is sufficiently generic to be reused in other libraries. The `ValidationResult` type is defined as

```fsharp
type ErrorMessage = ErrorMessage of string

type ValidationResult<'a> = 
    | Success of 'a
    | Error of ErrorMessage
```

The `ValidationResult` module contains the following functions:

- `val success: 'a -> ValidationResult<'a>`
- `val error: 'a -> ValidationResult<'a>`
- `val errorFromString: string -> ValidationResult<'a>`
- `val doubleMap: ('a -> 'b) -> (ErrorMessage -> 'b) -> ValidationResult<'a> -> 'b`
- `val map: ('a -> 'b) -> ValidtionResult<'a> -> ValidationResult<'b>`
- `val bind: ('a -> ValidationResult<'b>) -> ValidationResult<'a> -> ValidationResult<'b>`
- `val extract: ValidationResult<'a> -> 'a`
- `val apply: ValidationResult<('a -> 'b)> -> ValidationResult<'a> -> ValidationResult<'b>`
- `val traverse: ('a -> ValidationResult<'b>) -> 'a list -> ValidationResult<'b list>`

It also contains a few infix operators for ease of use:

- `<!>` (`map`)
- `>>=` (`bind`)
- `>=>` (Kleisli composition)
- `<*>` (`apply`)

Most of their concepts take inspiration from [FSharpForFunAndProfit](https://fsharpforfunandprofit.com/series/map-and-bind-and-apply-oh-my.html)