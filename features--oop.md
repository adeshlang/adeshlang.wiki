# Object-oriented programming

AdeshLang's object model combines identity-bearing classes, value-oriented
structs, contracts through interfaces, and explicit ownership. The parser and
runtime support constructors, visibility, properties, abstract classes,
inheritance, sealed classes, generics, and method overriding.

## The object model

Classes are reference-like instances with a class metadata object, fields, and
method tables. Structs describe named value data without class inheritance.
Interfaces describe method contracts and can be used as parameter types.

| Construct | Role |
| --- | --- |
| `class` | Defines an instance type with fields, methods, optional inheritance, and optional interfaces. |
| `struct` | Defines named fields and value-shaped data; it cannot use class inheritance. |
| `interface` | Defines required method signatures. A class names its interfaces with `implements`. |
| `extend on Type` | Adds methods to an existing type. |
| `abstract class` | Prevents direct construction and can require abstract methods. |
| `sealed class` | Prevents another class from extending it. |

`ClassDecl` in `D:\Projects\AdeshLang\src\parsing\ast.rs` records the class name, type parameters,
one optional superclass, interface names, methods, static methods and
properties, fields, and the abstract/sealed flags. Runtime `UserClass` metadata
retains inherited methods, getter/setter maps, visibility metadata, and field
ownership information.

## Classes, fields, and construction

The ordinary construction form is `new ClassName(arguments)`. The class parser
accepts a constructor named after the class, `fn init(...)`, or the constructor
keyword; all are stored as the internal constructor entry and receive the
arguments passed to `new`. A constructor initializes fields through `this`.
`super(...)` calls the parent constructor from a subclass.

This class and constructor are from the repository:

```adesh
class Point3D {
    Point3D(x, y, z) {
        this.x = x;
        this.y = y;
        this.z = z;
    }

    fn distance() {
        return (this.x * this.x + this.y * this.y + this.z * this.z);
    }
}

let p = new Point3D(3, 4, 5);
```

Source: `D:\Projects\AdeshLang\examples\oop\comprehensive_features_demo.adesh`

Methods use `this` for the current instance. The AST also recognizes `self` in
receiver-reference analysis. Methods can be instance or `static`, can have
generic parameters and decorators, and can be marked `unsafe`. The parser
stores overloaded methods by name and arity in the runtime class metadata.

Fields may have a type annotation and an initializer. The parser accepts field
separators using semicolons or commas. A field with no explicit visibility is
public.

## Visibility

The three access modifiers apply to fields and methods:

| Modifier | Access |
| --- | --- |
| `public` | Anywhere. This is the default. |
| `protected` | The defining class and its subclasses. |
| `private` | Only the defining class. |

The syntax is explicit:

```adesh
class Account {
    public let name = "";
    protected let balance = 0;
    private let pin = 0;

    public fn getBalance() {
        return this.balance;
    }

    private fn verifyPin(enteredPin) {
        return this.pin == enteredPin;
    }
}
```

Source: `D:\Projects\AdeshLang\examples\oop\visibility_demo.adesh`

The parser stores visibility on each field and method. The visibility
subsystem's `AccessContext` records the current class and its hierarchy:
private access succeeds only in the defining class, while protected access also
succeeds in a subclass. The interpreter checks member reads, writes, and calls
using the class metadata and reports a visibility error for an invalid context.
The repository's current enforcement path is runtime-aware, even though the
same member rules are part of the language's semantic/type model.

## Properties

Properties are methods presented with field syntax. A getter is declared with
`get name()`, and a setter with `set name(value)`. Reads invoke the getter;
writes invoke the setter. A property can be read-only by omitting its setter or
write-only by omitting its getter.

This property validates and counts balance updates:

```adesh
class BankAccount {
    BankAccount(initialBalance) {
        this._balance = initialBalance;
        this._transactions = 0;
    }

    get balance() {
        return this._balance;
    }

    set balance(value) {
        if value >= 0 {
            this._balance = value;
```

Source: `D:\Projects\AdeshLang\examples\oop\comprehensive_features_demo.adesh`

The rest of that example assigns `account.balance = 1500` and reads
`account.transactionCount`. At runtime, getters and setters are kept in
separate class maps and are inherited with other members. Property access
supports computed values, validation, and backing fields.

## Inheritance and overriding

A class has at most one direct superclass:

```text
class Dog extends Animal {
    Dog(name, breed) {
        super(name);
        this.breed = breed;
    }

    fn speak() {
        return "Woof!";
    }
}
```

The implementation records the parent in `ClassDecl::extends`, rejects an
unknown or non-class superclass, inherits methods and properties, and resolves
an overridden method in the subclass first. Constructors are not inherited as
constructors, so a subclass normally declares its own and can call `super`.

The production inheritance tests cover three levels of classes and confirm
that a `GuardDog` inherits `fetch()` from `Dog` while overriding `speak()`.
See `D:\Projects\AdeshLang\tests\production_oop_and_inheritance_tests.rs`.

## Abstract classes

Prefix a class with `abstract` to prevent direct construction. An abstract
method has no body and ends with `;`:

```adesh
abstract class Shape {
    Shape(name: String) {
        this.name = name;
    }

    abstract fn area(): f64;

    fn describe(): String {
        return this.name + " area=" + this.area();
    }
}
```

Source: `D:\Projects\AdeshLang\examples\oop\abstract_classes_demo.adesh`

A concrete subclass must implement each inherited abstract method before it can
be instantiated. The runtime rejects construction of an abstract class and
checks that no required abstract method remains abstract. The same validation
is represented in `TypeInfo::has_abstract_methods` and
`TypeInfo::validate_concrete_implementation`.

## Interfaces

An interface contains method signatures terminated by semicolons. A class
implements one or more named interfaces:

```adesh
interface Printable {
    fn print_details();
}

class Book implements Printable {
    Book(title: string, author: string) {
        this.title = title;
        this.author = author;
    }

    fn print_details(): void {
        print("Book: '" + this.title + "' by " + this.author);
    }
}
```

Source: `D:\Projects\AdeshLang\examples\interfaces\01_basic_interfaces.adesh`

The current model is nominal: the class must list the interface in
`implements`. At class definition, the runtime verifies that each interface
method exists and that its arity matches. An interface may have type
parameters, and interface declarations can name super-interfaces. The generic
interface example in
`D:\Projects\AdeshLang\examples\interfaces\02_generic_interfaces.adesh`
uses `interface Container<T>` and `class SafeBox<T> implements Container`.

A function can receive an interface type. The production test
`D:\Projects\AdeshLang\tests\production_oop_and_inheritance_tests.rs` passes a
`TransactionReport` implementing both `Printable` and `Serializable` to
interface-typed functions. Structural enforcement without an explicit
`implements` declaration is described as planned in the language reference, so
it should not be assumed for current code.

## Dispatch and vtables

Direct calls on a known class use the class's method tables and inheritance
lookup. Interface-typed calls need an implementation selected from the
interface contract. The vtable module models that boundary:

- `VTableEntry` keys an interface method by name and arity and stores an
  implementation index.
- `VTable` belongs to a `(type, interface)` pair.
- `VTableRegistry` stores shared vtables.
- `InterfaceObject` is a fat pointer containing the data pointer, vtable, and
  actual type ID; it can dispatch or attempt a downcast.
- `VTableCache` stores recent `(type, method, arity)` lookups.

The header of `D:\Projects\AdeshLang\src\typesystem\vtable\mod.rs` describes this module as the
foundation for interface dispatch. The interpreter's current class path also
does direct method-table lookup, so a backend change should preserve both the
interface contract and the existing runtime behavior.

## Sealed classes

`sealed class Name { ... }` sets the class's sealed flag. A later
`class Child extends Name` is rejected by the runtime with a “Cannot extend
sealed class” error. A sealed class can still be instantiated if it is
concrete, and its methods and properties work normally.

The syntax is exercised in
`D:\Projects\AdeshLang\examples\oop\comprehensive_features_demo.adesh` and
`D:\Projects\AdeshLang\examples\decorators\class_sealed.adesh`.

## Generics and value types

Classes can declare type parameters, as in `class Box<T>`, and interfaces can
declare them as in `interface Container<T>`. Generic methods can add their own
parameters. Type checking and ownership validation still apply to the
instantiated fields and arguments.

Structs are distinct from classes. They contain named fields and can be passed
as typed values. The production OOP tests use:

```text
struct Vector3D {
    x: f64,
    y: f64,
    z: f64,
}
```

and a typed `dot_product` function in
`D:\Projects\AdeshLang\tests\production_oop_and_inheritance_tests.rs`.
`extend on Type { ... }` attaches methods to an existing type; the parser
supports named extensions and interface-targeted extensions.

## Associated data types

There is no separate associated-type declaration attached to a class or
interface in the current AST. The file
`D:\Projects\AdeshLang\tests\associated_datatype_methods.rs` is about receiver
methods on native strings, arrays, tuples, sets, objects, numbers, and complex
values, plus typed collections. Those methods are associated operations
provided by the runtime, not class-associated type members.

## Ownership and memory

Class instances participate in the ownership and borrow model. Assignment and
parameter passing can move non-copy values; `&instance` creates a shared
borrow and `&mut instance` an exclusive borrow. Use `share`, `strong`, and
`weak` when ARC-managed shared ownership is required. See
[Memory safety](systems--memory-safety) for the rules that apply to class
fields and references.

## Integration points

- [Type system](systems--type-system): class, interface, generic, method,
  visibility, and abstract-method validation.
- [Parsing](systems--parsing): tokens, AST construction, declarations,
  properties, and constructor grammar.
- [ALS](apps--als): AST-backed symbol information, method/property symbols,
  diagnostics, and completion support.
- [Memory safety](systems--memory-safety): ownership, borrowing, ARC, and
  lifetime analysis.

## Key source files

| File | Purpose |
| --- | --- |
| `D:\Projects\AdeshLang\docs\oop-guide.md` | Unified object model, properties, dispatch, and implementation notes. |
| `D:\Projects\AdeshLang\src\parsing\ast.rs` | `ClassDecl`, `InterfaceDecl`, `StructDecl`, `Function` flags, and runtime class/instance metadata. |
| `D:\Projects\AdeshLang\src\parsing\parser\classes.rs` | Class grammar, fields, methods, constructors, properties, visibility, abstract methods, and modifiers. |
| `D:\Projects\AdeshLang\src\parsing\parser\type_decls.rs` | Interface, struct, enum, type alias, and `extend` grammar. |
| `D:\Projects\AdeshLang\src\typesystem\type_info.rs` | Type metadata, abstract-method validation, and vtable records. |
| `D:\Projects\AdeshLang\src\typesystem\vtable\mod.rs` | VTable entries, registry, cache, interface objects, dispatch, and downcasts. |
| `D:\Projects\AdeshLang\src\typesystem\visibility\mod.rs` | Public/protected/private access contexts and checks. |
| `D:\Projects\AdeshLang\src\typesystem\traits\mod.rs` | `Send`/`Sync` checks for classes, references, shared values, and fields. |
| `D:\Projects\AdeshLang\src\execution\runtime_core\interpreter\property_access.rs` | Instance creation checks, property access, getter/setter invocation, and visibility integration. |
| `D:\Projects\AdeshLang\tests\production_oop_and_inheritance_tests.rs` | Multilevel inheritance, multiple interfaces, and struct value tests. |
| `D:\Projects\AdeshLang\tests\associated_datatype_methods.rs` | Native datatype receiver-method coverage, not associated type declarations. |
| `D:\Projects\AdeshLang\examples\oop\` | Class, visibility, property, inheritance, abstract, generic, and sealed examples. |
| `D:\Projects\AdeshLang\examples\interfaces\` | Basic, generic, and inherited interface examples. |

## Entry points for modification

Add keywords and punctuation in `D:\Projects\AdeshLang\src\parsing\lexer.rs`, then update
`D:\Projects\AdeshLang\src\parsing\parser\classes.rs` for class members or
`D:\Projects\AdeshLang\src\parsing\parser\type_decls.rs` for interfaces, structs, aliases, and
extensions. Add metadata fields to `D:\Projects\AdeshLang\src\parsing\ast.rs`, then update class
registration and construction in
`D:\Projects\AdeshLang\src\execution\runtime_core\interpreter_core.rs` and property behavior in
`D:\Projects\AdeshLang\src\execution\runtime_core\interpreter\property_access.rs`. Dispatch changes
belong in `D:\Projects\AdeshLang\src\typesystem\vtable\` and the backend lowering that consumes
interface values. Visibility changes must keep
`D:\Projects\AdeshLang\src\typesystem\visibility\` and access checks in sync. For editor support,
update `D:\Projects\AdeshLang\als\src\analysis.rs` and the related completion provider after the AST
changes.
