## Getting Started With pip
So, what exactly does pip do? [pip](https://pip.pypa.io/en/stable/) is a package manager for Python. That means it’s a tool that allows you to install and manage libraries and dependencies that aren’t distributed as part of the standard library. The name pip was introduced by Ian Bicking in 2008:

> I’ve finished renaming pyinstall to its new name: pip. The name pip is [an] acronym and declaration: pip installs packages. ([Source](https://ianbicking.org/blog/2008/10/pyinstall-is-dead-long-live-pip.html))

Package management is so important that Python’s installers have included pip since versions 3.4 and 2.7.9, for Python 3 and Python 2, respectively. Many Python projects use pip, which makes it an essential tool for every Pythonista.

The concept of a package manager might be familiar to you if you’re coming from another programming language. [JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript) uses [npm](https://www.npmjs.com/) for package management, [Ruby](https://www.ruby-lang.org/en/) uses [gem](https://rubygems.org/), and the [.NET platform](https://dotnet.microsoft.com/en-us/languages) uses [NuGet](https://www.nuget.org/). In Python, pip has become the standard package manager.

[Source](https://realpython.com/what-is-pip/#getting-started-with-pip)

## Finding pip on Your System
The Python installer gives you the option to install pip when installing Python on your system. In fact, the option to install pip with Python is checked by default, so pip should be ready for you to use after installing Python.

Note: On some Linux (Unix) systems like Ubuntu, pip comes in a separate package called python3-pip, which you need to install with sudo apt install python3-pip. It’s not installed by default with the [interpreter](https://realpython.com/ref/glossary/interpreter/).

You can verify that pip is available by looking for the pip3 executable on your system. Select your operating system below and use your platform-specific command accordingly: