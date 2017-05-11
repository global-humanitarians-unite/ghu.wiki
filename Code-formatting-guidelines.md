Here are my recommendations for code formatting in this project. They're arbitrary, but I think it's important we stay consistent.

# General

 1. Use four spaces per tab, not tab characters
 2. Use `\n` newlines, not `\r\n`
 3. End files with a newline (some editors such as Sublime don't do this by default, strangely)
 4. Unless it makes the code worse, wrap lines at 79 columns

`git diff` should warn you about \#2 and \#3 with bright red. 

# Python

 1. Follow [PEP-8][1]
 2. Prefer single quotes `'`, using `"` only for strings themselves containing `'`s

[1]: https://www.python.org/dev/peps/pep-0008/