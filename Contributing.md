Changes to o.js must be minimal and deliberate.  Currently the focus is contradictory - add helpful features, increase browser/platform support, and reduce the minified size.

If you've found a bug and have the tuits to fix it, then please do.  If you've got an idea for something new and shiny then a good way to start is to first open a ticket and start a discussion.

The typical way to contribute changes to o.js is by forking the GitHub repository and sending me (Aran Deltac) a pull request in GitHub.  I'll review the pull request and ask for any changes that I think are necessary and then accept it if all is well.  Please follow these guidelines when making changes:

- Always account for your changes in the tests, by adjusting existing tests and/or adding new tests.
- Update CHANGES.txt to account for what you changed.
- Use the same coding style as the rest of the code base.
- Run `grunt` which will lint your changes, run all tests, and integrate your changes with the combined o.js and uglified o.min.js.