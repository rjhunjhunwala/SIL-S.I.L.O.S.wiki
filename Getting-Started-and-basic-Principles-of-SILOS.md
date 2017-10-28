SIL is a powerful imperative language.
It only has one datatype, which is an integer, and all variables are an integer.

Storage is accessed through one of three forms, the memory buffer, the queues/stacks and variables (which also sit on the memory buffer which is a globally accessible array).
 
Each command is written on a different line, and each command can be prefixed by any amount of white space. No statement separator besides a newline (\n or \r or both) is needed. 

Loops are currently unsupported, but there is support for functions as well as both conditional and unconditional jumps. These two tools allow SIL to be Turing Complete, but minimal; However, SIL is not intended to be a "Turing Tarpit".

Each variable is any printable non-white-space single character identifier. Every variable occupies the spot represented by it's Unicode code-point on the heap. 