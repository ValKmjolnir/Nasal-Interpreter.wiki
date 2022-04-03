# __Debugger__

In nasal v8.0 we added a debugger.
Now we could see both source code and bytecode when testing program.

Use command `./nasal -dbg xxx.nas` to use the debugger,
and the debugger will print this:

```javascript
[debug] nasal debug mode
input 'h' to get help
source code:
-->     import("lib.nas");
        var fib=func(x)
        {
                if(x<2) return x;
                return fib(x-1)+fib(x-2);
        }
        for(var i=0;i<31;i+=1)
                print(fib(i),'\n');
next bytecode:
-->     0x00000000: intg   0x34 (test/fib.nas:0)
        0x00000001: newf   0x5 (lib.nas:1)
        0x00000002: intl   0x2 (lib.nas:1)
        0x00000003: para   0x0 ("filename") (lib.nas:1)
        0x00000004: jmp    0x7 (lib.nas:1)
        0x00000005: callb  0x21 <__builtin_import@0x417190> (lib.nas:1)
        0x00000006: ret    0x0 (lib.nas:1)
        0x00000007: loadg  0x0 (lib.nas:1)
vm stack(limit 5, total 0)
>>
```

If want help, input `h` to get help.

```bash
<option>
        h,    help      | get help
        bt,   backtrace | get function call trace
        c,    continue  | run program until break point or exit
        f,    file      | see all the compiled files
        g,    global    | see global values
        l,    local     | see local values
        u,    upval     | see upvalue
        a,    all       | show global,local and upvalue
        n,    next      | execute next bytecode
        q,    exit      | exit debugger
<option> <filename> <line>
        bk,   break     | set break point
```

When running the debugger, you could see what is on stack.
This will help you debugging or learning how the vm works:

```bash
source code:
        import("lib.nas");
        var fib=func(x)
        {
-->             if(x<2) return x;
                return fib(x-1)+fib(x-2);
        }
        for(var i=0;i<31;i+=1)
                print(fib(i),'\n');
next bytecode:
        0x000002f0: para   0x3e ("x") (test/fib.nas:2)
        0x000002f1: jmp    0x301 (test/fib.nas:2)
        0x000002f2: calll  0x1 (test/fib.nas:4)
-->     0x000002f3: lessc  0x2 (2) (test/fib.nas:4)
        0x000002f4: jf     0x2f7 (test/fib.nas:4)
        0x000002f5: calll  0x1 (test/fib.nas:4)
        0x000002f6: ret    0x0 (test/fib.nas:4)
        0x000002f7: callg  0x33 (test/fib.nas:5)
vm stack(limit 5, total 6):
        | num  | 0
        | addr | pc:0x30a
        | num  | 0
        | nil  |
        | func | <0xed92d0> entry:0x2f2
>>
```
