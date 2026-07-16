Variables store values that an MPL program can read and modify while it is running.

MPL supports scalar values, strings, arrays, records, local variables, procedure parameters, and Mystic-provided runtime variables.

> [!NOTE]
> MPL behavior has changed across Mystic releases. This page targets modern Mystic 1.10 and 1.12 MPL syntax. Older documentation may state that every variable is global, but modern MPL supports declarations inside procedures, functions, and other local blocks.

## Declaring a Variable

Use the `Var` keyword, followed by the variable name and its type.

```pascal
Var UserName : String;
Var Attempts : Integer;
Var IsActive : Boolean;
```

The general form is:

```pascal
Var <VariableName> : <VariableType>;
```

Several declarations can be placed in one `Var` section:

```pascal
Var
  UserName : String[30];
  Attempts : Integer;
  IsActive : Boolean;
```

Variables of the same type can share one declaration:

```pascal
Var
  CurrentRow,
  CurrentColumn : Byte;
```

For clarity, this wiki generally places one variable on each line unless the variables are closely related.

## Initial Values

Scalar variables can be assigned an initial value when declared.

```pascal
Var
  Attempts : Integer = 0;
  UserName : String[30] = 'Guest';
  IsActive : Boolean = True;
  PromptKey : Char = 'Y';
```

The initial value can also come from an expression or function call when the compiler and context permit it:

```pascal
Var TotalBases : LongInt = GetMBaseTotal(False);
```

Arrays cannot be initialized directly in their declarations.

Record variables also cannot be assigned a default record value in their declarations. MPLC 1.12 reports this as a syntax error.

Initialize array elements or record fields after declaration:

```pascal
Var
  Scores : Array[1..3] of Integer;

Begin
  Scores[1] := 10;
  Scores[2] := 20;
  Scores[3] := 30;
End;
```

## Assigning Values

MPL uses `:=` for assignment.

```pascal
Attempts := 3;
UserName := 'Sysop';
IsActive := True;
```

The single equals sign, `=`, compares values. It does not assign them.

```pascal
Attempts := 3;

If Attempts = 3 Then
  WriteLn('Three attempts are configured');
```

## Variable Scope

### Program-Level Variables

A variable declared outside a procedure or function is available throughout the program.

```pascal
Var TotalCalls : LongInt = 0;

Procedure AddCall;
Begin
  TotalCalls := TotalCalls + 1;
End;
```

`TotalCalls` is visible to both the main program and `AddCall`.

Program-level variables should be used for values that genuinely need to be shared. Excessive global state can make larger MPL programs harder to test and maintain.

### Local Variables

Modern MPL allows variables to be declared inside procedures, functions, and local blocks.

```pascal
Procedure DisplayGreeting(Name String);
Var
  Message : String;
Begin
  Message := 'Hello, ' + Name;
  WriteLn(Message);
End;
```

`Message` exists only within `DisplayGreeting`.

A local variable can use the same name as a program-level variable. The local declaration hides the outer variable while the local block is running. Avoid this unless the distinction is intentional and obvious.

```pascal
Var Counter : Integer = 10;

Procedure TestCounter;
Var
  Counter : Integer = 1;
Begin
  WriteLn(Int2Str(Counter));
End;
```

In this example, `TestCounter` uses its local `Counter`, not the program-level variable.

## Supported Variable Types

MPL supports the following core types:

| Type | Purpose |
|---|---|
| `Boolean` | Logical `True` or `False` value |
| `Char` | One character |
| `String` | Text containing up to 255 characters by default |
| `Byte` | Unsigned 8-bit number |
| `Integer` | Signed 16-bit number |
| `Word` | Unsigned 16-bit number |
| `LongInt` | Signed 32-bit number |
| `Cardinal` | Unsigned 32-bit number |
| `Real` | Floating-point number |
| `Array` | Indexed collection of values |
| User-defined record | Group of named fields |

The legacy Mystic wiki contains apparent typographical errors in some signed numeric range values. When boundary behavior matters, test it with the exact MPLC build used by the BBS.

## Boolean Variables

A `Boolean` stores either `True` or `False`.

```pascal
Var
  IsReady : Boolean = False;
  HasANSI : Boolean = True;
```

Boolean variables can be used directly in conditions:

```pascal
If IsReady Then
  WriteLn('Ready');
```

Use `Not` to reverse a Boolean value:

```pascal
If Not IsReady Then
  WriteLn('Not ready');
```

Boolean expressions can be assigned to variables:

```pascal
IsReady := Attempts > 0;
```

Recommended Boolean names describe a condition:

```pascal
Var
  IsOnline : Boolean;
  HasAccess : Boolean;
  CanDownload : Boolean;
```

## Character Variables

A `Char` stores one character.

```pascal
Var KeyPressed : Char;
```

Assign a literal character with single quotation marks:

```pascal
KeyPressed := 'Y';
```

MPL also supports characters written by ASCII value:

```pascal
KeyPressed := #32;
```

`#32` represents a space.

Character values can be compared directly:

```pascal
If KeyPressed = 'Q' Then
  WriteLn('Quit selected');
```

A `Char` is not the same as a one-character `String`, even though they may appear similar when displayed.

## String Variables

A `String` stores text.

```pascal
Var UserName : String;
```

Without an explicit size, an MPL string defaults to a maximum length of 255 characters.

A smaller maximum length can be specified:

```pascal
Var
  UserName : String[30];
  MenuCode : String[2];
```

Use single quotation marks for string literals:

```pascal
UserName := 'Mystic User';
```

Escape an apostrophe by doubling it:

```pascal
WriteLn('The user''s account is active');
```

Strings can be joined with `+`:

```pascal
Var
  FirstName : String[20] = 'Mystic';
  LastName : String[20] = 'User';
  FullName : String[41];

Begin
  FullName := FirstName + ' ' + LastName;
End;
```

### String Indexing

MPL strings can be accessed as arrays of characters.

```pascal
Var Text : String = 'Mystic';

Begin
  If Text[1] = 'M' Then
    WriteLn('The first character is M');
End;
```

String indexing begins at `1`.

```pascal
Text[1]
```

Do not use index `0` as the first visible character.

### String Length

Use `Length` to determine the current number of characters:

```pascal
Var
  Text : String = 'Mystic';
  TextLength : Byte;

Begin
  TextLength := Length(Text);
End;
```

The declared maximum length and current text length are different values.

```pascal
Var Text : String[40];
```

`Text` can hold up to 40 characters, but `Length(Text)` returns only the number currently stored.

## Numeric Variables

### Byte

A `Byte` stores an unsigned value from `0` through `255`.

```pascal
Var ColorCode : Byte = 15;
```

Typical uses include small counters, color attributes, menu selections, and terminal coordinates.

Do not use a `Byte` when the value may become negative or exceed 255.

### Integer

An `Integer` is a signed 16-bit value.

```pascal
Var Difference : Integer = -10;
```

Use it for counters and calculations that remain within the signed 16-bit range.

### Word

A `Word` is an unsigned 16-bit value.

```pascal
Var PortNumber : Word = 23;
```

A `Word` cannot hold negative values.

### LongInt

A `LongInt` is a signed 32-bit value.

```pascal
Var TotalMessages : LongInt = 0;
```

Use it for larger counters, record numbers, timestamps represented numerically, and calculations that may exceed the `Integer` range.

### Cardinal

A `Cardinal` is an unsigned 32-bit value.

```pascal
Var FileSize : Cardinal = 0;
```

A `Cardinal` cannot hold negative values.

### Real

A `Real` stores a floating-point number.

```pascal
Var Average : Real = 0.0;
```

Example calculation:

```pascal
Var
  Total : Real = 15.0;
  Count : Real = 2.0;
  Average : Real;

Begin
  Average := Total / Count;
End;
```

Floating-point values may not represent every decimal value exactly. Do not assume exact equality after complex calculations.

## Negative Values

Signed numeric types can hold negative values:

```pascal
Var Balance : LongInt = -25;
```

Unsigned types cannot:

```pascal
Var Count : Byte;
```

Assigning a negative value to an unsigned variable may cause a compiler error, overflow, or unexpected behavior depending on the MPLC version and expression.

Choose the type based on every value the variable may hold, not only its starting value.

## Hexadecimal Values

Numeric variables can be assigned hexadecimal values beginning with `$`.

```pascal
Var Flags : LongInt = $10;
```

Hexadecimal values can also be used in expressions and comparisons:

```pascal
If Flags = $10 Then
  WriteLn('Flag value is 16 in decimal');
```

Hexadecimal notation is especially useful for bit flags:

```pascal
Const
  UserDeleted = $00000004;

If UserFlags And UserDeleted <> 0 Then
  WriteLn('User is marked deleted');
```

## Arrays

An array stores several values of the same type.

```pascal
Var Scores : Array[1..10] of Integer;
```

The declaration contains:

- The variable name: `Scores`
- The lowest valid index: `1`
- The highest valid index: `10`
- The element type: `Integer`

Access an element with square brackets:

```pascal
Scores[1] := 100;
WriteLn(Int2Str(Scores[1]));
```

Array bounds do not have to begin at `0` or `1`.

```pascal
Var MenuKeys : Array[5..10] of Char;
```

Only indexes `5` through `10` are valid for `MenuKeys`.

### Multidimensional Arrays

MPL supports arrays with up to three dimensions.

```pascal
Var Grid : Array[1..80, 1..25] of Char;
```

Access an element by supplying one index for each dimension:

```pascal
Grid[10, 5] := 'X';
```

Three-dimensional example:

```pascal
Var Values : Array[1..10, 1..10, 1..10] of Integer;
```

Each array dimension increases memory usage. Keep array ranges only as large as the program requires.

### Arrays of Sized Strings

String lengths can be specified for array elements:

```pascal
Var UserNames : Array[1..100] of String[30];
```

This creates 100 strings, each with a maximum length of 30 characters.

## Records

A record groups related fields under one variable type.

Define the record in a `Type` section:

```pascal
Type
  UserSummary = Record
    Name : String[30];
    Calls : LongInt;
    IsActive : Boolean;
  End;
```

Declare a variable using the record type:

```pascal
Var CurrentUser : UserSummary;
```

Access fields with a period:

```pascal
CurrentUser.Name := 'Mystic User';
CurrentUser.Calls := 42;
CurrentUser.IsActive := True;
```

Records can contain arrays:

```pascal
Type
  ScoreRecord = Record
    Name : String[30];
    Scores : Array[1..5] of Integer;
  End;
```

Use an array field by combining field and array syntax:

```pascal
Var Player : ScoreRecord;

Begin
  Player.Scores[1] := 100;
End;
```

Modern MPL 1.12 supports records containing arrays and nested records. Compiler behavior for complex record structures may vary between alpha releases, so test the final structure with the target MPLC version.

### Clearing a Record

A record can be cleared with `FillChar`:

```pascal
Type
  UserSummary = Record
    Name : String[30];
    Calls : LongInt;
    IsActive : Boolean;
  End;

Var CurrentUser : UserSummary;

Begin
  FillChar(CurrentUser, SizeOf(CurrentUser), #0);
End;
```

Use this carefully. `FillChar` writes the same byte across the record and is most appropriate when a zero-filled record is valid.

## Procedure and Function Parameters

Parameters provide variables or values to a procedure or function.

```pascal
Procedure DisplayName(Name String);
Begin
  WriteLn(Name);
End;
```

Without `Var`, the parameter is passed as a value. Changes inside the procedure do not update the caller's variable.

```pascal
Procedure ChangeName(Name String);
Begin
  Name := 'Changed';
End;
```

To allow the procedure to modify the original variable, use a `Var` parameter:

```pascal
Procedure ChangeName(Var Name String);
Begin
  Name := 'Changed';
End;
```

Example call:

```pascal
Var UserName : String = 'Original';

Begin
  ChangeName(UserName);
  WriteLn(UserName);
End;
```

After the call, `UserName` contains `Changed`.

Use `Var` only when the procedure is intended to change the caller's variable.

## Constants Compared with Variables

A constant has a fixed value and uses `Const` rather than `Var`.

```pascal
Const
  MaximumAttempts = 3;
  ProgramName = 'Example';
```

A variable can change:

```pascal
Var Attempts : Integer = 0;

Begin
  Attempts := Attempts + 1;
End;
```

Prefer a constant when the value should remain unchanged throughout the program.

Constants have had limitations in some older MPL engine contexts. Test constants used in unusual assignments, array bounds, record definitions, or compiler expressions against the target MPLC version.

## Mystic Runtime Variables

Mystic exposes many built-in variables that represent the current user, node, configuration, message base, file base, and runtime state.

Examples include variables associated with:

- The current user
- The active message base
- The active file base
- System configuration
- Terminal and node state
- The running MPL program

These are not declared with `Var` in the MPL program. Mystic provides them when the script runs.

Some built-in variables are read-only. Others can change Mystic's current runtime state. Modify a built-in variable only after confirming its documented purpose and side effects.

Built-in variables should be documented separately from user-defined variables because their availability and behavior can change between Mystic releases.

## Naming Conventions

The compiler may accept several naming styles. This wiki uses consistent Pascal-style names for readability.

Recommended examples:

```pascal
Var
  UserName : String[30];
  MessageCount : LongInt;
  IsConnected : Boolean;
```

Guidelines:

- Use descriptive names.
- Use PascalCase for variables.
- Prefix Boolean names with words such as `Is`, `Has`, or `Can`.
- Avoid names that differ only by capitalization.
- Avoid names that match MPL keywords.
- Avoid names that match built-in Mystic procedures, functions, or runtime variables.
- Use short names such as `I` only for small, obvious loops.

Good:

```pascal
Var CurrentMessage : LongInt;
```

Unclear:

```pascal
Var X : LongInt;
```

## Common Variable Mistakes

### Using `=` Instead of `:=`

Incorrect:

```pascal
Counter = 10;
```

Correct:

```pascal
Counter := 10;
```

### Assigning the Wrong Type

Incorrect:

```pascal
Var IsReady : Boolean;

Begin
  IsReady := 'Yes';
End;
```

Correct:

```pascal
IsReady := True;
```

### Exceeding a Sized String

```pascal
Var MenuCode : String[2];

Begin
  MenuCode := 'LONG';
End;
```

The assigned value exceeds the declared string length. Depending on compiler and runtime behavior, it may be truncated or handled unexpectedly.

### Using an Invalid Array Index

```pascal
Var Scores : Array[1..10] of Integer;

Begin
  Scores[0] := 100;
End;
```

Index `0` is outside the declared range.

### Using an Unsigned Type for Negative Values

```pascal
Var Difference : Byte;

Begin
  Difference := -1;
End;
```

Use `Integer` or `LongInt` when negative values are possible.

### Accidentally Hiding a Program Variable

```pascal
Var Counter : Integer = 10;

Procedure UpdateCounter;
Var Counter : Integer = 0;
Begin
  Counter := Counter + 1;
End;
```

The procedure changes its local `Counter`, not the program-level variable.

### Expecting a Value Parameter to Change the Caller

```pascal
Procedure ResetCounter(Counter Integer);
Begin
  Counter := 0;
End;
```

Use `Var Counter Integer` when the original variable must be changed.

## Complete Example

```pascal
Type
  CallerInfo = Record
    Name : String[30];
    Calls : LongInt;
    IsActive : Boolean;
  End;

Var
  CurrentCaller : CallerInfo;
  RecentScores : Array[1..3] of Integer;
  AverageScore : Real;
  I : Byte;

Procedure SetCallerName(Var Caller CallerInfo; Name String);
Begin
  Caller.Name := Name;
End;

Begin
  FillChar(CurrentCaller, SizeOf(CurrentCaller), #0);

  SetCallerName(CurrentCaller, 'Mystic User');

  CurrentCaller.Calls := 42;
  CurrentCaller.IsActive := True;

  RecentScores[1] := 90;
  RecentScores[2] := 95;
  RecentScores[3] := 100;

  AverageScore :=
    (RecentScores[1] + RecentScores[2] + RecentScores[3]) / 3;

  WriteLn('Name: ' + CurrentCaller.Name);
  WriteLn('Calls: ' + Int2Str(CurrentCaller.Calls));

  If CurrentCaller.IsActive Then
    WriteLn('Status: Active');

  For I := 1 To 3 Do
    WriteLn('Score ' + Int2Str(I) + ': ' + Int2Str(RecentScores[I]));
End;
```

> [!NOTE]
> Complex parameter combinations involving records, arrays, or `Var` should be compiled with the target MPLC release before being used as reference examples.

## Documentation Status

This page currently covers:

- Variable declarations
- Initial values
- Assignment
- Program and local scope
- Core scalar types
- Strings and characters
- Signed and unsigned numeric types
- Arrays
- Records
- `Var` parameters
- Constants
- Mystic runtime variables
- Common mistakes

Additional testing is still needed for:

- Exact numeric overflow behavior
- Boundary values for signed numeric types
- Default values of uninitialized variables
- Case sensitivity of identifiers
- Maximum identifier length
- Shadowing behavior in nested local blocks
- Passing arrays and records to procedures
- Returning records from functions
- Array bounds checking
- String truncation behavior
- Type conversion rules
- Differences between current 32-bit and 64-bit Mystic builds

Examples should be tested with the exact Mystic and MPLC version used by the target BBS.

## References

- [Mystic BBS Wiki: Mystic Programming Language](https://wiki.mysticbbs.com/doku.php?id=mpl)
- [Mystic BBS Wiki: Mystic 1.10 Changes](https://wiki.mysticbbs.com/doku.php?id=whats_new_110)
- [Mystic BBS Wiki: Mystic 1.12 Changes](https://wiki.mysticbbs.com/doku.php?id=whats_new_112)
- [Mystic BBS 1.10 Source Archive on GitHub](https://github.com/fidosoft/mysticbbs)