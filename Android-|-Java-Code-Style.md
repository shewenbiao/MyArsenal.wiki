This is an ongoing documents, which we will continue to add contents.

1. [Naming](#naming)
2. [Formatting](#formatting)
3. [Reference](#reference)


# Naming

License or copyright information, if present
Package statement
Import statements
Exactly one top-level class

License or copyright information, if present
Package statement
Import statements
Exactly one top-level class

License or copyright information, if present
Package statement
Import statements
Exactly one top-level class

License or copyright information, if present
Package statement
Import statements
Exactly one top-level class

License or copyright information, if present
Package statement
Import statements
Exactly one top-level class

License or copyright information, if present
Package statement
Import statements
Exactly one top-level class


# Formatting

## Use TODO Comments
Use TODO comments for code that is temporary, a short-term solution, or good-enough but not perfect. TODOs should include the string TODO in all caps, followed by a colon:

 > // TODO: Remove this code after the UrlTable2 has been checked in.

and

 > // TODO: Change this to use a flag instead of a constant.

If your TODO is of the form "At a future date do something" make sure that you either include a very specific date ("Fix by November 2005") or a very specific event ("Remove this code after all production mixers understand protocol V7.").

***

## Use Spaces for Indentation

### Blocks
1.We use four (4) space indents for blocks and never tabs. When in doubt, be consistent with the surrounding code. For example, this(Android recommend) is correct:

```java
class MyClass {
    int func() {
        if (something) {
            // ...
        } else if (somethingElse) {
            // ...
        } else {
            // ...
        }
    }
}
```
and this(Google java code style recommend) is not correct:

```java
class MyClass {
  int func() {
    if (something) {
      // ...
    } else if (somethingElse) {
      // ...
    } else {
      // ...
    }
  }
}
```

### Line-wrapping
**Terminology Note:** When code that might otherwise legally occupy a single line is divided into multiple lines, this activity is called line-wrapping.

**Note:** While the typical reason for line-wrapping is to avoid overflowing the column limit, even code that would in fact fit within the column limit may be line-wrapped at the author's discretion.

We use eight (8) space indents for line wraps, including function calls and assignments. For example, this(Android recommend) is correct:

```java
Instrument i =
        someLongExpression(that, wouldNotFit, on, one, line);
```

and this(Google java code style recommend) is not correct:

```java
Instrument i =
    someLongExpression(that, wouldNotFit, on, one, line);
```

***

## Limit Line Length
Each line of text in your code should be at most 100 characters long. While much discussion has surrounded this rule, the decision remains that 100 characters is the maximum with the following exceptions:

* If a comment line contains an example command or a literal URL longer than 100 characters, that line may be longer than 100 characters for ease of cut and paste.
* Import lines can go over the limit because humans rarely see them (this also simplifies tool writing).


***

## Statement
* One statement per line.
* Each statement is followed by a line break.

### Variable declarations
1.One variable per declaration

Every variable declaration (field or local) declares only one variable: declarations such as int a, b; are not used.

2.Declared when needed

Local variables are not habitually declared at the start of their containing block or block-like construct. Instead, local variables are declared close to the point they are first used (within reason), to minimize their scope. Local variable declarations typically have initializers, or are initialized immediately after declaration.

### Switch statements
1.Indentation

As with any other block, the contents of a switch block are indented +4.

After a switch label, there is a line break, and the indentation level is increased +4, exactly as if a block were being opened. The following switch label returns to the previous indentation level, as if a block had been closed.

2.Fall-through: commented

Within a switch block, each statement group either terminates abruptly (with a break, continue, return or thrown exception), or is marked with a comment to indicate that execution will or might continue into the next statement group. Any comment that communicates the idea of fall-through is sufficient (typically // fall through). This special comment is not required in the last statement group of the switch block. Example:
```java
switch (input) {
    case 1:
    case 2:
        prepareOneOrTwo();
        // fall through
    case 3:
        handleOneTwoOrThree();
        break;
    default:
        handleLargeNumber(input);
}
```
Notice that no comment is needed after case 1:, only at the end of the statement group.

3.The default case is present

Each switch statement includes a default statement group, even if it contains no code.

### Arrays

1.Array initializers: can be "block-like"

Any array initializer may optionally be formatted as if it were a "block-like construct." For example, the following are all valid (not an exhaustive list):

```java
new int[] {           new int[] {
    0, 1, 2, 3            0,
}                         1,
                          2,
new int[] {               3,
    0, 1,             }
    2, 3
}                     new int[]
                              {0, 1, 2, 3}
```

2.No C-style array declarations

The square brackets form a part of the type, not the variable: String[] args, not String args[].


***

#Reference
https://source.android.com/source/code-style.html
https://google.github.io/styleguide/javaguide.html#s5.2.2-class-names
https://github.com/ribot/android-guidelines/blob/master/project_and_code_guidelines.md
https://github.com/ribot/android-guidelines/blob/master/architecture_guidelines/android_architecture.md
https://github.com/futurice/android-best-practices

Java doc:
http://www.oracle.com/technetwork/java/codeconventions-150003.pdf