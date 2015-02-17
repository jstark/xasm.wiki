### A very simple introduction to assembly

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

Although the above code is human-readable, it is not _CPU readable_. The human-readable assembly is transformed into _machine code_ by the _assembler_. 