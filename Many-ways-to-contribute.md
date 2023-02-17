## There are lots of ways to contribute

Most of the time when we talk about contributions to open source, we are speaking about opening a pull request to a code repository. However the pygame community is also contributed to by people answering questions (on reddit, discord and stack overflow ), by people making web & video tutorials, by all those people that find and report bugs on the issues page. All this is great and welcome!

If you do want to contribute code then it is a good idea to take a poke around the repository first right here on GitHub, or in your favourite IDE. The main C code is tucked away under [/src_c/](https://github.com/pygame-community/pygame-ce/tree/main/src_c), the main python code under [/src_py/](https://github.com/pygame-community/pygame-ce/tree/main/src_py). Tests are under [/test/](https://github.com/pygame-community/pygame-ce/tree/main/test) and the examples are at [/examples/](https://github.com/pygame-community/pygame-ce/tree/main/examples).

A useful reference for navigating the code is the [Python C API documentation](https://docs.python.org/3/c-api/index.html) where you can find out all about how arguments passed in from python code are [parsed into C data types](https://docs.python.org/3/c-api/arg.html) and other such things.

The other best source of documentation is the [SDL API documentation here](https://wiki.libsdl.org/wiki/index), as most of pygame is wrapping SDL functions and types for use in python.