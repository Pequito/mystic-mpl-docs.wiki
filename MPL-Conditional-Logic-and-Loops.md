Conditional statements allow an MPL program to choose which code to execute. Loops allow a program to repeat code while a condition remains true, until a condition becomes true, or for a defined range of values.

This page covers:

- Boolean expressions
- Comparison and logical operators
- `If`, `Else If`, and `Else`
- `Case` statements
- `For`, `While`, and `Repeat` loops
- `Break` and `Continue`
- Nested conditions and loops
- Common control-flow mistakes

> [!NOTE]
> Modern MPL follows Pascal-style control-flow syntax. Older source may use obsolete keywords such as `EndIf`, `FEnd`, `WEnd`, or the single keyword `ElseIf`. These forms were replaced when MPL syntax was standardized for Mystic 1.10.

## Related Pages

- [[MPL Syntax]]
- [[MPL Variables]]
- [[MPL Procedures]]
- [[MPL Functions]]

## Boolean Expressions

A Boolean expression evaluates to either `True` or `False`.

```pascal
UserLevel >= 20
Attempts = 0
UserName <> ''
IsActive
Not IsDeleted
```

Conditional statements and loops use Boolean expressions to decide whether their controlled code should run.

```pascal
If UserLevel >= 20 Then
  WriteLn('Access granted');
```

## Boolean Values

MPL supports the Boolean values:

```pascal
True
False
```

A Boolean variable can be used directly:

```pascal
Var IsReady : Boolean = True;

Begin
  If IsReady Then
    WriteLn('Ready');
End;
```

An explicit comparison is normally unnecessary:

```pascal
If IsReady = True Then
```

Prefer:

```pascal
If IsReady Then
```

To test for `False`, use `Not`:

```pascal
If Not IsReady Then
  WriteLn('Not ready');
```

## Comparison Operators

Comparison operators compare two values and produce a Boolean result.

| Operator | Meaning |
|---|---|
| `=` | Equal |
| `<>` | Not equal |
| `<` | Less than |
| `>` | Greater than |
| `<=` | Less than or equal |
| `>=` | Greater than or equal |

Examples:

```pascal
If Count = 0 Then
  WriteLn('Count is zero');

If Count <> 0 Then
  WriteLn('Count is not zero');

If Age >= 18 Then
  WriteLn('Adult');
```

The assignment operator is different:

```pascal
Count := 10;
```

Do not use `=` when assigning a value.

## Logical Operators

Logical operators combine or reverse Boolean expressions.

| Operator | Meaning |
|---|---|
| `And` | Both expressions must be true |
| `Or` | At least one expression must be true |
| `Not` | Reverses a Boolean result |

### `And`

```pascal
If IsActive And HasAccess Then
  WriteLn('The user may continue');
```

### `Or`

```pascal
If Choice = 'Y' Or Choice = 'y' Then
  WriteLn('Yes selected');
```

### `Not`

```pascal
If Not FileExist(FileName) Then
  WriteLn('File not found');
```

## Parentheses in Conditions

Use parentheses to make complex expressions clear and to control evaluation order.

```pascal
If (UserLevel >= 20) And (IsActive Or IsSysop) Then
  WriteLn('Access granted');
```

When a condition becomes difficult to read, place parts of it in Boolean variables or functions.

```pascal
Var
  HasNormalAccess : Boolean;
  HasSysopAccess : Boolean;

Begin
  HasNormalAccess := (UserLevel >= 20) And IsActive;
  HasSysopAccess := IsSysop And Not IsDeleted;

  If HasNormalAccess Or HasSysopAccess Then
    WriteLn('Access granted');
End;
```

## Code Blocks

A conditional statement or loop can control one statement without a `Begin` and `End` block.

```pascal
If IsReady Then
  WriteLn('Ready');
```

Use `Begin` and `End` when more than one statement is controlled.

```pascal
If IsReady Then
Begin
  WriteLn('Ready');
  Attempts := Attempts + 1;
End;
```

The same rule applies to `If`, `Else`, `While`, `For`, and `Case` branches.

## `If` Statement

An `If` statement executes code only when its condition is true.

```pascal
If Count = 0 Then
  WriteLn('No records found');
```

General form:

```pascal
If <BooleanExpression> Then
  <Statement>;
```

Block form:

```pascal
If <BooleanExpression> Then
Begin
  <Statement>;
  <Statement>;
End;
```

## `If` and `Else`

Use `Else` to provide an alternative when the `If` condition is false.

```pascal
If IsOnline Then
  WriteLn('Status: Online')
Else
  WriteLn('Status: Offline');
```

Block form:

```pascal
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
```

The `Else` applies to the nearest unmatched `If`. Use blocks when nested conditions could make that relationship unclear.

## `Else If`

Modern MPL uses two separate keywords:

```pascal
Else If
```

It does not use the older single keyword:

```text
ElseIf
```

Example:

```pascal
If Count = 0 Then
  WriteLn('No items')
Else If Count = 1 Then
  WriteLn('One item')
Else
  WriteLn('Several items');
```

Conditions are evaluated from top to bottom. The first matching branch executes, and the remaining branches are skipped.

Place more specific conditions before broader conditions.

Incorrect order:

```pascal
If Score >= 50 Then
  Grade := 'Pass'
Else If Score >= 90 Then
  Grade := 'Excellent';
```

Correct order:

```pascal
If Score >= 90 Then
  Grade := 'Excellent'
Else If Score >= 50 Then
  Grade := 'Pass'
Else
  Grade := 'Fail';
```

## Nested `If` Statements

An `If` statement can appear inside another `If` statement.

```pascal
If IsActive Then
Begin
  If UserLevel >= 20 Then
    WriteLn('Access granted')
  Else
    WriteLn('Access level too low');
End
Else
Begin
  WriteLn('Account is inactive');
End;
```

Avoid excessive nesting. Combine related conditions or move them into a Boolean function when that improves readability.

## Guard Conditions

A guard condition exits a procedure or function early when processing should not continue.

```pascal
Procedure DisplayUser(Name String);
Begin
  If Name = '' Then
    Exit;

  WriteLn('User: ' + Name);
End;
```

This is often clearer than wrapping the entire procedure in an additional block.

## `Case` Statement

A `Case` statement compares one expression against several possible values.

```pascal
Case Choice Of
  'A':
    WriteLn('Add selected');

  'D':
    WriteLn('Delete selected');

  'Q':
    WriteLn('Quit selected');
Else
  WriteLn('Unknown choice');
End;
```

General form:

```pascal
Case <Expression> Of
  <Value>:
    <Statement>;

  <Value>:
  Begin
    <Statement>;
    <Statement>;
  End;
Else
  <DefaultStatement>;
End;
```

The `Else` branch is optional and handles values that do not match another branch.

## Multiple Values in One `Case` Branch

Several values can share one branch.

```pascal
Case MenuChoice Of
  1:
    WriteLn('First option');

  2, 3, 4:
    WriteLn('Middle option');

  5:
    WriteLn('Last option');
Else
  WriteLn('Invalid option');
End;
```

## Character `Case`

```pascal
Case Choice Of
  'Y', 'y':
    WriteLn('Yes');

  'N', 'n':
    WriteLn('No');
Else
  WriteLn('Please enter Y or N');
End;
```

## String `Case`

Modern MPL expands Pascal-style `Case` handling to additional types, including strings.

```pascal
Var Command : String = 'LIST';

Begin
  Case Command Of
    'LIST':
      WriteLn('Listing records');

    'ADD':
      WriteLn('Adding a record');

    'DELETE':
      WriteLn('Deleting a record');
  Else
    WriteLn('Unknown command');
  End;
End;
```

String `Case` behavior, including case sensitivity, should be tested with the exact MPLC version used by the BBS.

## Blocks Inside `Case`

Use `Begin` and `End` when a branch contains several statements.

```pascal
Case Choice Of
  'A':
  Begin
    WriteLn('Adding record');
    AddRecord;
    WriteLn('Record added');
  End;

  'D':
  Begin
    WriteLn('Deleting record');
    DeleteRecord;
    WriteLn('Record deleted');
  End;
Else
  WriteLn('Unknown choice');
End;
```

## `Case` Compared with `If`

Use `Case` when one value is compared against several exact alternatives.

```pascal
Case Choice Of
  'A': AddRecord;
  'D': DeleteRecord;
  'Q': Exit;
End;
```

Use `If` when conditions involve ranges, several variables, or logical operators.

```pascal
If (Age >= 18) And HasPermission Then
  AllowAccess;
```

## Loops

A loop repeats one or more statements.

MPL provides:

| Loop | Best use |
|---|---|
| `For` | Repeat across a known numeric range |
| `While` | Repeat while a condition is true |
| `Repeat` / `Until` | Run at least once, then stop when a condition is true |

Modern MPL also supports `Break` and `Continue` in `For`, `While`, and `Repeat` loops.

## `For` Loop

A `For` loop repeats code while changing a control variable through a defined range.

Upward form:

```pascal
For <Variable> := <StartValue> To <EndValue> Do
  <Statement>;
```

Downward form:

```pascal
For <Variable> := <StartValue> DownTo <EndValue> Do
  <Statement>;
```

### Counting Up with `To`

```pascal
Var Counter : Byte;

Begin
  For Counter := 1 To 5 Do
    WriteLn(Int2Str(Counter));
End;
```

The ending value is included.

### Counting Down with `DownTo`

```pascal
Var Counter : Byte;

Begin
  For Counter := 5 DownTo 1 Do
    WriteLn(Int2Str(Counter));
End;
```

### Multiple Statements

```pascal
Var Counter : Byte;

Begin
  For Counter := 1 To 5 Do
  Begin
    Write('Item ');
    WriteLn(Int2Str(Counter));
  End;
End;
```

## Processing an Array with `For`

```pascal
Var
  Scores : Array[1..5] of Integer;
  Index : Byte;

Begin
  Scores[1] := 90;
  Scores[2] := 85;
  Scores[3] := 100;
  Scores[4] := 75;
  Scores[5] := 95;

  For Index := 1 To 5 Do
    WriteLn('Score: ' + Int2Str(Scores[Index]));
End;
```

The loop range must stay within the array's declared bounds.

## Loop Control Variable

Avoid changing a `For` loop's control variable inside its body.

Risky:

```pascal
For Counter := 1 To 10 Do
Begin
  Counter := Counter + 2;
  WriteLn(Int2Str(Counter));
End;
```

Let the loop manage the control variable. Use `Continue`, `Break`, or a separate variable when different behavior is needed.

The value of the control variable after the loop finishes may be compiler-dependent. Do not rely on it unless tested.

## `While` Loop

A `While` loop checks its condition before every iteration.

```pascal
While <BooleanExpression> Do
  <Statement>;
```

Block form:

```pascal
While <BooleanExpression> Do
Begin
  <Statement>;
  <Statement>;
End;
```

Example:

```pascal
Var Counter : Byte = 1;

Begin
  While Counter <= 5 Do
  Begin
    WriteLn(Int2Str(Counter));
    Counter := Counter + 1;
  End;
End;
```

A `While` loop may run zero times when its condition is initially false.

## Updating the `While` Condition

A `While` loop must normally change something that affects its condition.

Incorrect:

```pascal
Var Counter : Byte = 1;

Begin
  While Counter <= 5 Do
    WriteLn(Int2Str(Counter));
End;
```

Correct:

```pascal
While Counter <= 5 Do
Begin
  WriteLn(Int2Str(Counter));
  Counter := Counter + 1;
End;
```

## Sentinel-Controlled `While` Loop

A sentinel is a special value that ends processing.

```pascal
Var Choice : Char;

Begin
  Choice := ReadKey;

  While Choice <> 'Q' Do
  Begin
    WriteLn('You selected: ' + Choice);
    Choice := ReadKey;
  End;
End;
```

The input must be updated inside the loop.

## Function-Controlled `While` Loop

A Boolean-returning function can control a loop.

```pascal
Var BaseNumber : LongInt = 1;

Begin
  While GetMBase(BaseNumber) Do
  Begin
    WriteLn(MBaseName);
    BaseNumber := BaseNumber + 1;
  End;
End;
```

Some Mystic functions both return a Boolean value and change loaded runtime data. Confirm each function's side effects and required `Uses` section before using it as a loop condition.

## `Repeat` and `Until`

A `Repeat` loop checks its condition after the loop body.

```pascal
Repeat
  <Statement>;
  <Statement>;
Until <BooleanExpression>;
```

Example:

```pascal
Var Counter : Byte = 1;

Begin
  Repeat
    WriteLn(Int2Str(Counter));
    Counter := Counter + 1;
  Until Counter > 5;
End;
```

A `Repeat` loop always executes at least once.

## `Until` Means Stop When True

The condition after `Until` describes when the loop should stop.

```pascal
Repeat
  Choice := ReadKey;
Until Choice = 'Q';
```

The loop continues while `Choice <> 'Q'` and stops when `Choice = 'Q'`.

## Input Validation with `Repeat`

`Repeat` is useful when the program must ask at least once.

```pascal
Var Choice : Char;

Begin
  Repeat
    Write('Select Y or N: ');
    Choice := ReadKey;
    WriteLn('');
  Until (Choice = 'Y') Or
        (Choice = 'y') Or
        (Choice = 'N') Or
        (Choice = 'n');
End;
```

## `Break`

`Break` exits the nearest active loop immediately.

```pascal
Var Counter : Byte;

Begin
  For Counter := 1 To 10 Do
  Begin
    If Counter = 5 Then
      Break;

    WriteLn(Int2Str(Counter));
  End;
End;
```

Use `Break` when a loop has found its result or cannot continue safely.

```pascal
Var
  Index : Byte;
  Found : Boolean = False;

Begin
  For Index := 1 To 10 Do
  Begin
    If Values[Index] = SearchValue Then
    Begin
      Found := True;
      Break;
    End;
  End;
End;
```

## `Continue`

`Continue` skips the remainder of the current iteration and starts the next iteration.

```pascal
Var Counter : Byte;

Begin
  For Counter := 1 To 10 Do
  Begin
    If Counter % 2 = 0 Then
      Continue;

    WriteLn(Int2Str(Counter));
  End;
End;
```

This prints only odd values.

> [!NOTE]
> The exact behavior of `Continue` in a `Repeat` loop should be tested with the target MPLC release. It should transfer control toward the loop's `Until` condition, but compiler-specific verification is recommended.

## Nested Loops

A loop can contain another loop.

```pascal
Var
  Row : Byte;
  Column : Byte;

Begin
  For Row := 1 To 3 Do
  Begin
    For Column := 1 To 5 Do
      Write('*');

    WriteLn('');
  End;
End;
```

In nested loops, `Break` and `Continue` affect only the nearest active loop.

```pascal
For Row := 1 To 10 Do
Begin
  For Column := 1 To 10 Do
  Begin
    If Grid[Column, Row] = 'X' Then
      Break;
  End;
End;
```

The `Break` exits the `Column` loop. The `Row` loop continues.

## Choosing the Correct Loop

Use a `For` loop when the number of iterations is known:

```pascal
For Index := 1 To TotalItems Do
  DisplayItem(Index);
```

Use a `While` loop when the condition should be checked before each iteration:

```pascal
While Not Done Do
  ProcessNextItem;
```

Use a `Repeat` loop when the body must run at least once:

```pascal
Repeat
  Choice := ReadKey;
Until Choice = 'Q';
```

| Requirement | Recommended loop |
|---|---|
| Count from one value to another | `For` |
| Process every array element | `For` |
| Continue while a condition is true | `While` |
| Processing may run zero times | `While` |
| Prompt at least once | `Repeat` |
| Stop when a condition becomes true | `Repeat` / `Until` |

## Infinite Loops

An infinite loop never reaches a terminating condition.

Intentional loop with an exit:

```pascal
While True Do
Begin
  Choice := ReadKey;

  If Choice = 'Q' Then
    Break;

  ProcessChoice(Choice);
End;
```

Accidental infinite loop:

```pascal
Var Counter : Byte = 1;

Begin
  While Counter <= 10 Do
    WriteLn(Int2Str(Counter));
End;
```

The counter is never updated.

When debugging a loop, verify:

1. The initial condition
2. The condition checked each iteration
3. Every variable used by the condition
4. Where those variables change
5. Whether `Continue` skips the update
6. Whether an early branch prevents termination

## `Continue` Causing an Infinite Loop

A `Continue` can skip the statement that updates a `While` loop condition.

Incorrect:

```pascal
Var Counter : Byte = 0;

Begin
  While Counter < 10 Do
  Begin
    If Counter = 5 Then
      Continue;

    Counter := Counter + 1;
  End;
End;
```

Correct:

```pascal
While Counter < 10 Do
Begin
  Counter := Counter + 1;

  If Counter = 5 Then
    Continue;

  WriteLn(Int2Str(Counter));
End;
```

## Off-by-One Errors

An off-by-one error processes one item too many or one item too few.

For an array declared as:

```pascal
Var Values : Array[1..10] of Integer;
```

Correct:

```pascal
For Index := 1 To 10 Do
  Values[Index] := 0;
```

Incorrect:

```pascal
For Index := 0 To 10 Do
  Values[Index] := 0;
```

Index `0` is outside the declared range.

## Complete Example

```pascal
Var
  Choice : Char;
  Counter : Byte;
  Total : LongInt = 0;
  IsRunning : Boolean = True;

Procedure DisplayMenu;
Begin
  WriteLn('');
  WriteLn('[1] Count upward');
  WriteLn('[2] Count downward');
  WriteLn('[3] Sum odd values');
  WriteLn('[Q] Quit');
  Write('Choice: ');
End;

Procedure CountUp;
Begin
  For Counter := 1 To 5 Do
    WriteLn(Int2Str(Counter));
End;

Procedure CountDown;
Begin
  For Counter := 5 DownTo 1 Do
    WriteLn(Int2Str(Counter));
End;

Procedure SumOddValues;
Begin
  Total := 0;

  For Counter := 1 To 10 Do
  Begin
    If Counter % 2 = 0 Then
      Continue;

    Total := Total + Counter;
  End;

  WriteLn('Odd-value total: ' + Int2Str(Total));
End;

Begin
  While IsRunning Do
  Begin
    DisplayMenu;
    Choice := ReadKey;
    WriteLn('');

    Case Choice Of
      '1': CountUp;
      '2': CountDown;
      '3': SumOddValues;
      'Q', 'q': IsRunning := False;
    Else
      WriteLn('Invalid choice');
    End;
  End;

  WriteLn('Goodbye');
End;
```

This example demonstrates:

- A `While` loop
- A `Case` statement
- `For` loops
- `To` and `DownTo`
- `If`
- The modulus operator
- `Continue`
- Boolean loop state
- Procedure calls from control-flow branches

## Common Conditional Mistakes

### Using `:=` in a Comparison

Incorrect:

```pascal
If Count := 10 Then
```

Correct:

```pascal
If Count = 10 Then
```

### Forgetting `Then`

Incorrect:

```pascal
If Count = 10
  WriteLn('Ten');
```

Correct:

```pascal
If Count = 10 Then
  WriteLn('Ten');
```

### Using the Obsolete `ElseIf` Keyword

Old form:

```pascal
ElseIf Count = 2
```

Modern form:

```pascal
Else If Count = 2 Then
```

### Forgetting a Block

Incorrect:

```pascal
If IsReady Then
  WriteLn('Ready');
  Count := Count + 1;
```

Only the first statement is controlled by the `If`.

Correct:

```pascal
If IsReady Then
Begin
  WriteLn('Ready');
  Count := Count + 1;
End;
```

### Reversing `And` and `Or`

Incorrect for a choice that may be uppercase or lowercase:

```pascal
If (Choice = 'Y') And (Choice = 'y') Then
```

Correct:

```pascal
If (Choice = 'Y') Or (Choice = 'y') Then
```

## Common Loop Mistakes

### Forgetting `Do`

Incorrect:

```pascal
While Count < 10
  Count := Count + 1;
```

Correct:

```pascal
While Count < 10 Do
  Count := Count + 1;
```

The same applies to `For`.

### Using Obsolete Loop Terminators

Older MPL may use:

```text
FEnd
WEnd
```

Modern MPL uses `End` for blocked `For` and `While` loops.

### Reversing an `Until` Condition

Potentially incorrect:

```pascal
Repeat
  Choice := ReadKey;
Until Choice <> 'Q';
```

This stops after any key except `Q`.

To stop when `Q` is pressed:

```pascal
Repeat
  Choice := ReadKey;
Until Choice = 'Q';
```

### Changing the `For` Control Variable

Avoid:

```pascal
For Index := 1 To 10 Do
  Index := Index + 1;
```

Let the `For` loop update its control variable.

### Breaking Only the Inner Loop

```pascal
For Row := 1 To 10 Do
Begin
  For Column := 1 To 10 Do
  Begin
    If Found Then
      Break;
  End;
End;
```

The outer loop still continues.

Use a function, flag, or another clear design when all nested processing must stop.

## Testing Recommendations

Create a small compiler test covering:

```text
If with one statement
If with a Begin/End block
If and Else
Else If chain
Nested If
Numeric Case
Character Case
String Case
Case with several matching values
Case Else branch
For with To
For with DownTo
While
Repeat/Until
Break in For
Break in While
Break in Repeat
Continue in For
Continue in While
Continue in Repeat
Nested loops
Break inside nested loops
Boolean operators with parentheses
Array bounds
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

- Boolean expressions
- Comparison and logical operators
- Parentheses
- Code blocks
- `If`, `Else`, and `Else If`
- Nested conditions
- Guard conditions
- Numeric, character, and string `Case`
- `For`, `To`, and `DownTo`
- `While`
- `Repeat` and `Until`
- `Break` and `Continue`
- Nested loops
- Infinite loops
- Off-by-one errors
- Common compiler and logic mistakes

Additional compiler testing is still needed for:

- Exact Boolean operator precedence
- Short-circuit behavior of `And` and `Or`
- String `Case` case sensitivity
- Range syntax inside `Case`
- Empty `Case` branches
- `Break` behavior in every loop type
- `Continue` behavior in `Repeat`
- Final value of a `For` control variable
- Changing a `For` control variable
- Loop variable type restrictions
- Interaction between `Break`, `Continue`, and nested blocks
- C-like alternate syntax
- Differences between 32-bit and 64-bit Mystic builds

Examples should be tested with the exact Mystic and MPLC version used by the target BBS.

## References

- [Mystic BBS Wiki: Mystic Programming Language](https://wiki.mysticbbs.com/doku.php?id=mpl)
- [Mystic BBS Wiki: Mystic 1.10 Changes](https://wiki.mysticbbs.com/doku.php?id=whats_new_110)
- [Mystic BBS Source and Release Notes](https://github.com/fidosoft/mysticbbs)