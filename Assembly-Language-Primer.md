### A very simple introduction to assembly

Assembly is more or less a collection of low-level instructions for the CPU (or Virtual Machine) to execute. The set of instructions that are available is known as _instruction set_. For the following C code:

`Var0 = Var1;`

a hypothetical instruction might be:

`Mov Var0, Var1`

which means "move Var1 into Var2". 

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
 


