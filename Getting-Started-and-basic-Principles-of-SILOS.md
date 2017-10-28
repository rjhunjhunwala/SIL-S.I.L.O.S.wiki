In SIL the primary datatype is an integer.

Storage is accessed through one of three forms, the memory buffer, the queues/stacks and variables (the variables also sit on the memory buffer which is a globally accessible array).
 
Each command is written on a different line, and each command can be prefixed by any amount of white space. No statement separator besides a newline (\n or \r or both) is needed. 

Loops are currently unsupported, but there is support for functions as well as both conditional and unconditional jumps. These two tools allow SIL to be Turing Complete, but minimal. Despite it's focus on simplicity, SIL is not intended to be a "Turing Tarpit".

Each variable is any printable non-white-space single character identifier. Every variable occupies the spot represented by it's Unicode code-point on the heap. 