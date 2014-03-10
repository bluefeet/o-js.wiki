<img src="http://o-js.com/icon-180x180.png" width="90" height="90">

- [o.Class](wiki/o.Class)
- [o.Trait](wiki/o.Trait)
- [o.Attribute](wiki/o.Attribute)
- [o.Type](wiki/o.Type)
- [Types](wiki/Types)
- [Plumbing](wiki/Plumbing)
- [Best Practices](wiki/Best-Practices)
- [Media](wiki/Media)

[The o-js.com Site](http://o-js.com)

# Custom Builds


# Contributing

Changes to o.js must be minimal and deliberate.  Currently the focus is contradictory - add helpful features, increase browser/platform support, and reduce the minified size.

If you've found a bug and have the tuits to fix it, then please do.  If you've got an idea for something new and shiny then a good way to start is to first open a ticket and start a discussion.

The typical way to contribute changes to o.js is by forking the GitHub repository and sending me (Aran Deltac) a pull request in GitHub.  I'll review the pull request and ask for any changes that I think are necessary and then accept it if all is well.  Please follow these guidelines when making changes:

- Always account for your changes in the tests, by adjusting existing tests and/or adding new tests.
- Update CHANGES.txt to account for what you changed.
- Use the same coding style as the rest of the code base.
- Run `grunt` which will lint your changes, run all tests, and integrate your changes with the combined o.js and uglified o.min.js.

# Developer Setup

In order to run the tests, minify the javascript, and/or create a custom build you'll want to install some development tools.

- node.js - If you are on a Mac you can use [Homebrew](http://brew.sh/) to install this.
- Install the devDepencies:
-- Open up a shell and get into the directory where you have the o-js repo cloned.
-- `npm install`
-- `npm install -g grunt-cli tap`
- Make sure everything works by running `grunt`.