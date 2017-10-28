In SIL the primary datatype is an integer.

Storage is accessed through one of three forms, the memory buffer, the queues/stacks and variables (the variables also sit on the memory buffer which is a globally accessible array).
 
Each command is written on a different line, and each command can be prefixed by any amount of white space. No statement separator besides a newline (\n or \r or both) is needed. 

Loops are currently unsupported, but there is support for functions as well as both conditional and unconditional jumps. These two tools allow SIL to be Turing Complete, but minimal. Despite it's focus on simplicity, SIL is not intended to be a "Turing Tarpit".

Any non-whitespace single character identifier may be used as a variable name. A variable takes the spot on the heap represented by the Unicode code-point of it's identifier. For example, 'A' is stored at spot 65.  