
***

# Python Best Practices Guide

***

* [Style](https://github.com/arorapankaj/python-tutorials/wiki/Python-Best-Practices#style)
  * [Code Lay-out](https://github.com/arorapankaj/python-tutorials/wiki/Python-Best-Practices#code-lay-out)
    * [Indentation](https://github.com/arorapankaj/python-tutorials/wiki/Python-Best-Practices#indentation)
    * [Tabs or Spaces?](https://github.com/arorapankaj/python-tutorials/wiki/Python-Best-Practices#tabs-or-spaces)
    * [Maximum Line Length](https://github.com/arorapankaj/python-tutorials/wiki/Python-Best-Practices#maximum-line-length)
    * [Should a Line Break Before or After a Binary Operator?](https://github.com/arorapankaj/python-tutorials/wiki/Python-Best-Practices#should-a-line-break-before-or-after-a-binary-operator)
    * [Blank Lines](https://github.com/arorapankaj/python-tutorials/wiki/Python-Best-Practices#blank-lines)
    * [Source File Encoding](https://github.com/arorapankaj/python-tutorials/wiki/Python-Best-Practices#source-file-encoding)
    * [Imports](https://github.com/arorapankaj/python-tutorials/wiki/Python-Best-Practices#imports)
    * [Module Level Dunder Names](https://github.com/arorapankaj/python-tutorials/wiki/Python-Best-Practices#module-level-dunder-names)
  * String Quotes
  * When to Use Trailing Commas
  * Comments
    * Block Comments
    * Inline Comments
    * Documentation Strings
  * Programming Recommendations
    * Function Annotations
    * Variable Annotations

***

## Style
Style best practices is inspired by the Python Official Style Guide i.e [PEP 8](http://www.python.org/dev/peps/pep-0008/). Many projects have their own coding style guidelines. In the event of any conflicts, such project-specific guides take precedence for that project.

The guidelines provided here are intended to improve the readability of code and make it consistent across the wide spectrum of Python code. As [PEP 20](https://www.python.org/dev/peps/pep-0020/) says, "Readability counts".

A style guide is about consistency. Consistency with this style guide is important. Consistency within a project is more important. Consistency within one module or function is the most important.

However, know when to be inconsistent—sometimes style guide recommendations just aren't applicable. When in doubt, use your best judgment. Look at other examples and decide what looks best. And don’t hesitate to ask!

In particular: do not break backwards compatibility just to comply with this PEP!

Some good reasons to ignore a particular guideline:
* When applying the guideline would make the code less readable, even for someone who is used to reading code that follows this PEP.
* To be consistent with surrounding code that also breaks it (maybe for historic reasons) – although this is also an opportunity to clean up someone else’s mess.
* Because the code in question predates the introduction of the guideline and there is no other reason to be modifying that code.
* When the code needs to remain compatible with older versions of Python that don’t support the feature recommended by the style guide.

### Code lay-out
#### Indentation
Use 4 spaces per indentation level.

Continuation lines should align wrapped elements either vertically using Python’s implicit line joining inside parentheses, brackets and braces, or using a hanging indent 3. When using a hanging indent the following should be considered; there should be no arguments on the first line and further indentation should be used to clearly distinguish itself as a continuation line.

Yes:

> `# Aligned with opening delimiter.`\
> `foo = long_function_name(var_one, var_two,`\
>  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`var_three, var_four)`
>
> `# More indentation included to distinguish this from the rest.`\
> `def long_function_name(`\
>         `var_one, var_two, var_three,`\
>         `var_four):`\
>     `print(var_one)`
>
> `# Hanging indents should add a level.`\
> `foo = long_function_name(`\
>     `var_one, var_two,`\
>     `var_three, var_four)`

No:

> `# Arguments on first line forbidden when not using vertical alignment.`\
> `foo = long_function_name(var_one, var_two,`\
>     `var_three, var_four)`
>
> `# Further indentation required as indentation is not distinguishable.`\
> `def long_function_name(`\
>     `var_one, var_two, var_three,`\
>     `var_four):`\
>     `print(var_one)`

The 4-space rule is optional for continuation lines.

Optional:

> `# Hanging indents *may* be indented to other than 4 spaces.`\
> `foo = long_function_name(`\
>   `var_one, var_two,`\
>   `var_three, var_four)`

#### Tabs or Spaces?
Using spaces are the preferred indentation method. However, Tabs should be used to remain consistent with the code that is already indented with tabs.

Spaces are the preferred indentation method. Starting Python 3, mixed use of tabs and spaces for indentation are not allowed and will result in IndentationError if used.

Python 2 code indented with a mixture of tabs and spaces should be converted to using spaces exclusively.

When invoking the Python 2 command line interpreter with the -t option, it issues warnings about code that illegally mixes tabs and spaces. When using -tt these warnings become errors. These options are highly recommended!

#### Maximum Line Length
Limit all lines to a maximum of 79 characters.

For flowing long blocks of text with fewer structural restrictions (docstrings or comments), the line length should be limited to 72 characters.

Some teams strongly prefer a longer line length. For code maintained exclusively or primarily by a team that can reach agreement on this issue, it is okay to increase the nominal line length from 80 to 100 characters (effectively increasing the maximum length to 99 characters), provided that comments and docstrings are still wrapped at 72 characters.

The Python standard library is conservative and requires limiting lines to 79 characters (and docstrings/comments to 72).

The preferred way of wrapping long lines is by using Python’s implied line continuation inside parentheses, brackets and braces. Long lines can be broken over multiple lines by wrapping expressions in parentheses. These should be used in preference to using a backslash for line continuation.

Backslashes may still be appropriate at times. For example, long, multiple with-statements cannot use implicit continuation, so backslashes are acceptable:

> `with open('/path/to/some/file/you/want/to/read') as file_1, \`\
>      `open('/path/to/some/file/being/written', 'w') as file_2:`\
>     `file_2.write(file_1.read())`

#### Should a line break before or after a binary operator?

For decades the recommended style was to break after binary operators. But this can hurt readability in two ways: the operators tend to get scattered across different columns on the screen, and each operator is moved away from its operand and onto the previous line. Here, the eye has to do extra work to tell which items are added and which are subtracted:

> `# No: operators sit far away from their operands`\
> `income = (gross_wages +`\
>           `taxable_interest +`\
>           `(dividends - qualified_dividends) -`\
>           `ira_deduction -`\
>           `student_loan_interest)`

To solve this readability problem, mathematicians and their publishers follow the opposite convention. Following the tradition from mathematics usually results in more readable code:

> `# Yes: easy to match operators with operands`\
> `income = (gross_wages`\
>           `+ taxable_interest`\
>           `+ (dividends - qualified_dividends)`\
>           `- ira_deduction`\
>           `- student_loan_interest)`

### Blank Lines

Surround top-level function and class definitions with two blank lines.

Method definitions inside a class are surrounded by a single blank line.

Extra blank lines may be used (sparingly) to separate groups of related functions. Blank lines may be omitted between a bunch of related one-liners (e.g. a set of dummy implementations).

Use blank lines in functions, sparingly, to indicate logical sections.

### Source File Encoding

Code in the core Python distribution should always use UTF-8 (or ASCII in Python 2).

Files using ASCII (in Python 2) or UTF-8 (in Python 3) should not have an encoding declaration.

### Imports

Imports should usually be on separate lines, e.g.:

Yes:
> `import os`\
> `import sys`

No:
> `import os, sys`

It’s okay to say this though:
> `from subprocess import Popen, PIPE`

Imports are always put at the top of the file, just after any module comments and docstrings, and before module globals and constants.

Imports should be grouped in the following order:
* standard library imports
* related third party imports
* local application/library specific imports

You should put a blank line between each group of imports.

Absolute imports are recommended, as they are usually more readable and tend to be better behaved (or at least give better error messages) if the import system is incorrectly configured (such as when a directory inside a package ends up on sys.path):

> `import mypkg.sibling`\
> `from mypkg import sibling`\
> `from mypkg.sibling import example`

However, explicit relative imports are an acceptable alternative to absolute imports, especially when dealing with complex package layouts where using absolute imports would be unnecessarily verbose:

> `from . import sibling`\
> `from .sibling import example`

Wildcard imports should be avoided, as they make it unclear which names are present in the namespace, confusing both readers and many automated tools. 

> `from <module> import *`

### Module level dunder names

Module level "dunders" (i.e. names with two leading and two trailing underscores) such as __all__, __author__, __version__, etc. should be placed after the module docstring but before any import statements.

> `"""This is the example module.`
>
> `This module does stuff.`\
> `"""`
>
> `from __future__ import barry_as_FLUFL`
>
> `__all__ = ['a', 'b', 'c']`\
> `__version__ = '0.1'`\
> `__author__ = 'Cardinal Biggles'`
>
> `import os`\
> `import sys`

## String Quotes

## When to Use Trailing Commas

## Comments

### Block Comments

### Inline Comments

### Documentation Strings

## Programming Recommendations

### Function Annotations

### Variable Annotations

