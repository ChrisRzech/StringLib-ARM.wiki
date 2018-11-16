# StringLib-ARM Wiki
This wiki will give documentations for the functions of the string library for ARM assembly.
<br>
<br>
<br>
<br>
# Important notes
**Note 0**: *A string is made up of contiguous bytes in memory that is terminated by a null terminator ``\0``. The ``.asciz`` directive automatically creates this null terminator; however, the ``.ascii`` directive doesn't--so beware of this.*

**Note 1**: *A register containing ascii characters does **NOT** count as a string.*

**Note 2**: *The following functions must be preceded with a ``string_`` when used.*

**Note 3**: *``Rx`` is a register, where ``x`` is the register number.*

**Note 4**: *When passing a string, the value in the register is the address in memory.*

**Note 5**: *A ``--`` in the pre-condition column means that the register has no effect on the function. A ``--`` in the post-condition column means that the register value keeps its pre-condition value.*
<br>
<br>
<br>
<br>
# Function usage example
This example will use two functions: ``string_print`` and ``string_equals``. We will be printing two strings and printing whether they are equal or not.

```assembly
.data
strA:   .asciz  "Hello World\n"
strB:   .asciz  "Hi World\n"
equal:  .asciz  "Equal!\n"
nEqual: .asciz  "Not equal!\n"


.text
.global _start
_start:
        ldr     R1,=strA        @R1 = strA
        bl      string_print    @print

        ldr     R1,=strB        @R1 = strB
        bl      string_print    @print

        mov     R2,R1           @R2 = strB
        ldr     R1,=strA        @R1 = strA
        bl      string_equals   @R0 = strB == strA

        cmp     R0,#1
        ldrne   R1,=nEqual      @if(R0 != 1) R1 = nEqual
        ldreq   R1,=equal       @if(R0 == 1) R1 = equal
        bl      string_print    @print

        mov     R7,#1           @exit program
        svc     0
.end
```

###### Output
```
Hello World
Hi World
Not equal!
```