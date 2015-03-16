Called from inside a method body, yields control to the code block (if any)
supplied as part of the method call. If no code block has been supplied, calling
yield raises an exception.

yield can take an argument; any values thus yielded are bound to the block‘s
parameters. The value of a call to yield is the value of the executed code
block.
