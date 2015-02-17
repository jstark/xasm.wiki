### A very simple introduction to (XASM) assembly

Assembly is more or less a collection of low-level instructions for the CPU (or Virtual Machine) to execute. The set of instructions that are available is known as _instruction set_. For the following C code:

`Var0 = Var1;`

a hypothetical instruction might be:

`Mov Var0, Var1`

which means "move Var1 into Var0". 

### Jump instructions

An instruction set should be able to handle looping and iteration. For example, the following infinite loop in C:

`do`
`{`
    `// ... statements`
`} while(1);`

could have the following pseudo-instruction set:

`LoopStart:`  
    `// ... statements`  
`goto LoopStart;`  

### Conditional logic

Consider the following snippet in C:

`if (X > Y)`  
    `// action 1`  
`else`  
    `// action 2`  
 
To transform this conditional logic in assembly, the instruction set must support appropriate instructions. For example:

`Cmp X, Y`  
`JG  LineLabel`  

First, `X` and `Y` are compared. Then, if `X` is greater than `Y`, a jump is made to `LineLabel`. The `Cmp` and `JG` instructions provide the necessary capabilities to simulate conditional logic. A first approach could be the following hypothetical assembly snippet:

`Cmp    X, Y`  
`JG     XisGreaterThanY`  
`; Execute if X is not greater than Y`  
`Jmp    SkipXisGreaterThanY`  
`XisGreaterThanY:`  
    `; Execute XisGreaterThanY case`  
`SkipXisGreaterThanY:`  
    `; continue program execution`  

### Iteration

TODO

#### Opcodes

Consider the following code:

`Mov X, Y`  
`Add X, Z`  
`Div Z, 2`  

Although the above code is human-readable, it is not _CPU readable_. The human-readable assembly is transformed into _machine code_ by the _assembler_. Let's assume that each instruction gets a unique integer that describes that instruction. Then, the above example could be written:

`0   X, Y`  
`1   X, Z`  
`4   Z, 2`  

Since X, Y and Z are known at compile time, they can be replaced by numeric values, e.g X -> 0, Y -> 1 and Z -> 2:

`0   0, 1`  
`1   0, 2`  
`4   2, 2`  

 The above code becomes (in a single line): `001102422`

### The run-time stack

During program execution, the _run-time stack_ (or just the _stack_) is the main data structure that manages the changing of data during function calls. Values are pushed onto the stack by the `Push` instruction and popped by the `Pop` instruction.

For function calls, the return address must be also pushed, so that virtual machine knows where to jump when a function finishes execution. There are two op-codes relevant to this, `Call` and `Ret`. 

`Call` is similar to `Jmp` but also pushes the current instruction _plus_ 1 to the stack, as the return address. `Ret`, on the other hand, unconditionally jumps to the address found on the top of the stack. 

