# All about Bash

<!--toc:start-->

- [All about Bash](#all-about-bash)
  - [What are these `&&, ||, ;, &`?](#what-are-these)
  - [Pattern matching](#pattern-matching)
    - [mixed with glob](#mixed-with-glob)
    - [Pattern matching with character classes](#pattern-matching-with-character-classes)
  - [Special Parameters](#special-parameters)
  - [Command grouping](#command-grouping)
- [Redirection](#redirection)
<!--toc:end-->

## What are these `&&, ||, ;, &`?

When you try to learn about these "operator" you might have a hard time picking the best keyword when searching. They are operators separating lists of command

see section [Lists of Command](https://www.gnu.org/software/bash/manual/html_node/Lists.html)

## Pattern matching

Pattern matching is used for filename expansion, or wherever in the documentation the word _PATTERN_ comes up (I believe). Let's see a couple of example first.

```shell
# in a folder container about-tests/
ls [[:lower:]]bout-tests # list files under about-tests/
# matches pattern in conditional construct
[[ a == [a-z] ]] && echo "match found"
[[ abc == * ]] && echo "match found"
[[ a == ? ]] && echo "match found"
[[ abc == *([a-z]) ]] && echo "match found"
```

The document is actually very clear, but there are some nuance you may very likely overlook and cause your pattern to not work.  
see section [Filename Expansion::Pattern Matching](https://www.gnu.org/software/bash/manual/html_node/Pattern-Matching.html)

### mixed with glob

When in combination of glob pattern we are very familiar with, things may not work as expected, if the documentation is not read thoroughly.
Let's read the document first:

> Composite patterns may be formed using one or more of the following sub-patterns:  
> ?(_pattern-list_) ...

This looks and works very much like regex. But watch carefully that the patter-list **must** be enclosed in parentheses.

```shell
# This is actually a glob in combination with `[]` pattern matching
# because the [a-z] is not enclosed in parentheses `()`
[[ 12c == *[a-z] ]] && echo "match found"
# This matches [a-z] whatever times, then glob matches whatever characters
# after the dot
ls *([a-z]).* # matches abc.sh cde.txt etc.
```

### Pattern matching with character classes

Read carefully for the _character classes_ section
|> Within ‘[’ and ‘]’, character classes can be specified using the syntax [:class:]

```shell
# match fails
[[ a == [:lower:] ]] && echo "mathces"
# it works enclosed in brackets
[[ a == [[:lower:]] ]] && echo "mathces"
```

However, for whatever reason, the character class `word` doesn't work in zsh (v5.8.1)

```shell
# match fails, :word: equals [A-Za-z0-9_]
[[ a == [:word:] ]] && echo "mathces"
# use :WORD: instead
[[ a == [:WORD:] ]] && echo "mathces"
```

see [Expansion::Filename-Expansion::Glob operators](https://zsh.sourceforge.io/Doc/Release/Expansion.html#Filename-Expansion) in zsh manual

## Special Parameters

`$?` returns the exit status of the last executed command. These special
variables are called special parameters and can be found on bash manual
[ch 3.4.2](https://www.gnu.org/software/bash/manual/html_node/Special-Parameters.html)

## Command grouping

[ref](https://www.gnu.org/software/bash/manual/html_node/Command-Grouping.html)

When commands are grouped, redirections may be applied to the entire command list,

```sh
# output is
# $a
# $b
(echo a && echo b) | grep -E "a|b"
{echo a; echo b;} | grep -E "a|b"
```

`()` creates subshell while `{;}` runs in current shell, and
the trailing `;` is needed for `{}`

```sh
(echo a; echo b)
# v.s.
{echo a; echo b;}
```

This is used for my vim compiler setting:
the entire cmake build + ctest output are redirected to both
/tmp/make.txt for my own convenience and to another tmp file for
quickfix parsing.

```vim
" in .vim/compiler/ctest-build.vim
let &l:makeprg = '{ cmake --build build/ && ctest --test-dir build/ --output-on-failure; } 2>&1 \| tee /tmp/make.txt'
```

# Redirection

We often see the use of `2>&1` to direct stderr to stdout,
but where is the reference?

In bash manual:

> 3.6.8 Duplicating File Descriptors
>
> [n]<&word
> is used to duplicate input file descriptors. If word expands to one or more digits, file descriptor n is made to be a copy of that file descriptor.
> `[n]>&word`
>
> is used similarly to duplicate output file descriptors

```shell
# ffmpeg along returns 2, and output to stderr
# redirrecting err to stdout we can then grep the output
# "lib" are highlighted by grep
ffmpeg 2>&1 | grep lib
```

This [answer](https://stackoverflow.com/a/818284/24189437) gives
a good insight on why the `&` is needed

```shell
# stderr is redirected to the file named "1"
2>1
# stderr is redirected to stdout
2>&1
```
