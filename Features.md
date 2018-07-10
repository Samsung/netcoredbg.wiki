* Protocol

  - [x] GDB/MI [SPEC](https://sourceware.org/gdb/onlinedocs/gdb/GDB_002fMI.html)

  - [x] VSCode Debug Adapter [SPEC](https://github.com/Microsoft/vscode-debugadapter-node/blob/master/protocol/src/debugProtocol.ts)

* Steps

  - [x] Step in

  - [x] Step out

  - [x] Step over

* Values

  - [x] Display build-in types

  - [ ] Display collections

  - [ ] Display custom types

  - [ ] Modify basic values (int, float, string) [issue #5](https://github.com/Samsung/netcoredbg/issues/5)

* Breakpoints

  - [x] Line breakpoint

  - [x] Entry breakpoint

  - [ ] Function breakpoint

  - [ ] Exception breakpoint

  - [ ] Conditional breakpoint (depends on *C# expression*)

* Expression

  - [ ] C# expression

  - [ ] No side effect

* Misc

  - [x] Break all

  - [x] Show C# backtrace at any stop

  - [x] Capture stdout/stderr of launched application

  - [X] Operate along with .NET Core profiler

  - [ ] Module attributes (is user code/is optimized module)

  - [ ] Windows support [issue #4](https://github.com/Samsung/netcoredbg/issues/4)

* Mixed mode debug

  - [ ] Native stack frames

  - [ ] Stop on native breakpoints

  - [ ] Value display at breakpoint

  - [ ] Stepping

