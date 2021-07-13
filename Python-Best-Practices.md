
***

# Python Best Practices Guide

***

* [Style](https://github.com/arorapankaj/python-tutorials/wiki/_new#style)
  * Code Lay-out
    * Indentation
    * Tabs or Spaces?
    * Maximum Line Length
    * Should a Line Break Before or After a Binary Operator?
    * Blank Lines
    * Source File Encoding
    * Imports
    * Module Level Dunder Names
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

One of Guido’s key insights is that code is read much more often than it is written. The guidelines provided here are intended to improve the readability of code and make it consistent across the wide spectrum of Python code. As [PEP 20](https://www.python.org/dev/peps/pep-0020/) says, "Readability counts".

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
> TODO: Add Code Example here

The 4-space rule is optional for continuation lines. TODO: Add code example here as well.

#### Tabs or Spaces?
Using spaces are the preferred indentation method. However, Tabs should be used to remain consistent with the code that is already indented with tabs.
Spaces are the preferred indentation method. Starting Python 3, mixed use of tabs and spaces for indentation are not allowed and will result in IndentationError if used.

#### Maximum Line Length
Limit all lines to a maximum of 79 characters.
