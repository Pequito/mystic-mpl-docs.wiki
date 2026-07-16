Functions group reusable logic under a name and return a value to the calling code.

Typical uses include:

- Calculating a result
- Converting one data type or format into another
- Testing whether a condition is true
- Reading input
- Searching or validating data
- Building and returning a string
- Returning a populated record
- Wrapping a Mystic built-in operation behind a clearer interface

Functions are related to procedures, but they serve different purposes:

| Construct | Purpose |
|---|---|
| Function | Evaluates an operation and returns a value |
| Procedure | Performs an action without returning a value |

> [!NOTE]
> Mystic documentation contains several parameter styles. Older user-defined examples commonly use `Name Type`, while built-in function references frequently use Pascal-style `Name : Type`. The exact punctuation accepted can depend on the MPLC release. Examples on this page use the traditional user-defined MPL form unless demonstrating a newer feature.

## Related Pages

- [[MPL Syntax]]
- [[MPL Variables]]
- [[MPL Procedures]]

## Basic Function

A function begins with the `Function` keyword, followed by its name, parameters, and return type.

```pascal
Function AddTen(Num Byte) : Byte;
Begin
  AddTen := Num + 10;
End;
```

Call the function and store its result:

```pascal
Var Result : Byte;

Begin
  Result := AddTen(5);
  WriteLn(Int2Str(Result));
End;
```

The result is:

```text
15
```

## General Structure

The general structure of a function is:

```pascal
Function FunctionName(ParameterName ParameterType) : ReturnType;
Var
  LocalVariable : ReturnType;
Begin
  // Function statements

  FunctionName := ReturnValue;
End;
```

A function can contain:

- Parameters
- Local constants
- Local variables
- Nested procedures
- Nested functions
- Conditions
- Loops
- Calls to other procedures and functions

The function must assign the value it returns to its own name.

```pascal
Function AddTen(Num Byte) : Byte;
Begin
  AddTen := Num + 10;
End;
```

In this example, the returned value is assigned to `AddTen`.

## Function Placement

Functions are normally declared before the main program block.

```pascal
Function GetWelcomeText : String;
Begin
  GetWelcomeText := 'Welcome to Mystic BBS';
End;

Begin
  WriteLn(GetWelcomeText);
End;
```

A safe source-file order is:

```text
Compiler directives
Uses declarations
Constants
Types
Program-level variables
Procedures and functions
Main Begin/End block
```

MPL compiler behavior can vary by version. Unless the target compiler has been tested otherwise, declare a function before code that calls it.

## Function Names

Use descriptive names that explain the returned result.

Good names:

```text
GetUserName
BuildHeader
CalculateTotal
IsValidChoice
HasAccess
FindMessage
FormatDuration
```

Avoid unclear names:

```text
DoIt
Run
Func1
X
```

This wiki uses PascalCase for function names:

```pascal
Function BuildUserLabel(Name String) : String;
```

Function names should not conflict with:

- MPL keywords
- Mystic built-in functions
- Mystic built-in procedures
- Program variables
- Other user-defined functions or procedures

Mystic has added and renamed built-in functions across releases. A user-defined name that compiles in one version may conflict with a newer built-in name later.

## Returning a Value

MPL returns a value by assigning it to the function name.

```pascal
Function DoubleValue(Value Integer) : Integer;
Begin
  DoubleValue := Value * 2;
End;
```

Use it in an assignment:

```pascal
Var Result : Integer;

Begin
  Result := DoubleValue(10);
End;
```

A function can also be used directly inside an expression:

```pascal
WriteLn(Int2Str(DoubleValue(10)));
```

The return value must be compatible with the declared return type.

Incorrect:

```pascal
Function GetCount : Integer;
Begin
  GetCount := 'Ten';
End;
```

Correct:

```pascal
Function GetCount : Integer;
Begin
  GetCount := 10;
End;
```

## Functions Without Parameters

A function does not need parameters.

```pascal
Function GetProgramTitle : String;
Begin
  GetProgramTitle := 'MPL Function Example';
End;
```

Call it without arguments:

```pascal
Begin
  WriteLn(GetProgramTitle);
End;
```

Existing MPL documentation commonly omits empty parentheses for functions without parameters.

Use:

```pascal
GetProgramTitle
```

rather than assuming this form is required:

```pascal
GetProgramTitle()
```

Test empty-parenthesis support with the target MPLC release before using it as a documentation standard.

## Functions with Parameters

Parameters provide input values to a function.

```pascal
Function AddValues(FirstValue Integer, SecondValue Integer) : Integer;
Begin
  AddValues := FirstValue + SecondValue;
End;
```

Call it with arguments in the same order:

```pascal
Var Total : Integer;

Begin
  Total := AddValues(10, 20);
End;
```

The caller must provide:

1. The correct number of arguments
2. Arguments in the expected order
3. Values compatible with the parameter types

## Parameters and Arguments

The names in a function declaration are **parameters**.

```pascal
Function AddValues(FirstValue Integer, SecondValue Integer) : Integer;
```

The values supplied by the caller are **arguments**.

```pascal
AddValues(10, 20)
```

In this example:

- `FirstValue` and `SecondValue` are parameters.
- `10` and `20` are arguments.

## Value Parameters

A normal parameter receives a value from the caller.

```pascal
Function BuildGreeting(Name String) : String;
Begin
  Name := 'User';
  BuildGreeting := 'Hello, ' + Name;
End;
```

Changing `Name` inside the function should not change the caller's original variable because it is a value parameter.

```pascal
Var UserName : String = 'Christopher';
Var Greeting : String;

Begin
  Greeting := BuildGreeting(UserName);
  WriteLn(UserName);
End;
```

`UserName` should remain:

```text
Christopher
```

Use value parameters when a function only needs to read or temporarily work with supplied data.

## `Var` Parameters

Mystic 1.10 added support for passing a variable's memory location to functions and procedures with the `Var` keyword.

```pascal
Function NormalizeName(Var Name : String) : Boolean;
Begin
  NormalizeName := False;

  If Name = '' Then
  Begin
    Name := 'Guest';
    NormalizeName := True;
  End;
End;
```

Call it with a writable variable:

```pascal
Var
  UserName : String = '';
  WasChanged : Boolean;

Begin
  WasChanged := NormalizeName(UserName);
End;
```

The function can both:

- Return a result through its function name
- Modify one or more caller variables through `Var` parameters

Use this carefully. A function that changes caller state has side effects and may be less predictable than a function that only returns a result.

### Valid `Var` Arguments

A `Var` parameter normally requires writable storage.

Valid:

```pascal
WasChanged := NormalizeName(UserName);
```

Potentially invalid:

```pascal
WasChanged := NormalizeName('Guest');
```

A string literal cannot be modified.

Calculated expressions are also not normal writable variables:

```pascal
Result := UpdateValue(Count + 1);
```

Pass the variable itself:

```pascal
Result := UpdateValue(Count);
```

### When to Use `Var`

A `Var` parameter can be appropriate when a function must:

- Return a primary result and an additional value
- Split a string into two parts
- Normalize input while reporting whether it changed
- Search for data and return the matching index
- Populate a caller-owned record
- Return an error or status code separately

Example pattern:

```pascal
Function SplitName(FullName String, Var FirstName : String,
                   Var LastName : String) : Boolean;
Begin
  SplitName := False;

  FirstName := '';
  LastName := '';

  // Parsing logic would be placed here.

  If FullName <> '' Then
    SplitName := True;
End;
```

Exact multiline parameter syntax should be compiled with the target MPLC release.

## Local Variables

Modern MPL allows local variables inside functions.

```pascal
Function BuildGreeting(Name String) : String;
Var
  Greeting : String;
Begin
  Greeting := 'Hello, ' + Name;
  BuildGreeting := Greeting;
End;
```

`Greeting` is available only inside `BuildGreeting`.

Use local variables for:

- Intermediate calculations
- Temporary strings
- Loop counters
- Status flags
- Values that should not affect the rest of the program

Prefer local variables over program-level variables when the value is used by only one function.

## Local Variable Initialization

Modern MPL allows local variables to be initialized when declared.

```pascal
Function CountLetters(Text String) : Byte;
Var
  Count : Byte = 0;
Begin
  Count := Length(Text);
  CountLetters := Count;
End;
```

The reinitialization behavior of local variables on repeated function calls should be tested with the exact MPLC and Mystic runtime version used by the BBS.

Do not assume a local variable preserves its value between calls.

## Program-Level Variables

A function can read program-level variables.

```pascal
Var DefaultName : String = 'Guest';

Function GetDisplayName(Name String) : String;
Begin
  If Name = '' Then
    GetDisplayName := DefaultName
  Else
    GetDisplayName := Name;
End;
```

A function may also change program-level variables, but this creates a side effect:

```pascal
Var FunctionCalls : LongInt = 0;

Function AddValues(A Integer, B Integer) : Integer;
Begin
  FunctionCalls := FunctionCalls + 1;
  AddValues := A + B;
End;
```

Functions are easier to understand when their result depends only on their parameters and clearly documented Mystic state.

## Variable Shadowing

A local variable can hide a program-level variable with the same name.

```pascal
Var Result : Integer = 100;

Function CalculateResult(Value Integer) : Integer;
Var
  Result : Integer;
Begin
  Result := Value * 2;
  CalculateResult := Result;
End;
```

Inside the function, the local `Result` hides the program-level `Result`.

Avoid shadowing unless the distinction is intentional and obvious.

Clearer:

```pascal
Var ProgramResult : Integer = 100;

Function CalculateResult(Value Integer) : Integer;
Var
  LocalResult : Integer;
Begin
  LocalResult := Value * 2;
  CalculateResult := LocalResult;
End;
```

## Return Types

A function declaration states the type of value it returns.

```pascal
Function IsValid : Boolean;
Function ReadCommand : Char;
Function BuildText : String;
Function GetCount : LongInt;
Function CalculateAverage : Real;
```

Common return types include:

| Return type | Typical use |
|---|---|
| `Boolean` | Success, failure, validation, or condition result |
| `Char` | Keyboard input or one-character command |
| `String` | Text, paths, names, or formatted output |
| `Byte` | Small counters, menu choices, attributes, or status codes |
| `Integer` | Signed calculations and indexes |
| `Word` | Unsigned 16-bit values |
| `LongInt` | Large counters, packed dates, timers, or record values |
| `Cardinal` | Large unsigned values |
| `Real` | Floating-point calculations |
| Record type | A group of related returned fields |

Return arrays and other complex types are not consistently documented and should be tested before being presented as supported.

## Boolean Functions

Boolean functions return `True` or `False`.

```pascal
Function IsEven(Value Integer) : Boolean;
Begin
  IsEven := Value % 2 = 0;
End;
```

Use the function directly in a condition:

```pascal
If IsEven(10) Then
  WriteLn('The value is even');
```

Avoid unnecessary comparisons:

```pascal
If IsEven(10) = True Then
```

Prefer:

```pascal
If IsEven(10) Then
```

Boolean function names should describe a condition:

```text
IsValid
HasAccess
CanDownload
FileExist
DirExist
DateValid
```

## Character Functions

Character functions return one `Char`.

```pascal
Function GetDefaultChoice : Char;
Begin
  GetDefaultChoice := 'Y';
End;
```

Use the result:

```pascal
Var Choice : Char;

Begin
  Choice := GetDefaultChoice;
End;
```

Mystic built-ins such as `ReadKey` and `MorePrompt` also return character values.

## String Functions

String functions return text.

```pascal
Function BuildLabel(Name String, Count LongInt) : String;
Begin
  BuildLabel := Name + ' (' + Int2Str(Count) + ')';
End;
```

Use the result directly:

```pascal
WriteLn(BuildLabel('Mystic', 10));
```

String functions are useful for:

- Formatting output
- Building paths
- Normalizing names
- Extracting part of a string
- Replacing text
- Converting values into display text

Keep the declared string-length limits of destination variables in mind.

```pascal
Var ShortText : String[10];

Begin
  ShortText := BuildLabel('A very long name', 100);
End;
```

The returned text may exceed the destination variable's maximum length.

## Numeric Functions

Numeric functions return a numeric type.

```pascal
Function Square(Value LongInt) : LongInt;
Begin
  Square := Value * Value;
End;
```

Example:

```pascal
WriteLn(Int2Str(Square(12)));
```

Select the return type based on the largest and smallest possible result, not only the input type.

This function can overflow a `Byte` return value:

```pascal
Function DoubleByte(Value Byte) : Byte;
Begin
  DoubleByte := Value * 2;
End;
```

For `Value = 200`, the mathematical result is 400, which does not fit in a `Byte`.

A safer return type is:

```pascal
Function DoubleByte(Value Byte) : Word;
Begin
  DoubleByte := Value * 2;
End;
```

Exact overflow handling can vary by compiler and runtime version.

## Real-Valued Functions

A function can return a `Real`.

```pascal
Function CalculateAverage(Total Real, Count Real) : Real;
Begin
  If Count = 0.0 Then
    CalculateAverage := 0.0
  Else
    CalculateAverage := Total / Count;
End;
```

Floating-point values may not represent every decimal value exactly.

Avoid exact equality tests after complex floating-point calculations unless the expected values are controlled and tested.

## Functions Returning Records

Mystic 1.11 added support for records as function result types.

```pascal
Type
  UserSummary = Record
    Name : String[30];
    Calls : LongInt;
  End;

Function GetDefaultUser : UserSummary;
Var
  User : UserSummary;
Begin
  User.Name := 'Guest';
  User.Calls := 0;

  GetDefaultUser := User;
End;
```

Use the returned record:

```pascal
Var CurrentUser : UserSummary;

Begin
  CurrentUser := GetDefaultUser;

  WriteLn(CurrentUser.Name);
  WriteLn(Int2Str(CurrentUser.Calls));
End;
```

This allows a function to return several related values as one result.

Record-return behavior should be tested when the record contains:

- Arrays
- Nested records
- Large strings
- Several levels of nested fields
- Version-specific Mystic record structures

## Returning a Default Value

A function should assign a result on every possible control path.

Good pattern:

```pascal
Function FindChoice(Input Char) : Byte;
Begin
  FindChoice := 0;

  If Input = 'A' Then
    FindChoice := 1
  Else If Input = 'B' Then
    FindChoice := 2;
End;
```

The function first assigns a safe default and then replaces it when a condition matches.

This is safer than leaving some paths without an assignment:

```pascal
Function FindChoice(Input Char) : Byte;
Begin
  If Input = 'A' Then
    FindChoice := 1;
End;
```

The value returned when `Input` is not `A` may be undefined or version-dependent.

## Exiting a Function Early

`Exit` can be used to leave the current function early.

Assign a return value before leaving:

```pascal
Function SafeDivide(Value Real, Divisor Real) : Real;
Begin
  SafeDivide := 0.0;

  If Divisor = 0.0 Then
    Exit;

  SafeDivide := Value / Divisor;
End;
```

This pattern guarantees a result when the early-exit condition is met.

`Exit` should leave only the current function or procedure. `Halt` terminates the entire MPL program.

| Statement | Effect |
|---|---|
| `Exit` | Leaves the current function or procedure |
| `Halt` | Stops the entire MPL program |

Exact `Exit` behavior inside user-defined functions should be verified with the target MPLC release.

## Calling Functions in Expressions

Functions can be used wherever a compatible value is expected.

Assignment:

```pascal
Total := AddValues(10, 20);
```

Condition:

```pascal
If IsValidChoice(Choice) Then
  WriteLn('Valid');
```

String construction:

```pascal
WriteLn('User: ' + GetDisplayName(UserAlias));
```

Arithmetic:

```pascal
GrandTotal := GetSubtotal + GetTax;
```

Parameter to another function:

```pascal
WriteLn(Int2Str(GetMessageCount));
```

Nested function calls can reduce readability when they become too complex.

Harder to read:

```pascal
WriteLn(BuildLabel(GetDisplayName(UserAlias), GetMessageCount(CurrentBase)));
```

Clearer:

```pascal
Var
  DisplayName : String;
  MessageCount : LongInt;
  LabelText : String;

Begin
  DisplayName := GetDisplayName(UserAlias);
  MessageCount := GetMessageCount(CurrentBase);
  LabelText := BuildLabel(DisplayName, MessageCount);

  WriteLn(LabelText);
End;
```

## Calling a Function Without Using Its Result

Mystic 1.10 added support for calling a function without assigning or otherwise using its returned value.

```pascal
Write('Press a key: ');
ReadKey;
```

`ReadKey` normally returns a character, but the caller can intentionally ignore it.

Another example:

```pascal
DispFile('welcome');
```

A function may perform useful work in addition to returning a value.

Use ignored return values carefully. The discarded value may contain:

- Success or failure information
- User input
- An error status
- A matching record number
- Whether an operation completed

Prefer to store and check the result when it affects program correctness.

```pascal
Var Displayed : Boolean;

Begin
  Displayed := DispFile('welcome');

  If Not Displayed Then
    WriteLn('The display file was not found.');
End;
```

## Functions with Side Effects

A function has a side effect when it changes something beyond its returned result.

Examples include:

- Reading keyboard input
- Displaying text
- Changing a `Var` parameter
- Updating a program-level variable
- Loading Mystic data
- Writing a file
- Modifying a Mystic record
- Changing terminal state

A calculation-only function is usually easier to test:

```pascal
Function AddValues(A Integer, B Integer) : Integer;
Begin
  AddValues := A + B;
End;
```

A side-effecting function requires more context:

```pascal
Function AskToContinue : Boolean;
Begin
  Write('Continue? ');
  AskToContinue := InputYN('');
End;
```

Side effects are not inherently wrong, but they should be clear from the function name and documentation.

## Calling Procedures from Functions

A function can call a procedure.

```pascal
Procedure WriteError(Message String);
Begin
  WriteLn('Error: ' + Message);
End;

Function ValidateName(Name String) : Boolean;
Begin
  ValidateName := False;

  If Name = '' Then
  Begin
    WriteError('Name cannot be blank');
    Exit;
  End;

  ValidateName := True;
End;
```

Be aware that the called procedure may change global state, Mystic data, terminal output, files, or `Var` arguments.

## Calling Other Functions

A function can call another function.

```pascal
Function IsBlank(Text String) : Boolean;
Begin
  IsBlank := Length(Text) = 0;
End;

Function GetDisplayName(Name String) : String;
Begin
  If IsBlank(Name) Then
    GetDisplayName := 'Guest'
  Else
    GetDisplayName := Name;
End;
```

Keep function call chains understandable. A deeply nested chain can make errors harder to trace.

## Nested Functions

Mystic 1.10 added support for defining functions and procedures inside other functions and procedures.

```pascal
Function BuildStatus(IsOnline Boolean) : String;

  Function StatusWord : String;
  Begin
    If IsOnline Then
      StatusWord := 'Online'
    Else
      StatusWord := 'Offline';
  End;

Begin
  BuildStatus := 'Status: ' + StatusWord;
End;
```

`StatusWord` is local to `BuildStatus`.

Use nested functions when:

- The helper is used by only one outer block
- The helper should not be visible elsewhere
- The nesting improves organization

Avoid deep nesting. It makes scope, control flow, and compiler errors harder to understand.

The exact syntax and visibility rules for nested functions should be tested with the target MPLC release.

## Recursive Functions

Mystic 1.10 release notes explicitly document recursive procedures, but do not clearly confirm recursive user-defined functions.

Do not document recursive functions as supported until they have been compiled and executed with the target MPLC version.

For repeated calculations, prefer a loop unless recursion has been verified.

Iterative example:

```pascal
Function Factorial(Value Byte) : LongInt;
Var
  Counter : Byte;
  Result : LongInt = 1;
Begin
  For Counter := 2 To Value Do
    Result := Result * Counter;

  Factorial := Result;
End;
```

## Built-In Functions

Mystic supplies many built-in functions through the MPL runtime.

Examples include:

```pascal
Length(Text)
Int2Str(Value)
Str2Int(Text)
ReadKey
Input(Field, Max, Mode, Default)
FileExist(FileName)
DirExist(Path)
Timer
TimerMS
DateValid(DateText)
BitCheck(BitNumber, Value)
```

Built-in functions can be grouped into areas such as:

- String handling
- Numeric conversion
- Date and time
- Keyboard and terminal input
- File and directory access
- Message bases
- File bases
- User records
- Configuration
- Menu and prompt behavior
- Screen state
- Bit operations

The functions page should explain how functions work. Individual built-in functions should be documented in separate reference pages by category.

## Built-In Function Signatures

Built-in function references commonly use Pascal-style type punctuation:

```pascal
Function Abs(Num : LongInt) : LongInt;
Function Date2Dos(Str : String) : LongInt;
Function BitCheck(B : Byte; I : Integer) : Boolean;
```

Actual calls use commas:

```pascal
If BitCheck(3, UserFlags) Then
  WriteLn('User is marked deleted');
```

Mystic documentation is not completely consistent about commas, semicolons, and colons in displayed signatures.

When documenting a built-in function:

1. Preserve the signature used by the target Mystic release.
2. Provide at least one tested call.
3. State the return type.
4. Explain every parameter.
5. Document side effects.
6. Document version-specific behavior.
7. Identify renamed or removed functions.

## Renamed Functions

Mystic has renamed some built-in functions over time.

Examples from Mystic 1.10 include:

| Older name | Newer name |
|---|---|
| `fExist` | `FileExist` |
| `fErase` | `FileErase` |
| `fCopy` | `FileCopy` |
| `CLS` | `ClrScr` |

Older scripts may use names that no longer match current documentation.

When updating an older script:

- Check the Mystic release notes.
- Search for renamed functions.
- Compile with the target MPLC release.
- Test behavior rather than changing names blindly.
- Keep compatibility notes in the wiki when older names are common.

Some renamed items may be procedures rather than true return-value functions despite older documentation calling them functions.

## Removed Functions

Mystic has also removed functions when newer behavior made them unnecessary.

For example, Mystic 1.10 removed `IsNoFile` after `DispFile` gained a Boolean result indicating whether a file was displayed.

When a function is missing:

1. Check whether it was renamed.
2. Check whether its behavior moved into another function.
3. Check whether the underlying Mystic runtime now provides the value directly.
4. Check the release notes for removal details.

## Functions and `Uses`

Some built-in functions require a `Uses` declaration associated with a Mystic record or feature area.

Example structure:

```pascal
Uses USER;

Begin
  GetThisUser;

  If CheckPW(PasswordText) Then
    WriteLn('Password matches');
End;
```

Requirements vary by function and Mystic version.

Document for each built-in function:

- Required `Uses` section
- Required record-loading procedure
- Required current Mystic context
- Whether the function is read-only
- Whether it changes runtime state
- Whether it writes data

## Functions That Depend on Loaded Records

Some Mystic functions operate on the currently loaded user, message base, file base, or configuration record.

Example pattern:

```pascal
GetThisUser;

If CheckPW(PasswordText) Then
  WriteLn('Password matches');
```

The function may return an incorrect or meaningless result when the expected record has not been loaded.

Before calling a context-dependent function:

1. Load the correct record.
2. Validate that loading succeeded.
3. Confirm the current record index or context.
4. Call the function.
5. Check the return value.

## Functions and Error Handling

A function can report failure through its return value.

Boolean result:

```pascal
If FileExist(FileName) Then
  WriteLn('File exists')
Else
  WriteLn('File not found');
```

Numeric status code:

```pascal
Status := ValidatePassword(PasswordText);
```

Sentinel result:

```pascal
Position := FindText(SearchText, SourceText);
```

When documenting a function, define:

- What indicates success
- What indicates failure
- Whether zero is a valid result
- Whether an empty string is a valid result
- Whether an error changes `IoResult`
- Whether the function can partially complete its operation

Do not ignore a result that communicates failure.

## Function Design Guidelines

### Return One Primary Result

A function should have one clear returned result.

Good:

```pascal
Function CalculateTotal(Subtotal Real, Tax Real) : Real;
```

Unclear:

```pascal
Function DoSeveralThings : Integer;
```

### Prefer Descriptive Names

The name should describe the returned value or condition.

```text
GetUserName
BuildPrompt
CalculateAverage
IsValidDate
HasFileAccess
```

### Avoid Hidden State Changes

Less predictable:

```pascal
Function GetNextCount : LongInt;
Begin
  GlobalCount := GlobalCount + 1;
  GetNextCount := GlobalCount;
End;
```

More explicit:

```pascal
Function AddOne(Value LongInt) : LongInt;
Begin
  AddOne := Value + 1;
End;
```

### Assign a Result on Every Path

Initialize the function result before conditions or early exits.

```pascal
Function FindChoice(Input Char) : Byte;
Begin
  FindChoice := 0;

  If Input = 'A' Then
    FindChoice := 1;
End;
```

### Keep Functions Focused

A function should not validate input, modify several records, write multiple files, redraw the screen, and return a value unless that complete operation is genuinely one responsibility.

Break large operations into smaller functions and procedures.

### Use Boolean Functions for Questions

Names beginning with `Is`, `Has`, or `Can` make conditions easier to read.

```pascal
If HasAccess(UserLevel) Then
  DisplayMenu;
```

### Document Side Effects

A function that reads input, writes a file, changes a record, or modifies a `Var` parameter should say so clearly.

```pascal
// Normalizes Name in place and returns True when it changed.
Function NormalizeName(Var Name : String) : Boolean;
```

### Choose an Appropriate Return Type

Do not return a `Byte` when the result may exceed 255.

Do not return an unsigned type when negative values communicate an error or valid result.

Do not return a short string type when the produced text may be longer.

## Common Function Mistakes

### Forgetting the Return Type

Incorrect:

```pascal
Function AddTen(Value Integer);
Begin
  AddTen := Value + 10;
End;
```

Correct:

```pascal
Function AddTen(Value Integer) : Integer;
Begin
  AddTen := Value + 10;
End;
```

### Forgetting to Assign the Function Result

Incorrect:

```pascal
Function AddTen(Value Integer) : Integer;
Var
  Result : Integer;
Begin
  Result := Value + 10;
End;
```

Correct:

```pascal
Function AddTen(Value Integer) : Integer;
Var
  Result : Integer;
Begin
  Result := Value + 10;
  AddTen := Result;
End;
```

### Assigning to the Wrong Name

Incorrect:

```pascal
Function AddTen(Value Integer) : Integer;
Begin
  Result := Value + 10;
End;
```

Correct:

```pascal
AddTen := Value + 10;
```

### Returning the Wrong Type

Incorrect:

```pascal
Function GetStatus : Boolean;
Begin
  GetStatus := 'Online';
End;
```

Correct:

```pascal
Function GetStatus : Boolean;
Begin
  GetStatus := True;
End;
```

### Leaving a Control Path Without a Result

Risky:

```pascal
Function GetChoice(Input Char) : Byte;
Begin
  If Input = 'A' Then
    GetChoice := 1;
End;
```

Safer:

```pascal
Function GetChoice(Input Char) : Byte;
Begin
  GetChoice := 0;

  If Input = 'A' Then
    GetChoice := 1;
End;
```

### Passing the Wrong Number of Arguments

Incorrect:

```pascal
Function AddValues(A Integer, B Integer) : Integer;
Begin
  AddValues := A + B;
End;

Begin
  WriteLn(Int2Str(AddValues(10)));
End;
```

The second argument is missing.

### Passing the Wrong Type

Incorrect:

```pascal
Result := AddValues('Ten', 20);
```

Correct:

```pascal
Result := AddValues(10, 20);
```

### Passing a Literal to a `Var` Parameter

Incorrect:

```pascal
Changed := NormalizeName('Guest');
```

Correct:

```pascal
Var UserName : String = 'Guest';

Begin
  Changed := NormalizeName(UserName);
End;
```

### Ignoring an Important Return Value

Risky:

```pascal
DispFile('welcome');
```

Safer when the result matters:

```pascal
If Not DispFile('welcome') Then
  WriteLn('Unable to display welcome file.');
```

### Confusing a Function with a Procedure

Incorrect:

```pascal
GetUserName;
```

when the returned value is required.

Correct:

```pascal
UserName := GetUserName;
```

A function can be called without using its result in modern MPL, but doing so should be intentional.

### Using a Built-In Name

Potential conflict:

```pascal
Function Pause : Boolean;
```

Mystic 1.10 added a built-in `Pause` function. A user function with the same name must be renamed.

### Assuming Recursive Functions Are Supported

Recursive procedures are documented in Mystic 1.10. Recursive functions are not clearly confirmed by the same release notes.

Use an iterative implementation until recursive function behavior has been tested.

### Assuming Old Function Names Still Exist

Older code may call:

```pascal
fExist(FileName)
```

Modern code uses:

```pascal
FileExist(FileName)
```

Compile and review release notes when updating older source.

## Complete Example

```pascal
Type
  UserSummary = Record
    Name : String[30];
    Calls : LongInt;
    IsActive : Boolean;
  End;

Function NormalizeName(Name String) : String;
Begin
  If Name = '' Then
    NormalizeName := 'Guest'
  Else
    NormalizeName := Name;
End;

Function IsActiveUser(User UserSummary) : Boolean;
Begin
  IsActiveUser := User.IsActive And (User.Calls > 0);
End;

Function BuildUserLabel(User UserSummary) : String;
Var
  StatusText : String;
Begin
  If IsActiveUser(User) Then
    StatusText := 'Active'
  Else
    StatusText := 'Inactive';

  BuildUserLabel :=
    NormalizeName(User.Name) +
    ' - Calls: ' +
    Int2Str(User.Calls) +
    ' - ' +
    StatusText;
End;

Function GetDefaultUser : UserSummary;
Var
  User : UserSummary;
Begin
  User.Name := 'Guest';
  User.Calls := 0;
  User.IsActive := False;

  GetDefaultUser := User;
End;

Var
  CurrentUser : UserSummary;
  DisplayText : String;

Begin
  CurrentUser := GetDefaultUser;

  CurrentUser.Name := 'Mystic User';
  CurrentUser.Calls := 42;
  CurrentUser.IsActive := True;

  DisplayText := BuildUserLabel(CurrentUser);

  WriteLn(DisplayText);
  Pause;
End;
```

This example demonstrates:

- String-returning functions
- Boolean-returning functions
- Record-returning functions
- Parameters
- Local variables
- Calls between functions
- Use of a function result in an expression
- Assignment of a record result

> [!WARNING]
> Record parameters, record return values, and parameter punctuation should be compiled with the exact MPLC release used by the BBS before this example is treated as authoritative.

## Suggested Function Test Program

Before documenting compiler-specific behavior as final, create a test program covering:

```text
Function without parameters
Function with one parameter
Function with several parameters
Boolean return
Char return
String return
Integer return
LongInt return
Real return
Record return
Local variable initialization
Var parameter
Early Exit
Nested function
Ignored return value
Function in an include file
Function using a Mystic loaded record
Function name conflict with a built-in
```

Record the environment:

```text
Mystic version:
MPLC version:
Operating system:
Architecture:
Compile result:
Runtime result:
```

## Documentation Status

This page currently covers:

- User-defined function syntax
- Function placement
- Return-value assignment
- Parameters and arguments
- Value parameters
- `Var` parameters
- Local variables
- Program-level variables
- Core return types
- Boolean functions
- String functions
- Numeric functions
- Record-returning functions
- Default results
- Early exits
- Calls in expressions
- Ignored return values
- Side effects
- Nested functions
- Built-in functions
- Renamed and removed functions
- Mystic record context
- Error handling
- Design guidelines
- Common mistakes

Additional compiler testing is still needed for:

- Exact accepted parameter punctuation
- Empty parentheses on parameterless functions
- Multiple `Var` parameters
- Mixed value and `Var` parameters
- Array parameters
- Array return values
- Record parameters
- Records containing arrays
- Nested function declaration syntax
- Recursive functions
- Function declaration order
- Identifier case sensitivity
- Function overloading
- Optional or default parameters
- Maximum parameter count
- Maximum call depth
- Local variable initialization on repeated calls
- Forward declarations
- C-like alternate syntax
- Differences between 32-bit and 64-bit Mystic builds

Examples should be tested with the exact Mystic and MPLC version used by the target BBS.

## References

- [Mystic BBS Wiki: Mystic Programming Language](https://wiki.mysticbbs.com/doku.php?id=mpl)
- [Mystic BBS Wiki: General Functions and Procedures](https://wiki.mysticbbs.com/doku.php?id=mpl_functions)
- [Mystic BBS Wiki: Mystic 1.10 Changes](https://wiki.mysticbbs.com/doku.php?id=whats_new_110)
- [Mystic BBS Wiki: Mystic 1.11 Changes](https://wiki.mysticbbs.com/doku.php?id=whats_new_111)
- [Mystic BBS Wiki: Mystic 1.12 Changes](https://wiki.mysticbbs.com/doku.php?id=whats_new_112)
- [Mystic BBS Source and Release Notes](https://github.com/fidosoft/mysticbbs)