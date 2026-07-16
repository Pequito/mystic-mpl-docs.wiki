Procedures group reusable statements under a name. They are used when a program needs to perform an action without returning a value.

Typical uses include:

- Drawing part of a screen
- Displaying a message
- Validating or changing program state
- Updating a variable through a `Var` parameter
- Loading or saving Mystic data
- Separating a large MPL program into smaller operations

Procedures are related to functions, but they serve different purposes:

| Construct | Purpose |
|---|---|
| Procedure | Performs an action without returning a value |
| Function | Evaluates an operation and returns a value |

> [!NOTE]
> Mystic documentation contains several procedure signature styles. Older user-defined examples commonly use `Name Type`, while built-in procedure references often use Pascal-style `Name : Type`. The exact syntax accepted can depend on the MPLC release. The examples on this page use the traditional user-defined MPL style unless a newer feature is being demonstrated.

## Related Pages

- [[MPL Syntax]]
- [[MPL Variables]]
- [[MPL Functions]]

## Basic Procedure

A procedure begins with the `Procedure` keyword followed by its name.

```pascal
Procedure DisplayWelcome;
Begin
  WriteLn('Welcome to Mystic BBS');
End;
```

Call the procedure by writing its name:

```pascal
Begin
  DisplayWelcome;
End;
```

When called, MPL enters the procedure, executes its statements, and then returns to the statement following the call.

## General Structure

The general structure of a procedure is:

```pascal
Procedure ProcedureName;
Var
  LocalVariable : String;
Begin
  // Procedure statements
End;
```

A procedure may contain:

- Parameters
- Local constants
- Local variables
- Nested procedures
- Nested functions
- Conditions
- Loops
- Calls to other procedures and functions

The `Begin` keyword is retained for Pascal-style structure. Older MPL documentation states that it may be ignored in some procedure contexts, but using `Begin` and `End` consistently makes the code clearer and avoids ambiguity.

## Procedure Placement

Procedures are normally declared before the main program block.

```pascal
Procedure DisplayHeader;
Begin
  WriteLn('MPL Example');
  WriteLn('-----------');
End;

Begin
  DisplayHeader;
  WriteLn('Main program');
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

MPL compiler behavior can vary by version. Unless the target compiler has been tested otherwise, declare a procedure before code that calls it.

## Procedure Names

Use descriptive procedure names that describe an action.

Good names:

```pascal
DisplayHeader
LoadConfiguration
ResetScreen
ShowUserSummary
SaveCurrentRecord
```

Avoid unclear names:

```pascal
DoIt
Run
Proc1
X
```

This wiki uses PascalCase for procedure names:

```pascal
Procedure DisplayUserStatus;
```

Procedure names should not conflict with:

- MPL keywords
- Mystic built-in procedures
- Mystic built-in functions
- Program variables
- Other user-defined procedures or functions

## Calling a Procedure

A procedure with no parameters can be called by name:

```pascal
ClrScr;
DisplayWelcome;
Pause;
```

Parentheses are generally unnecessary when no arguments are passed:

```pascal
DisplayWelcome;
```

Some existing MPL source uses procedure calls without semicolons:

```pascal
DisplayWelcome
```

This wiki uses semicolons consistently for readability.

## Procedures with Parameters

Parameters allow the caller to provide values to a procedure.

```pascal
Procedure DisplayMessage(Message String);
Begin
  WriteLn(Message);
End;
```

Call it with a matching value:

```pascal
Begin
  DisplayMessage('Welcome to the BBS');
End;
```

The value passed by the caller is called an **argument**. The named value in the procedure declaration is called a **parameter**.

In this example:

```pascal
DisplayMessage('Welcome');
```

- `Message` is the parameter.
- `'Welcome'` is the argument.

## Multiple Parameters

Separate multiple parameters with commas in the traditional user-defined MPL syntax:

```pascal
Procedure DisplayAt(X Byte, Y Byte, Text String);
Begin
  GotoXY(X, Y);
  WriteLn(Text);
End;
```

Call the procedure with arguments in the same order:

```pascal
DisplayAt(10, 5, 'Mystic BBS');
```

The caller must provide:

1. The correct number of arguments
2. Arguments in the expected order
3. Values compatible with the declared parameter types

Incorrect argument order can compile while still producing incorrect behavior when the types are compatible.

```pascal
DisplayAt(5, 10, 'Mystic BBS');
```

This places the text at column 5, row 10 rather than column 10, row 5.

## Value Parameters

A normal parameter receives a value from the caller.

```pascal
Procedure ChangeName(Name String);
Begin
  Name := 'Changed';
End;
```

Example:

```pascal
Var UserName : String = 'Original';

Begin
  ChangeName(UserName);
  WriteLn(UserName);
End;
```

The procedure changes its local parameter. The caller's `UserName` should remain unchanged because the parameter was not declared with `Var`.

Use a normal value parameter when the procedure only needs to read or temporarily work with the supplied value.

## `Var` Parameters

A `Var` parameter allows the procedure to access and modify the caller's variable.

Mystic 1.10 added Pascal-style `Var` parameter support. The documented form is:

```pascal
Procedure ChangeName(Var Name : String);
Begin
  Name := 'Changed';
End;
```

Call it with a variable:

```pascal
Var UserName : String = 'Original';

Begin
  ChangeName(UserName);
  WriteLn(UserName);
End;
```

After the call, `UserName` contains:

```text
Changed
```

Use a `Var` parameter when the procedure is intentionally expected to update the caller's value.

Common uses include:

- Returning more than one result
- Updating counters
- Modifying strings
- Filling record fields
- Returning screen coordinates
- Loading data into caller-owned variables

### Valid `Var` Arguments

A `Var` parameter normally requires a variable or writable storage location.

Valid:

```pascal
ChangeName(UserName);
```

Potentially invalid:

```pascal
ChangeName('Guest');
```

A string literal is not a writable variable.

The same issue applies to calculated expressions:

```pascal
IncreaseCounter(Counter + 1);
```

Pass the actual variable instead:

```pascal
IncreaseCounter(Counter);
```

### Use `Var` Deliberately

Do not add `Var` merely because a parameter is large or frequently used. It changes the procedure's behavior and allows the caller's state to be modified.

Prefer:

```pascal
Procedure DisplayName(Name String);
```

when the procedure only reads the name.

Use:

```pascal
Procedure NormalizeName(Var Name : String);
```

when the procedure is expected to replace or modify it.

## Local Variables

Modern MPL allows variables to be declared inside a procedure.

```pascal
Procedure DisplayGreeting(Name String);
Var
  Message : String;
Begin
  Message := 'Hello, ' + Name;
  WriteLn(Message);
End;
```

`Message` is local to `DisplayGreeting`.

Code outside the procedure cannot directly access that local variable.

Local variables are useful for:

- Temporary calculations
- Loop counters
- Intermediate strings
- Procedure-specific flags
- Values that should not affect the rest of the program

Prefer local variables when a value is needed only by one procedure.

## Local Variable Initialization

Modern MPL allows local variables to be initialized when declared.

```pascal
Procedure CountAttempts;
Var
  Attempt : Byte = 0;
Begin
  Attempt := Attempt + 1;
  WriteLn(Int2Str(Attempt));
End;
```

The lifetime and reinitialization behavior of local variables should be tested with the target MPLC and Mystic runtime when a procedure is called repeatedly.

Do not rely on a local variable preserving its value between calls unless that behavior has been confirmed.

## Program-Level Variables

A procedure can access program-level variables declared outside it.

```pascal
Var TotalCalls : LongInt = 0;

Procedure AddCall;
Begin
  TotalCalls := TotalCalls + 1;
End;
```

This is useful for genuinely shared program state, but excessive use of global variables makes procedure behavior less obvious.

The following procedure depends on hidden external state:

```pascal
Procedure AddCall;
Begin
  TotalCalls := TotalCalls + 1;
End;
```

A more explicit form uses a `Var` parameter:

```pascal
Procedure AddCall(Var Count : LongInt);
Begin
  Count := Count + 1;
End;
```

Call it with:

```pascal
AddCall(TotalCalls);
```

The second version makes the modified value visible at the call site.

## Variable Shadowing

A local variable may use the same name as a program-level variable.

```pascal
Var Counter : Integer = 100;

Procedure ShowCounter;
Var
  Counter : Integer = 1;
Begin
  WriteLn(Int2Str(Counter));
End;
```

Inside `ShowCounter`, the local `Counter` hides the program-level `Counter`.

Avoid shadowing unless it is intentional. Distinct names are clearer:

```pascal
Var TotalCounter : Integer = 100;

Procedure ShowCounter;
Var
  LocalCounter : Integer = 1;
Begin
  WriteLn(Int2Str(LocalCounter));
End;
```

## Calling Other Procedures

A procedure can call another procedure.

```pascal
Procedure DisplayDivider;
Begin
  WriteLn('--------------------');
End;

Procedure DisplayHeader;
Begin
  DisplayDivider;
  WriteLn('Mystic BBS');
  DisplayDivider;
End;
```

The called procedure should normally be declared before the procedure that calls it.

```pascal
Begin
  DisplayHeader;
End;
```

Keep call chains understandable. A procedure that calls many other procedures may be coordinating a larger operation and should be named accordingly.

```pascal
Procedure DisplayMainScreen;
Begin
  ClearMainArea;
  DisplayHeader;
  DisplayMenu;
  DisplayFooter;
End;
```

## Calling Functions from Procedures

A procedure can call a function and use its returned value.

```pascal
Procedure DisplayNameLength(Name String);
Var
  NameLength : Byte;
Begin
  NameLength := Length(Name);
  WriteLn('Length: ' + Int2Str(NameLength));
End;
```

A function may also be used directly in an expression:

```pascal
Procedure DisplayNameLength(Name String);
Begin
  WriteLn('Length: ' + Int2Str(Length(Name)));
End;
```

Modern MPL also allows some functions to be called without assigning their returned value. This can be useful when the function has a meaningful side effect, but it can also hide an accidentally ignored result.

## Nested Procedures

Mystic 1.10 added support for defining a procedure inside another procedure or function.

```pascal
Procedure DisplayBox;
  Procedure DisplayBorder;
  Begin
    WriteLn('+------------------+');
  End;
Begin
  DisplayBorder;
  WriteLn('|    Mystic BBS    |');
  DisplayBorder;
End;
```

`DisplayBorder` is local to `DisplayBox`.

Use nested procedures when:

- The helper is used only by one outer procedure
- The helper should not be visible to the rest of the program
- The nested structure improves readability

Avoid deeply nested procedures. Excessive nesting makes control flow and variable scope harder to follow.

> [!NOTE]
> Exact declaration indentation and semicolon requirements for nested procedures should be tested with the target MPLC version.

## Recursive Procedures

Mystic 1.10 added support for recursive procedures.

A recursive procedure calls itself:

```pascal
Procedure CountDown(Value Integer);
Begin
  If Value > 0 Then
  Begin
    WriteLn(Int2Str(Value));
    CountDown(Value - 1);
  End;
End;
```

Call it with:

```pascal
Begin
  CountDown(5);
End;
```

Output:

```text
5
4
3
2
1
```

Every recursive procedure must have a condition that eventually stops recursion.

Incorrect:

```pascal
Procedure Endless;
Begin
  Endless;
End;
```

This never reaches a stopping condition and may exhaust the MPL runtime's available call stack or memory.

For simple repetition, a loop is usually clearer and safer than recursion.

## Exiting a Procedure Early

Use `Exit` to leave the current procedure before reaching its final `End`.

```pascal
Procedure DisplayUser(Name String);
Begin
  If Name = '' Then
    Exit;

  WriteLn('User: ' + Name);
End;
```

`Exit` returns control to the caller.

It does not terminate the entire MPL program.

Use early exits to handle invalid input or completed conditions without deeply nested blocks.

```pascal
Procedure ProcessChoice(Choice Char);
Begin
  If Choice = 'Q' Then
    Exit;

  If Choice = #0 Then
    Exit;

  WriteLn('Processing choice: ' + Choice);
End;
```

## `Exit` Compared with `Halt`

`Exit` and `Halt` have different scopes.

| Statement | Effect |
|---|---|
| `Exit` | Leaves the current procedure or function |
| `Halt` | Stops the MPL program and returns control to Mystic |

Example using `Exit`:

```pascal
Procedure DisplayOptionalText(Text String);
Begin
  If Text = '' Then
    Exit;

  WriteLn(Text);
End;
```

Example using `Halt`:

```pascal
Procedure RequireANSI;
Begin
  If Graphics = 0 Then
  Begin
    WriteLn('ANSI graphics are required.');
    Halt;
  End;
End;
```

Use `Halt` only when continuing the entire program is not valid.

## Procedures and Conditions

Procedures can contain normal MPL conditional logic.

```pascal
Procedure DisplayStatus(IsOnline Boolean);
Begin
  If IsOnline Then
    WriteLn('Status: Online')
  Else
    WriteLn('Status: Offline');
End;
```

Use `Begin` and `End` when a branch contains more than one statement:

```pascal
Procedure DisplayStatus(IsOnline Boolean);
Begin
  If IsOnline Then
  Begin
    WriteLn('Status: Online');
    WriteLn('The user is available.');
  End
  Else
  Begin
    WriteLn('Status: Offline');
    WriteLn('The user is unavailable.');
  End;
End;
```

## Procedures and Loops

Procedures can contain `For`, `While`, and `Repeat` loops.

```pascal
Procedure DisplayNumbers(Maximum Byte);
Var
  Counter : Byte;
Begin
  For Counter := 1 To Maximum Do
    WriteLn(Int2Str(Counter));
End;
```

Call it with:

```pascal
DisplayNumbers(5);
```

Keep loop variables local when they are used only by the procedure.

## Procedures and Records

A procedure can work with record variables.

```pascal
Type
  UserSummary = Record
    Name : String[30];
    Calls : LongInt;
  End;

Procedure DisplayUser(User UserSummary);
Begin
  WriteLn('Name: ' + User.Name);
  WriteLn('Calls: ' + Int2Str(User.Calls));
End;
```

To modify the original record, a `Var` parameter may be required:

```pascal
Procedure ResetUser(Var User : UserSummary);
Begin
  User.Name := '';
  User.Calls := 0;
End;
```

Record parameter behavior should be tested with the target MPLC version, especially for nested records, arrays inside records, and large record types.

## Procedures and Arrays

Array parameters are version-sensitive and are not consistently documented across old MPL references.

A safer approach for small programs is to:

- Use a program-level array
- Operate on one array element at a time
- Wrap the array inside a tested record type
- Confirm the syntax directly with the target MPLC version

Do not publish an array-parameter signature as definitive until it has been compiled and executed successfully.

## Built-In Procedures

Mystic provides many built-in procedures. They are called like user-defined procedures but are supplied by the MPL runtime.

Examples include:

```pascal
ClrScr;
GotoXY(1, 10);
Pause;
Delay(1000);
SetPromptInfo(1, 'Hello');
```

Built-in procedures can:

- Change terminal output
- Read or write files
- Update Mystic records
- Modify user data
- Invoke menu commands
- Control runtime behavior
- Terminate a program or connection

Some built-in procedures depend on a `Uses` declaration or on Mystic runtime data being loaded first.

Example:

```pascal
Uses CFG;

Begin
  GetCFG;
  WriteLn(CfgSysPath);
End;
```

Consult the procedure's reference before calling it.

## Built-In Procedures with Output Parameters

Some Mystic built-ins change variables supplied by the caller even when older documentation does not visibly mark those arguments with `Var`.

Example pattern:

```pascal
Var
  X : Byte;
  Y : Byte;
  Attr : Byte;

Begin
  GetScreenInfo(1, X, Y, Attr);
End;
```

After the call, the supplied variables contain values set by the procedure.

For built-in procedures, use the exact signature and example documented for the target Mystic release.

## Procedures That Modify Mystic Data

Some built-in procedures write changes to Mystic data files or runtime state.

Example pattern:

```pascal
Begin
  GetThisUser;

  UserAlias := 'New Alias';

  PutThisUser;
End;
```

Loading a record and changing its variables does not necessarily save it. A corresponding `Put` procedure may be required.

Before using a data-writing procedure:

1. Load the correct record.
2. Validate the record number or current context.
3. Change only intended fields.
4. Save with the correct procedure.
5. Test using backup data.
6. Check `IoResult` or the documented result mechanism where applicable.

Procedures that update user, message-base, file-base, or configuration records should be treated as write operations.

## Procedures in Included Files

MPL supports source inclusion with `#include`.

A shared file can contain reusable procedures:

```pascal
// common.mps

Procedure DisplayDivider;
Begin
  WriteLn('--------------------');
End;
```

Include it in another source file:

```pascal
#include common.mps

Begin
  DisplayDivider;
End;
```

Older Mystic documentation states that included procedures and functions may be compiled even when unused.

Use include files to organize related helpers, but avoid creating one large include file containing unrelated procedures.

Possible organization:

```text
includes/
  display.mps
  files.mps
  input.mps
  strings.mps
```

Include behavior and path handling may differ by platform and MPLC version. Test includes on the same operating system used by the BBS.

## Procedure Design Guidelines

### Keep One Clear Responsibility

Good:

```pascal
Procedure DisplayHeader;
```

Too broad:

```pascal
Procedure RunEverything;
```

A procedure should perform one identifiable operation.

### Prefer Explicit Inputs

Less clear:

```pascal
Procedure DisplayCurrent;
Begin
  WriteLn(CurrentName);
End;
```

Clearer:

```pascal
Procedure DisplayName(Name String);
Begin
  WriteLn(Name);
End;
```

The second procedure shows its dependency in its parameter list.

### Limit Hidden Changes

A procedure that changes several program-level variables can be difficult to understand.

Prefer explicit `Var` parameters for values the caller expects to be changed.

### Keep Procedures Small

Large procedures should be divided into smaller helpers.

Instead of:

```pascal
Procedure DisplayEntireApplication;
Begin
  // Hundreds of lines
End;
```

Use:

```pascal
Procedure DisplayApplication;
Begin
  DisplayHeader;
  DisplayBody;
  DisplayCommands;
  DisplayFooter;
End;
```

### Use Action-Oriented Names

Procedures perform actions, so names should usually begin with a verb:

```text
Display
Load
Save
Reset
Update
Validate
Clear
Read
Write
Show
Build
```

### Document Side Effects

Add a comment when a procedure changes Mystic data, global state, a file, or a `Var` parameter.

```pascal
// Updates the caller's count.
Procedure IncreaseCount(Var Count : LongInt);
Begin
  Count := Count + 1;
End;
```

## Common Procedure Mistakes

### Defining the Procedure After the Main Block

Potentially incorrect:

```pascal
Begin
  DisplayWelcome;
End;

Procedure DisplayWelcome;
Begin
  WriteLn('Welcome');
End;
```

Safer:

```pascal
Procedure DisplayWelcome;
Begin
  WriteLn('Welcome');
End;

Begin
  DisplayWelcome;
End;
```

### Forgetting to Call the Procedure

Defining a procedure does not execute it.

```pascal
Procedure DisplayWelcome;
Begin
  WriteLn('Welcome');
End;
```

It must be called:

```pascal
Begin
  DisplayWelcome;
End;
```

### Passing the Wrong Number of Arguments

Incorrect:

```pascal
Procedure DisplayAt(X Byte, Y Byte, Text String);
Begin
  GotoXY(X, Y);
  WriteLn(Text);
End;

Begin
  DisplayAt(10, 5);
End;
```

The `Text` argument is missing.

### Passing the Wrong Type

Incorrect:

```pascal
Procedure SetRow(Row Byte);
Begin
  GotoXY(1, Row);
End;

Begin
  SetRow('Ten');
End;
```

Correct:

```pascal
SetRow(10);
```

### Expecting a Value Parameter to Change the Caller

Incorrect expectation:

```pascal
Procedure ResetCount(Count Integer);
Begin
  Count := 0;
End;
```

Use a `Var` parameter when the original variable must change:

```pascal
Procedure ResetCount(Var Count : Integer);
Begin
  Count := 0;
End;
```

### Passing a Literal to a `Var` Parameter

Incorrect:

```pascal
ResetCount(10);
```

Correct:

```pascal
Var Count : Integer = 10;

Begin
  ResetCount(Count);
End;
```

### Accidentally Modifying Global State

```pascal
Var Count : Integer;

Procedure DisplayMessage;
Begin
  Count := 0;
  WriteLn('Hello');
End;
```

The reset is unrelated to the procedure's name and is easy to miss.

Rename the procedure or remove the hidden state change.

### Forgetting a Recursive Stop Condition

Incorrect:

```pascal
Procedure RepeatForever;
Begin
  RepeatForever;
End;
```

Correct:

```pascal
Procedure CountDown(Value Integer);
Begin
  If Value <= 0 Then
    Exit;

  WriteLn(Int2Str(Value));
  CountDown(Value - 1);
End;
```

### Using `Halt` When `Exit` Is Intended

```pascal
Procedure DisplayOptional(Text String);
Begin
  If Text = '' Then
    Halt;
End;
```

This stops the entire program.

Use:

```pascal
If Text = '' Then
  Exit;
```

### Confusing Procedures with Functions

Incorrect:

```pascal
Result := DisplayWelcome;
```

A procedure does not return a value.

Use a function when a result is required.

## Complete Example

```pascal
Var
  UserName : String[30] = 'Guest';
  LoginCount : LongInt = 0;

Procedure DisplayDivider;
Begin
  WriteLn('------------------------------');
End;

Procedure DisplayHeader(Title String);
Begin
  DisplayDivider;
  WriteLn(Title);
  DisplayDivider;
End;

Procedure NormalizeName(Var Name : String);
Begin
  If Name = '' Then
    Name := 'Guest';
End;

Procedure IncreaseCount(Var Count : LongInt);
Begin
  Count := Count + 1;
End;

Procedure DisplayUser(Name String, Count LongInt);
Var
  Message : String;
Begin
  Message := 'User: ' + Name;
  WriteLn(Message);
  WriteLn('Login count: ' + Int2Str(Count));
End;

Procedure RunExample;
Begin
  NormalizeName(UserName);
  IncreaseCount(LoginCount);

  DisplayHeader('MPL Procedure Example');
  DisplayUser(UserName, LoginCount);
End;

Begin
  RunExample;
  Pause;
End;
```

This example demonstrates:

- Procedures without parameters
- Value parameters
- `Var` parameters
- Local variables
- Calls between procedures
- Program-level variables
- Separation of display and update operations

> [!WARNING]
> MPL documentation is inconsistent about parameter punctuation. Compile this example with the target MPLC release before treating the exact parameter syntax as authoritative. If MPLC rejects a signature, compare the traditional `Name Type` form with the Pascal-style `Name : Type` form used by built-in references and newer `Var` documentation.

## Suggested Procedure Test Program

Before documenting compiler-specific behavior as final, create a small test program covering:

```text
Procedure without parameters
Procedure with one value parameter
Procedure with several parameters
Procedure with one Var parameter
Local variable initialization
Nested procedure
Recursive procedure
Exit from a procedure
Procedure stored in an include file
Procedure that changes a record
Procedure that changes an array element
```

Record the test environment:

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

- Basic procedure definitions
- Procedure placement
- Calls
- Value parameters
- `Var` parameters
- Local variables
- Program-level variables
- Nested procedures
- Recursive procedures
- `Exit` and `Halt`
- Records and arrays
- Built-in procedures
- Mystic data-writing procedures
- Include files
- Design guidelines
- Common mistakes

Additional compiler testing is still needed for:

- Exact accepted parameter punctuation
- Multiple `Var` parameters
- Mixed value and `Var` parameters
- Array parameters
- Record parameters
- Nested procedure declaration syntax
- Procedure declaration order
- Identifier case sensitivity
- Procedure overloading
- Optional or default parameters
- Maximum parameter count
- Maximum recursion depth
- Local variable initialization on repeated calls
- Forward declarations
- C-like alternate syntax
- Differences between 32-bit and 64-bit Mystic builds

Examples should be tested with the exact Mystic and MPLC version used by the target BBS.

## References

- [Mystic BBS Wiki: Mystic Programming Language](https://wiki.mysticbbs.com/doku.php?id=mpl)
- [Mystic BBS Wiki: Mystic 1.07 Changes](https://wiki.mysticbbs.com/doku.php?id=whats_new_107)
- [Mystic BBS Wiki: Mystic 1.10 Changes](https://wiki.mysticbbs.com/doku.php?id=whats_new_110)
- [Mystic BBS Wiki: Mystic 1.12 Changes](https://wiki.mysticbbs.com/doku.php?id=whats_new_112)
- Mystic Programming Language documentation distributed with Mystic BBS