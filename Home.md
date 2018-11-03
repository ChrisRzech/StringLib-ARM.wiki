# RASM-3 Wiki
This wiki will give documentations for the functions of the string library for ARM assembly.

# Function Usage Example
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

        cmp     R0,#0
        ldrne   R1,=equal       @if(R0 != 0) R1 = equal
        ldreq   R1,=nEqual      @if(R0 == 0) R1 = nEqual
        bl      string_print    @print

        mov     R7,#1           @exit program
        svc     0
.end
```

###### Output
```
pi@raspberrypi:~/Desktop/RASM-3 $ ./start
Hello World
Hi World
Not equal!
pi@raspberrypi:~/Desktop/RASM-3 $
```