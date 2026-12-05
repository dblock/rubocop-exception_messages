### 0.3.0 (Next)

* [#17](https://github.com/dblock/rubocop-exception_messages/pull/17): Add `EnforcedStyle: none` to `ExceptionMessages/QuoteStyle` to flag and autocorrect interpolated values that are wrapped when none should be - [@dblock](https://github.com/dblock).
* [#19](https://github.com/dblock/rubocop-exception_messages/pull/19): Add `danger-toc` and a Table of Contents to the README - [@dblock](https://github.com/dblock).
* [#20](https://github.com/dblock/rubocop-exception_messages/pull/20): Add `AGENTS.md` with instructions for AI agents contributing to this repository - [@dblock](https://github.com/dblock).
* [#15](https://github.com/dblock/rubocop-exception_messages/issues/15): Add `ExceptionMessages/RequireMessage` cop that flags a bare `raise SomeError` with no message, with an `AllowedExceptions` allowlist that defaults to `NotImplementedError` - [@dblock](https://github.com/dblock).
* [#14](https://github.com/dblock/rubocop-exception_messages/issues/14): Add `ExceptionMessages/NoGenericMessage` cop with configurable character and word limits (defaulting to one word and no minimum character count), plus per-exception `GenericMessages` exact or regular-expression matching - [@dblock](https://github.com/dblock).
* [#21](https://github.com/dblock/rubocop-exception_messages/pull/21): Extend exception message extraction to support `fail` and `super` forms, including in `ExceptionMessages/NoGenericMessage` - [@dblock](https://github.com/dblock).
* [#22](https://github.com/dblock/rubocop-exception_messages/pull/22): Update the Lint workflow to Ruby 3.3.14 - [@dblock](https://github.com/dblock).
* [#23](https://github.com/dblock/rubocop-exception_messages/pull/23): Upgrade `actions/checkout` to v7 - [@dblock](https://github.com/dblock).
* Your contribution here.

### 0.2.0 (2026/09/05)

* [#6](https://github.com/dblock/rubocop-exception_messages/pull/6): Add `EnforcedStyle` support to `ExceptionMessages/Casing` (`lowercase`/`uppercase`) and `ExceptionMessages/Punctuation` (`no_period`/`period`) to allow the opposite convention - [@dblock](https://github.com/dblock).
* [#7](https://github.com/dblock/rubocop-exception_messages/pull/7): Add `ExceptionMessages/RedundantExceptionName` cop that flags exception messages redundantly repeating the exception class name - [@dblock](https://github.com/dblock).
* [#8](https://github.com/dblock/rubocop-exception_messages/pull/8): Add `ExceptionMessages/QuoteStyle` cop that checks consistent quoting of interpolated values in exception messages - [@dblock](https://github.com/dblock).
* [#16](https://github.com/dblock/rubocop-exception_messages/pull/16): Fix `ExceptionMessages/Punctuation` not detecting a trailing period in heredoc messages, and an infinite autocorrection loop when it did; fix `ExceptionMessages/QuoteStyle` raising an error when autocorrecting a heredoc message - [@dblock](https://github.com/dblock).

### 0.1.0 (2026/09/05)

* Initial release with `ExceptionMessages/Casing` and `ExceptionMessages/Punctuation` cops - [@dblock](https://github.com/dblock).
* Add Danger CI check that enforces a CHANGELOG entry on every pull request - [@dblock](https://github.com/dblock).
* Add RELEASING.md - [@dblock](https://github.com/dblock).
* [#2](https://github.com/dblock/rubocop-exception_messages/pull/2): Add test coverage reporting with SimpleCov and Coveralls - [@dblock](https://github.com/dblock).
* [#3](https://github.com/dblock/rubocop-exception_messages/pull/3): Split RuboCop linting into its own `Lint` CI workflow, separate from `Test` - [@dblock](https://github.com/dblock).
* [#4](https://github.com/dblock/rubocop-exception_messages/pull/4): Test against Ruby 3.2, 3.3, 3.4 and 4.0 in CI - [@dblock](https://github.com/dblock).
