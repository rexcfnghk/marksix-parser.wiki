Mark Six
===
First of all, some domain models used:
- `MarkSixNumber`
  - A simple wrapper type of `int` and perform validation when using the `MarkSixNumber.create` function
  - `MarkSixNumber`s have a valid range of 1 to 49
  - An F# signature file is used to hide the case constructor `MarkSixNumber`. Callers must use `MarkSixNumber.create` and must explicitly handle the return type `ValidationResult<MarkSixNumber>`, which maybe `Success` or `Error`, depending on the input.
- `UsersDraw`
  - A six-element tuple containing six `MarkSixNumber`s
- `DrawResults`
  - A seven-element tuple containing seven `MarkSixNumber`s which can be divided into
    - Six `DrawnNumber`s
    - One `ExtraNumber`
- `Prize`
  - Union type modelling the actual prize won by the user

The `MarkSix` module exposes the following functions:

- `val toUsersDraw: MarkSixNumber list -> UsersDraw`
- `val toDrawResults: MarkSixNumber list -> DrawResults`
- `val randomUsersDraw: unit -> UsersDraw`
- `val getDrawResultsNumber: (ErrorMessage -> unit) -> (unit -> int) -> DrawResults`
  - Generator function to allow capturing `DrawResults` from user's input
  - Pass `ignore` to to the first argument to ignore errors
- `val getUsersDrawNumber: (ErrorMessage -> unit) -> (unit -> int) -> UsersDraw`
  - Generator function to allow capturing `UsersDraw` from user's input
  - Pass `ignore` to to the first argument to ignore errors
- `val checkResults: (ErrorMessage -> unit) -> DrawResults -> UsersDraw -> ValidationResult<Prize.T>`
  - Function for checking the actual `Prize` won by the user
  - Pass `ignore` to to the first argument to ignore errors