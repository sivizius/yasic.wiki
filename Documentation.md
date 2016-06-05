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
The end of a function-call is a `;` or a newline character, so if you want everything on one line, you have to use `;` at the end:

    'hello world' { echo('hello my friend'); }

It is time to compile this piece of code!
Yasic is written in flatassembler so you need to [download](http://flatassembler.net/download.php) it, if not already done so far.
I also provided an [shell-script](https://github.com/sivizius/yasic/blob/master/sba.sh), but you could compile your source with:

    fasm -m 64000 "main.fasm" "output.fasm"

But before you compile `main.fasm`, you need to adjust the name of your source-file in this line of [`main.fasm`](https://github.com/sivizius/yasic/blob/master/main.fasm):

    yasic_parse 'source-file.sba'

There are also some other options for the compiler in this file:
* to define the name of the echo-function in output:

    yasic.OpEcho          equ 'echo_put'

* jump here, if the input does not match:

    yasic.FailSafe        equ 'fail_safe'

* call this to get a new character:

    yasic.GetChar         equ 'qword [ files.getChar ]'

* if `echo` should called like this: `echo_put qword [ msg_0000000000000000 ]`, set this option

    yasic.IndirectString  equ false

* set the structure of strings (e.g. `db'`):
    yasic.Symbol          equ 'symbol'

* where is the return-value of getChar? (e.g. `rax`)

    yasic.TheChar         equ 'my_char'

* if this option is true, the output is smaller, but less readable

    yasic.MagicNumbers    equ false

* set the indentation (not the indentation-size!)

    yasic.Depth           equ 0