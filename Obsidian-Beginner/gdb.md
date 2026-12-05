# Launch GDB with arguments

$ gdb ==-p \<process-id>==  

$ gdb ==--args <Program Name> [program arguments]==  

  

# Inquire the program status ( running / stoped / or any status else )  

(gdb) i(nfo) pro(gram)  

  

# Start your program with arguments  

(gdb) sta(rt) [program arguments]    // it set a temporary breakpoint at the beginning of the main procedure  

(gdb) r(un)   [program arguments]  

  

(gdb) set args [program arguments]  

(gdb) show args  

(gdb) run  

  
  

# Breakpoint  

## Set Breakpoint  

(gdb) b \<lineNumber>  

(gdb) b \<functionname>  

(gdb) b \<filename>:\<lineNumber>  

(gdb) b \<filename>:\<functionname>  

(gdb) b \<lineNumber> if condition  

  

### watchpoint / catchpoint / temporary breakpoint

(gdb) watch  \<expr>   // stop running when the <expr> when its value is changed  

(gdb) rwatch \<expr>   // stop running when the <expr> only when it is read by the program  

(gdb) awatch \<expr>   // stop running when the <expr> has been either read or written by the program  

  

(gdb) catch catch     //  

(gdb) catch throw     //  

  

(gdb) tbreak ...      // set a temporary breakpoint which has only 1 chance to hit and then being delete by GDB  

  
  

## Set the condition for an existed breakpoint

(gdb) condition <#BreakNum>   \<condition>  

  
  

## Breakpoints Commands List  

(gdb) commands \<#BreakNum>    

    ...  

    input your commands Here  

    ...  

end\<Enter>  

  
  

e.g.  

(gdb) commands 1  

    printf  "index = %d\n", i  

end\<Enter>  

  

## automatic display the expr when the program stop at the line to be set by command    'display'  

(gdb) display \<expr>  

(gdb) info display  

(gdb) delete  display \<display-id>  

(gdb) enable  display \<display-id>  

(gdb) disable display \<display-id>  

  
  

## Skip some function which you are not interested (After you set the step will skip any of them in the skip list  )  

(gdb) skip \<function-Name>  

(gdb) info skip  

(gdb) skip delete  \<skip-id>  

(gdb) skip enable  \<skip-id>  

(gdb) skip disable \<skip-id>  

  
  
  
  
  
  
  

## List Breakpoint(s) ( Also Watchpoint(s) && Catchpoint(s) ) you set  

(gdb) i(nfo) b  

  
  

## Enable/Disable Breakpoint  

(gdb) ena(ble)     \<Breakpoint-ID>  

(gdb) dis(able)    \<Breakpoint-ID>  

  
  

## Delete breakpoint(s)  

(gdb) cl(ear) // delete any breakpoints at the next instruction to be executed in the selected stack frame  

(gdb) cle(ar) \<Breakpoint-ID>  

(gdb) del(ete) [breakpoints] \<Breakpoint-ID>  

(gdb) del     // Delete all breakpoints you have set before  

  
  
  

# Enter/Exit Function | Single-Step | Continue    

(gdb) c(ontinue)   // continue executing until the next breakpoints hint  

(gdb) fg           // alias to   `continue`  

  

(gdb) n(ext)       // executing till the next line of the current context  

(gdb) s(tep)       // entering to the function at the current line  

(gdb) fin(ish)     // exit the function ==normally==  

(gdb) ret(urn) [return-value]  // exit the function ==forcely== ( the rest code after the current line ==has no chance== to execute ) with the proper return value  

(gdb) u(til)   [line-number]   // jump out of the loop at the first time iterator changes  

  

(gdb) nexti      // executing one instruction only  

  

```

i = 3; i -= 4; ++i;

```

  

> (gdb) nexti      // executing `i = 3;` only  

> (gdb) nexti      // executing `i -= 4;` only  

> (gdb) nexti      // executing `++i;` only  

  
  
  

# Call Stack  

(gdb) bt           // show the call stack  

(gdb) where        // alias to 'bt'  

(gdb) f(rame)      // show the current line to be executed  

(gdb) f(rame) \<N>  // pick a certain frame by the given argument \<N>  

(gdb) i ar(gs)     // show the function's argument list  

(gdb) i lo(cals)   // show the function's inner local varible  

(gdb) up   [n]     // move to the previous [n] frame  

(gdb) down [n]     // move to the previous [n] frame  

  
  

# print  

(gdb) p   \<varible-name>          // default mode is decimal  

(gdb) p/d \<varible-name>          // decimal mode  

(gdb) p/x \<varible-name>          // hex mode  

(gdb) p/o \<varible-name>          // octal mode  

(gdb) p/u \<varible-name>          // treat varible as an unsigned type if necessary  

(gdb) p/f \<varible-name>          // treat varible as a float format  

(gdb) p/t \<varible-name>          // print as a binary  

(gdb) p/s \<varible-name>          // print as a string if necessary  

(gdb) p   \<varible-name>=<value>  // assign a value to a varible  

  
  

/*

   ==n== : the repeat count

   ==f== : the display format   ( d x o t u t s f ... )

   ==u== : the unit size        ( b:bytes , h(HalfWords):2 bytes  w(Words):4 bytes   g(Giant word):8 bytes)

  

e.g.

  
  

```

typedef struct AAA

{

    int black;

    int red;

    int green;

    int blue;

} AAA;

  

AAA Obj; Obj.black = 10; Obj.red = 20; Obj.green = 30; Obj.blue = 40;

AAA* pObj = &Obj;

(gdb) ==x/4dw pObj==

0x7fffffffdea0: 10  20  30  40

  
  
  

typedef struct BBB

{

    char ch;

    int  num;

} BBB;

BBB bb; bb.ch = ' '; bb.num = 123;

BBB* pb = &bb;

(gdb) ==x/8db pb==

0x7fffffffde98: 32  0   0   0   123 0   0   0

  

```

  
  

*/

(gdb) x/nfu  \<address>    

  
  
  

## print Array  

(gdb) p   *pArrayAddress@len  

  
  
  
  
  

# Misc  

(gdb) ptype  \<exp>    // show the expression's structure and data type  

(gdb) whatis \<exp>    // show the expression's evaluated data type  

(gdb) save breakpoints \<a filename path to be saved>   // save all breakpoints into file  

(gdb) source \<a file with gdb commands>                // execute the gdb commands inside the given filename