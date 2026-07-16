# MPL Syntax

Mystic Programming Language, commonly called **MPL**, uses syntax derived primarily from Turbo Pascal. MPL modifies and extends that style for Mystic BBS scripting and its built-in procedures, functions, records, and runtime variables.

This page introduces the fundamental syntax used when writing MPL source files.

> [!NOTE]
> The examples on this page use the traditional Pascal-style MPL syntax. Mystic also supports an alternate C-like syntax, but that syntax will be documented separately.

## Source and Compiled Files

MPL source code is stored in files using the `.mps` extension.

The MPL compiler, `mplc`, converts the source file into an executable `.mpx` file that Mystic can run.

```text
example.mps  ->  example.mpx
```

Compile a single source file:

```bash
./mplc example.mps
```

Compile all MPL files in the current directory:

```bash
./mplc -C
```

Compile all MPL files in the current directory and its subdirectories:

```bash
./mplc -ALL
```

## Basic Program Structure

A basic MPL program normally contains declarations followed by the main program block.

```pascal
Var
  UserName : String[30];
  Counter  : Integer = 0;

Begin
  UserName := 'Mystic User';

  WriteLn('Hello, ' + UserName);

  Counter := Counter + 1;
End;
```

Common declaration sections include:

```pascal
Const
Type
Var
Procedure
Function
```

The executable portion of the program is placed inside a `Begin` and `End` block.

## Statements

A statement performs an operation.

Examples include:

```pascal
Counter := Counter + 1;
WriteLn('Hello');
ClrScr;
```

Statements can call a procedure, assign a value, evaluate a condition, or control program flow.

This wiki uses the following formatting convention:

- One statement per line
- Semicolons after completed statements
- Two spaces for each indentation level
- Keywords written using Pascal-style capitalization

Existing MPL source files do not always use semicolons consistently. Using them consistently makes examples easier to read and compare.

## Assignment

MPL uses `:=` to assign a value to a variable.

```pascal
Counter := 10;
UserName := 'Sysop';
IsReady := True;
```

Do not confuse assignment with the equality comparison operator:

```pascal
Counter := 10;

If Counter = 10 Then
  WriteLn('Counter is ten');
```

## Comments

### Line Comments

A line comment begins with `//` and continues to the end of the line.

```pascal
// Display a welcome message
WriteLn('Welcome to the BBS');
```

Comments can also follow a statement:

```pascal
Counter := Counter + 1;  // Increase the counter
```

### Block Comments

Block comments begin with `(*` and end with `*)`.

```pascal
(*
  This comment spans
  multiple lines.
*)
```

Block comments are useful for documentation and temporarily disabling sections of code.

## Variables

Variables are declared with the `Var` keyword.

```pascal
Var Counter : Integer;
Var UserName : String;
```

Multiple variables can be grouped into one declaration section:

```pascal
Var
  Counter  : Integer;
  UserName : String[30];
  IsReady  : Boolean;
```

Variables may also be initialized when declared:

```pascal
Var
  Counter  : Integer = 0;
  UserName : String[30] = 'Guest';
  IsReady  : Boolean = False;
```

Modern MPL permits variables to be declared in local blocks, including procedures and functions.

## Constants

Constants are declared with the `Const` keyword.

```pascal
Const
  MaximumAttempts = 3;
  ApplicationName = 'My MPL Program';
```

Unlike variables, constants should not be changed after declaration.

## Strings and Characters

String values use single quotation marks.

```pascal
Var Message : String = 'Hello World';
```

A maximum string length can be specified:

```pascal
Var UserName : String[30];
```

When no length is supplied, MPL uses the default maximum string length.

Single quotes inside a string are escaped by doubling them:

```pascal
WriteLn('The user''s account is active');
```

Characters may also be referenced by their ASCII value:

```pascal
If KeyPressed = #32 Then
  WriteLn('The space bar was pressed');
```

Strings can be accessed as arrays of characters:

```pascal
Var Text : String = 'Mystic';

If Text[1] = 'M' Then
  WriteLn('The first character is M');
```

String indexing follows the Pascal convention and begins at `1`.

## Naming Conventions

The following conventions are recommended for this wiki and its examples. They are documentation standards rather than compiler requirements.

Use descriptive names:

```pascal
Var UserName : String;
Var MessageCount : Integer;
```

Avoid unclear names except for small loop counters:

```pascal
Var I : Integer;
```

Recommended naming patterns:

| Item | Convention | Example |
|---|---|---|
| Variables | PascalCase | `UserName` |
| Constants | PascalCase | `MaximumAttempts` |
| Procedures | PascalCase | `DisplayWelcome` |
| Functions | PascalCase | `GetUserName` |
| Types | PascalCase | `UserRecord` |
| Boolean variables | `Is`, `Has`, or `Can` prefix | `IsOnline` |

Avoid names that are identical to MPL keywords, built-in procedures, functions, or Mystic runtime variables.

## Code Blocks

A single controlled statement does not require a separate block:

```pascal
If IsReady Then
  WriteLn('Ready');
```

Multiple controlled statements must be grouped inside `Begin` and `End`:

```pascal
If IsReady Then
Begin
  WriteLn('Ready');
  Counter := Counter + 1;
End;
```

The same rule applies to conditions, loops, and `Case` branches.

Using `Begin` and `End` for all controlled statements is often safer, even when the block currently contains only one statement:

```pascal
If IsReady Then
Begin
  WriteLn('Ready');
End;
```

This reduces errors when additional statements are added later.

## Operators

### Arithmetic Operators

| Operator | Description |
|---|---|
| `+` | Addition |
| `-` | Subtraction |
| `*` | Multiplication |
| `/` | Division |
| `%` | Modulus |
| `^` | Power |

Example:

```pascal
Total := Price * Quantity;
Remainder := Value % 10;
Squared := Value ^ 2;
```

Modern MPL supports standard mathematical order of operations and parentheses.

```pascal
Result := 2 + 3 * 4;
Result := (2 + 3) * 4;
```

### Comparison Operators

| Operator | Description |
|---|---|
| `=` | Equal |
| `<>` | Not equal |
| `<` | Less than |
| `>` | Greater than |
| `<=` | Less than or equal |
| `>=` | Greater than or equal |

Example:

```pascal
If Counter <> 0 Then
  WriteLn('Counter is not zero');
```

### Boolean Operators

| Operator | Description |
|---|---|
| `And` | Both expressions are true |
| `Or` | Either expression is true |
| `Not` | Reverses a Boolean expression |

Example:

```pascal
If IsOnline And Not IsDeleted Then
  WriteLn('The user is available');
```

### Bitwise Operators

MPL also supports bitwise operations:

| Operator | Description |
|---|---|
| `And` | Bitwise AND |
| `Or` | Bitwise OR |
| `Xor` | Bitwise exclusive OR |
| `Shl` | Shift left |
| `Shr` | Shift right |

Example:

```pascal
Const
  UserDeleted = $00000004;

If UserFlags And UserDeleted <> 0 Then
  WriteLn('The deleted flag is set');
```

MPL supports hexadecimal values beginning with `$`:

```pascal
Value := $10;
```

## Conditional Logic

### If Statement

```pascal
If Counter = 0 Then
  WriteLn('Counter is zero');
```

### If and Else

```pascal
If Counter = 0 Then
Begin
  WriteLn('Counter is zero');
End
Else
Begin
  WriteLn('Counter is not zero');
End;
```

### Else If

```pascal
If Counter = 0 Then
  WriteLn('Counter is zero')
Else If Counter = 1 Then
  WriteLn('Counter is one')
Else
  WriteLn('Counter is greater than one');
```

### Case Statement

A `Case` statement compares one expression against several possible values.

```pascal
Case MenuChoice Of
  1:
    WriteLn('First option');

  2:
  Begin
    WriteLn('Second option');
    Counter := Counter + 1;
  End;

  3, 4, 5:
    WriteLn('Another valid option');

Else
  WriteLn('Unknown option');
End;
```

MPL extends traditional Pascal-style `Case` statements by allowing additional value types, including strings.

## Loops

### For Loop

Use `To` to count upward:

```pascal
For Counter := 1 To 10 Do
Begin
  WriteLn(Int2Str(Counter));
End;
```

Use `DownTo` to count downward:

```pascal
For Counter := 10 DownTo 1 Do
Begin
  WriteLn(Int2Str(Counter));
End;
```

### While Loop

A `While` loop evaluates its condition before each iteration.

```pascal
While Counter < 10 Do
Begin
  WriteLn(Int2Str(Counter));
  Counter := Counter + 1;
End;
```

The loop might execute zero times when its condition is initially false.

### Repeat Until Loop

A `Repeat` loop evaluates its condition after each iteration.

```pascal
Repeat
  Counter := Counter + 1;
  WriteLn(Int2Str(Counter));
Until Counter >= 10;
```

A `Repeat` loop executes at least once.

## Procedures

A procedure performs an operation without returning a value.

```pascal
Procedure DisplayWelcome;
Begin
  WriteLn('Welcome to Mystic BBS');
End;
```

A procedure can accept parameters:

```pascal
Procedure DisplayMessage(Message String);
Begin
  WriteLn(Message);
End;
```

Call the procedure by name:

```pascal
DisplayMessage('Welcome');
```

Parameters can be passed by reference with the `Var` keyword:

```pascal
Procedure IncreaseCounter(Var Counter Integer);
Begin
  Counter := Counter + 1;
End;
```

Changes made to a `Var` parameter affect the original variable.

## Functions

A function returns a value.

```pascal
Function AddTen(Value Integer) : Integer;
Begin
  AddTen := Value + 10;
End;
```

Use the function in an expression:

```pascal
Counter := AddTen(Counter);
```

The return value is assigned to the function name:

```pascal
AddTen := Value + 10;
```

## Compiler Behavior

MPL is compiled rather than interpreted.

The normal process is:

1. Write an `.mps` source file
2. Compile it with `mplc`
3. Correct any compiler errors
4. Run the resulting `.mpx` file through Mystic

Example:

```bash
./mplc hello.mps
```

Successful compilation should create:

```text
hello.mpx
```

Compiler behavior can differ between Mystic releases. Every example in this wiki should therefore identify the Mystic and MPLC version used for testing.

Recommended example metadata:

```text
Tested with: Mystic 1.12 A49
Compiler: MPLC 1.12 A49
Platform: Linux x86-64
```

## Common Syntax Mistakes

### Using `=` for Assignment

Incorrect:

```pascal
Counter = 10;
```

Correct:

```pascal
Counter := 10;
```

### Forgetting a Code Block

Incorrect:

```pascal
If IsReady Then
  WriteLn('Ready');
  Counter := Counter + 1;
```

Only the first statement is controlled by the condition.

Correct:

```pascal
If IsReady Then
Begin
  WriteLn('Ready');
  Counter := Counter + 1;
End;
```

### Using Double Quotes for Strings

Incorrect:

```pascal
WriteLn("Hello");
```

Correct:

```pascal
WriteLn('Hello');
```

### Forgetting to Escape an Apostrophe

Incorrect:

```pascal
WriteLn('User's account');
```

Correct:

```pascal
WriteLn('User''s account');
```

### Creating an Infinite Loop

Incorrect:

```pascal
While Counter < 10 Do
Begin
  WriteLn(Int2Str(Counter));
End;
```

The value of `Counter` never changes.

Correct:

```pascal
While Counter < 10 Do
Begin
  WriteLn(Int2Str(Counter));
  Counter := Counter + 1;
End;
```

### Using Zero-Based String Indexing

Incorrect:

```pascal
FirstCharacter := Text[0];
```

Correct:

```pascal
FirstCharacter := Text[1];
```

## Documentation Status

This page currently documents the foundational Pascal-style MPL syntax.

The following areas still require additional testing and documentation:

- Compiler directives
- Alternate C-like syntax
- Identifier length and character restrictions
- Keyword and identifier case sensitivity
- Semicolon requirements
- Declaration ordering rules
- Nested procedures and functions
- Recursive procedures
- Labels and `Goto`
- Error messages and compiler diagnostics
- Version-specific syntax differences

Examples should be tested directly with the current MPL compiler before unsupported behavior is described as definitive.

## References

- [Mystic BBS MPL Documentation](https://wiki.mysticbbs.com/doku.php?id=mpl)
- [Mystic BBS MPL Introduction](https://wiki.mysticbbs.com/doku.php?id=introduction)
- [Mystic BBS 1.10 Changes](https://wiki.mysticbbs.com/doku.php?id=whats_new_110)