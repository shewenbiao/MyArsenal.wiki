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
1.We use four (4) space indents for blocks and never tabs. When in doubt, be consistent with the surrounding code. For example, this is correct:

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
and this is not correct:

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

**Note:** Above not correct style is correct and recommended in Google java code style. But in Android, we strongly recommend the style like above correct example.

### Line-wrapping
**Terminology Note:** When code that might otherwise legally occupy a single line is divided into multiple lines, this activity is called line-wrapping.

**Note:** While the typical reason for line-wrapping is to avoid overflowing the column limit, even code that would in fact fit within the column limit may be line-wrapped at the author's discretion.

We use eight (8) space indents for line wraps, including function calls and assignments. For example, this is correct:

```java
Instrument i =
        someLongExpression(that, wouldNotFit, on, one, line);
```

and this is not correct:

```java
Instrument i =
    someLongExpression(that, wouldNotFit, on, one, line);
```

**Note:** Above not correct style is correct and recommended in Google java code style. But in Android, we strongly recommend the style like above correct example.

***

## Limit Line Length
Each line of text in your code should be at most 100 characters long. While much discussion has surrounded this rule, the decision remains that 100 characters is the maximum with the following exceptions:

* If a comment line contains an example command or a literal URL longer than 100 characters, that line may be longer than 100 characters for ease of cut and paste.
* Import lines can go over the limit because humans rarely see them (this also simplifies tool writing).


***

## Statement
* One statement per line.
* Each statement is followed by a line break.


***

#Reference
https://source.android.com/source/code-style.html
https://google.github.io/styleguide/javaguide.html#s5.2.2-class-names
https://github.com/ribot/android-guidelines/blob/master/project_and_code_guidelines.md
https://github.com/ribot/android-guidelines/blob/master/architecture_guidelines/android_architecture.md
https://github.com/futurice/android-best-practices

Java doc:
http://www.oracle.com/technetwork/java/codeconventions-150003.pdf