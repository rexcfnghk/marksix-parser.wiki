Project Structure
===
- `Rexcfnghk.MarkSixParser`
  - Contains the domain logic of Mark Six calculation
- `Rexcfnghk.MarkSixParser.Runner`
  - A console program that makes use of `Rexcfnghk.MarkSixParser` and acts as the composition root of the library
- `Rexcfnghk.MarkSixParser.Tests`
  - Test assembly containing xUnit's `Fact`s and FsCheck's `Property`