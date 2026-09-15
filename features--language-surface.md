# Language surface

AdeshLang is a statically typed language with inference, familiar brace-delimited
syntax, and several Rust-inspired safety features. This page is a tour of the
constructs a programmer uses most often, with notes about where those constructs
are implemented.

## Source files and the type model

An `.adesh` file uses `//` comments, semicolons to terminate statements, and
`{ ... }` blocks. Types may be written explicitly or inferred from an
initializer. Numeric literals can carry fixed-width suffixes such as `i32`,
`u64`, or `f64`; common values include numbers, booleans, strings, `null`,
arrays, tuples, objects, and sets.

The type system is strict about conversions: use an explicit `as` cast when a
conversion is required. Nullable and union annotations use `?` and `|`, for
example `string?` or `int | null`. The implementation has narrowing support for
null checks, truthiness, `typeof`, `instanceof`, and property checks, so the
type known inside a branch can be more specific than the type at the
declaration.

AdeshLang has no Rust-style lifetime names in source syntax. References use
`&value` and mutable references use `&mut value`; ownership and borrow
validation are handled by the language safety passes. Explicit ARC bindings use
the `share`, `strong`, and `weak` keywords.

## Bindings and mutability

The basic declaration forms are:

```text
let name = expression;
let typed: Type = expression;
const NAME = expression;
readonly let name = expression;
```

`let` is the ordinary assignable binding. `const` and `readonly let` are
read-only bindings; the parser also accepts `readonly` after a type annotation.
Tuple and object destructuring are supported. `export` can prefix a binding,
function, class, or type declaration for module use.

A binding can own a value. Assignment of a non-copy value follows the ownership
rules rather than silently cloning it. Use ARC declarations when several
bindings must share ownership:

```text
share shared_value = expression;
strong owner = shared_value;
weak observer = shared_value;
```

The `weak` handle does not keep the object alive; the runtime provides
`is_alive()` and `upgrade()` operations for checking or obtaining a strong
handle.

## Functions

Functions are first-class values. Parameters and return types are optional, and
the parser accepts both `:` and `->` return-type notation. Parameters may have
default expressions, and `...name` captures a rest parameter. Functions can be
`async`, generic, anonymous, or arrow-style expressions. The final expression
in a function body can provide the return value, while `return` supports early
exits.

The standard shape is:

```text
fn name(required: Type, optional: Type = default): ReturnType {
    return value;
}
```

Closures capture values from their surrounding scope, and functions can be
passed to or returned from other functions. Generic functions use a type
parameter list such as `fn identity<T>(value: T): T`.

## Control flow

The control-flow statements are `if`/`elif`/`else`, `while`, `do`/`while`,
`for ... in`, `break`, `continue`, and `return`. Ranges use `..` for an
exclusive end and `..=` for an inclusive end. `if` and `match` are also
expressions, so they can initialize a binding.

The following is a real match statement from the repository:

```adesh
let x = 10;

match x {
    1 => print("one"),
    2 => print("two"),
    _ => print("other")
};
```

Source: `D:\Projects\AdeshLang\examples\misc\test_match.adesh`

The interpreter and compiler also have parallel APIs and parallel loop
facilities. Those execution choices are described in
[Async and concurrency](features--async-concurrency) and
[SIMD and parallel execution](features--simd-parallel); an ordinary
`for` loop is the direct sequential construct.

## Enums, options, and pattern matching

An enum declares named variants, optionally with a payload. A payload can
contain one value or multiple constructor arguments (the latter is represented
as an array payload at runtime). The runtime pre-registers `Option` with
`Some` and `None`; `Result<T, E>` uses `Ok` and `Err` conventions. The
language-reference describes both as values rather than implicit null or
exception channels.

Pattern matching uses `match value { pattern => expression, ... }`. Patterns can
bind payloads, match literals, and use `_` as a catch-all. Matches over
`Option`/`Result` are intended to be exhaustive. Nullable unions can also be
handled with a null check, `typeof`, or `instanceof`, after which the narrowed
value can be used in the branch.

This enum example is taken from the repository:

```adesh
enum Message {
    Quit,
    Move(coords),
    Write(text)
}

enum QueryResult {
    Ok(data),
    Err(reason)
}
```

Source: `D:\Projects\AdeshLang\examples\enum\payload_enum.adesh`

The same example constructs payloads with `QueryResult.Ok(...)` and inspects
the runtime `tag` and `value` fields. That form is useful when interoperating
with dynamic data; `match` is the concise form for typed branching.

## Generics and aliases

Generic functions, classes, interfaces, and structs use angle-bracket type
parameters. Bounds can be written on a function type parameter, for example
`fn max<T: Ord>(...)`. Nullable type parameters are allowed:

```adesh
class NullableBox<T> {
    NullableBox(val: T?) {
        this.value = val;
    }

    fn hasValue(): bool {
        return this.value != null;
    }
}
```

Source: `D:\Projects\AdeshLang\examples\generics\03_security_bounds.adesh`

`type` creates a compile-time alias. It can name another type, a generic type,
or a record-shaped type with optional fields and defaults:

```text
type UserID = u64;
type Callback = fn(i32) -> string;
type Config = { host?: string, port: i32 };
```

Aliases do not introduce a runtime wrapper. Union annotations such as
`int | string` describe the set of values a binding may hold. In a branch, the
flow-sensitive type analysis can remove impossible alternatives.

## Defer and deterministic cleanup

`defer` schedules a block for the end of its lexical scope:

```adesh
fn process_file(filename: string) {
    print("Opening file:", filename);

    defer {
        print("Closing file:", filename);
    }

    print("Processing:", filename);
}
```

Source: `D:\Projects\AdeshLang\examples\defer\resource_cleanup.adesh`

Defers run in last-in, first-out order. They are attached to functions, nested
blocks, and loop scopes, and run on normal exit, `return`, `break`, `continue`,
and error/panic paths. A defer block runs once per scope exit. The parser
rejects `await` inside a defer block, which keeps cleanup scheduling
deterministic.

The grammar is in `D:\Projects\AdeshLang\src\parsing\parser\statements.rs`;
`StmtKind::Defer` is defined in `D:\Projects\AdeshLang\src\parsing\ast.rs`.
Runtime, VM, and other backend support is
tracked in `D:\Projects\AdeshLang\docs\defer-guide.md`.

## Decorators

An `@name` annotation before a function applies a decorator. Arguments turn it
into a decorator factory, for example `@retry(3, 500)`. Decorators can be
stacked, with the nearest function decorator processed first for runtime
wrapping.

The built-in decorator registry in
`D:\Projects\AdeshLang\src\runtime\stdlib_src\decorators\mod.rs` registers:

| Decorator | Behavior |
| --- | --- |
| `@memoize` | Caches results by call arguments. |
| `@trace` | Logs entry, arguments, return value, errors, and elapsed time. |
| `@deprecated` | Emits a warning when a function is called; accepts an optional message. |
| `@timeout(ms)` | Installs timeout protection; the current implementation reports that async runtime support is required. |
| `@retry(attempts, delay_ms)` | Repeats failed calls, with a default delay when omitted. |
| `@benchmark` | Measures and reports execution time. |

The following is a real built-in decorator example:

```adesh
@memoize
fn fibonacci(n) {
    if (n <= 1) { return n; }
    return fibonacci(n-1) + fibonacci(n-2);
}

@deprecated("Use newCalculate() instead")
fn oldCalculate(x) {
    return x * 2;
}
```

Source: `D:\Projects\AdeshLang\examples\decorators\builtin_decorators.adesh`

User-defined decorators can use the older `decorator name(target, meta) { ... }`
form or phase blocks: `compile`, `runtime`, `typecheck`, and `emit`. The
pipeline builder in `D:\Projects\AdeshLang\src\parsing\decorator_pipeline.rs` collects compile and
typecheck stages before runtime stages. Emit stages are reserved for backend
code generation and are currently skipped by that builder. The
`D:\Projects\AdeshLang\src\parsing\decorator_registry.rs` module stores compiled pipelines for
backend/runtime lookup; it is separate from the standard-library registration
of the six built-ins above.

## Errors and recovery

Expected failures can be represented as `Result<T, E>` or `Option<T>`:

- `Ok(value)` and `Err(error)` represent success and failure.
- `Some(value)` and `None` represent presence and absence.
- `match`, explicit checks, and helper methods can handle these values.

The interpreter also supports `throw` and `try { ... } catch (error) { ... }`
for exceptional control flow. `error(...)` and `Error(...)` construct error
values with a message and class information. A panic is reserved for an
unexpected failure or violated invariant and is not an ordinary recovery
channel.

This excerpt is from the error-system example:

```adesh
try {
  print("   About to throw an error...");
  throw error("Something went wrong!");
} catch (err) {
  print("   Caught error:", err);
  print("   Error message access:", err.message);
}
```

Source: `D:\Projects\AdeshLang\examples\errors\error_system_showcase.adesh`

## Modules and imports

Modules are loaded from relative paths or namespace paths. Supported forms
include a default import, an alias, and named imports:

```adesh
import "./utils.adesh";
print("add:", utils.add(2, 3));

// Named imports:
// from "./utils.adesh" import sum, PI;
```

Source: `D:\Projects\AdeshLang\examples\modules\imports.adesh`

The parser also accepts `import "./utils.adesh" as u;` and
`from std:module import name;`. Declarations are private to a module unless
marked `export`; exported functions, classes, values, and aliases become
available to importers. The module loader and runtime resolve relative paths.

## Compile directives

`@compile` must appear on the first non-comment line when a source file should
select a compiled path:

- `@compile` selects bytecode.
- `@compile wasm` selects WebAssembly.

`D:\Projects\AdeshLang\src\cli\directives.rs` detects the first directive, returns the target string,
and provides stripping support before normal parsing. The directive is a
file-level switch, not a function decorator.

## Printing and styles

`print` accepts any number of values. If the final argument is an options
object, the runtime recognizes `sep`, `end`, `file`, `color`, `background`,
`bold`, `italic`, `underline`, `strikethrough`, `pretty`, and `flush`.
Colors use short or full hex strings. `println` is the newline convenience
form, while `eprint` targets stderr.

The options are used in the print examples:

```adesh
print("Name:", "Value:", data, { sep: " | ", pretty: true });
print(data, { pretty: true, end: "" });
print("Error!", { color: "#FF0000" });
```

Source: `D:\Projects\AdeshLang\examples\print\05_combined_options.adesh` and
`D:\Projects\AdeshLang\examples\print\Readme.md`

For example, `print(text, { color: "#EC4899", end: "" });` combines the same
hex-color and no-newline options. Styling is output formatting; it does not
change the value or its type.

## Differences from Rust

AdeshLang borrows ownership, borrowing, `Result`, `Option`, and pattern
matching ideas from Rust, but its surface is not Rust:

- `fn` bodies and declarations use AdeshLang's semicolon/brace syntax; return
  types can use `:` or `->`.
- `let` is assignable by default; use `const` or `readonly` for a read-only
  binding. There is no `let mut` declaration form.
- Lifetime annotations are not written in source. Use `&` and `&mut` when a
  reference is needed.
- ARC ownership is explicit with `share`, `strong`, and `weak`.
- Classes, interfaces, decorators, `defer`, `import`, and `@compile` are
  language constructs with no direct Rust spelling.
- AdeshLang supports `throw`/`try`/`catch` alongside value-oriented
  `Result`/`Option` handling.

## Integration points

- [Type system](systems--type-system): annotations, generics, aliases,
  unions, inference, and narrowing.
- [Memory safety](systems--memory-safety): ownership, borrowing, ARC, and
  scope cleanup.
- [Standard library](features--standard-library): built-in functions,
  collections, I/O, async APIs, and decorators.
- [Object-oriented programming](features--oop): classes, properties,
  interfaces, inheritance, and dispatch.

## Key source files

| File | Purpose |
| --- | --- |
| `D:\Projects\AdeshLang\docs\language-reference.md` | Consolidated language syntax and semantic reference. |
| `D:\Projects\AdeshLang\docs\defer-guide.md` | Defer syntax, scope rules, backend support, and restrictions. |
| `D:\Projects\AdeshLang\docs\decorators-guide.md` | Decorator syntax, built-ins, and pipeline design. |
| `D:\Projects\AdeshLang\src\parsing\lexer.rs` | Keywords, operators, literals, and tokens. |
| `D:\Projects\AdeshLang\src\parsing\parser\` | Statement, expression, function, type, class, and declaration grammar. |
| `D:\Projects\AdeshLang\src\parsing\ast.rs` | AST nodes for bindings, functions, patterns, enums, aliases, defers, and decorators. |
| `D:\Projects\AdeshLang\src\parsing\decorator_pipeline.rs` | Compile/typecheck/runtime/emit decorator pipeline stages. |
| `D:\Projects\AdeshLang\src\parsing\decorator_registry.rs` | Storage and lookup for compiled decorator pipelines. |
| `D:\Projects\AdeshLang\src\runtime\stdlib_src\decorators\mod.rs` | Registration and implementations of the six built-in decorators. |
| `D:\Projects\AdeshLang\src\cli\directives.rs` | Detection and stripping of `@compile` directives. |
| `D:\Projects\AdeshLang\examples\` | Runnable examples grouped by language feature. |

## Entry points for modification

To add or change syntax, update the relevant token in
`D:\Projects\AdeshLang\src\parsing\lexer.rs`, then the parser module under
`D:\Projects\AdeshLang\src\parsing\parser\` (for example
`D:\Projects\AdeshLang\src\parsing\parser\statements.rs`,
`D:\Projects\AdeshLang\src\parsing\parser\functions.rs`,
`D:\Projects\AdeshLang\src\parsing\parser\type_decls.rs`, or
`D:\Projects\AdeshLang\src\parsing\parser\classes.rs`). Add or extend the AST node in
`D:\Projects\AdeshLang\src\parsing\ast.rs`, then update semantic validation and each execution
backend that consumes the node. Defer behavior is split between parser
validation and runtime/backend execution. Decorator behavior is split between
the AST, `D:\Projects\AdeshLang\src\parsing\decorator_pipeline.rs`,
`D:\Projects\AdeshLang\src\parsing\decorator_registry.rs`, and the standard
library registration module.
