go ahead, nothing to see here, have a nice day.

First of all some terms should be defined:
* »source« or »code«: the code you write in yasic
* »output«: the output this compiler produce or the compiled form of it
* »input«: the input for your compiled program

A source file must start with this header:

    #!sba:yasic

and a newline character.

Then you could write some code, e.g.:

    label
    {
      'hello world'
      {
        #print some text
        echo('hello my friend')
        jump('label')
      }
    }

`label {}` defines a new label in the output. You could refer to it e.g. with `jump('label')`, which creates `jmp label` in the output. After a label a block (`{ [...] }`) have to follow.

To compare the input with a regular expression, you could use `'something' {}`. This compares the input with the string »something«. If this comparison is true, the block would be executed, if not, the output jumps to the end of the block. I go into detail later.

If you just want to remark or just do not want something in the output, you could use comments:

    #comment from »#« to the end of the line.

There are also some predefined functions like `echo('text')` to let the output call an echo-function to print _'text'_ or `jump('label')` to jump to _label_.