Runner
===
`Rexcfnghk.MarkSixParser.Runner` is a console program that acts as the entry point to capture user's input. It contains a `UseCase` module to model the actual use case of the program.

Some points to highlight
- `val tryGetInteger: unit -> int`
    - It wraps the `stdin.ReadLine` function to perform integer parsing and retry-able error handling
- `val getMultipleUsersDraw: unit -> UsersDraw list`
    - Allows the user to continuously input multiple `list` for checking multiple Mark Six results in one go