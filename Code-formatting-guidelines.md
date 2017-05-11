Here are my recommendations for code formatting in this project. They're arbitrary, but I think it's important we stay consistent.

# General

 * Use four spaces per tab, not tab characters
 * Use `\n` newlines, not `\r\n`
 * End files with a newline (some editors such as Sublime don't do this by default, strangely)
 * Unless it makes the code worse, wrap lines at 79 columns

# Python

 * Follow [PEP-8][1]
 * Prefer single quotes `'`, using `"` only for strings themselves containing `'`s

[1]: https://www.python.org/dev/peps/pep-0008/