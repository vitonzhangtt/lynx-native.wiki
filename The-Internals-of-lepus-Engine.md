# VM: lepus

## The caller of VM
### LxCrdCommandExecutor
This class is dependent on `CoordinatorExecutor`.

### CoordinatorExecutor
This class run the `lepus::VM`.

## VM Internals
| Component | Description |
| --- | --- |
| class VM | Define the interfaces of Virtual Machine.  |
| class Context/VMContext | Define the context of code execution. In fact, `the code` is executed in `VMContext::Execute` and `VMContext::Call`. |
| class ASTree, Parser, Scanner | Parsing the `the code`. |
| class SemanticAnalysis | Analysis the semantic of `the code`. |
| class CodeGenerator | cell |


**Note**: `the code` is the source code which is supported by this VM.

### ASTree, Parser, Scanner, Token

The `scanner` scan the `input string`(a.k.a `the code`) and generate `token` object.
`The code` is parsed by the `parser`. The `parser` is dependent on the `scanner`.
The result of parsing `the code` is an object of class `ASTree`. There are many subclass of class `ASTree`.
In lepus, the `ASTree` is actually AST Node. The `Context` drive the parser to parse `the code`.

### Context and VM
The `Context` module contains files: context.h, vm_context.h/cc. The `VM` module contains vm.h/cc.
The class VM is just a proxy(or, facade) of the `Context`. `The code` execution is happened in the `Context`.

| Component | Description |
| --- | --- |
| class Context | Define the interface for `Context`. |
| class VMContext | The concrete implementation of context interface. |
| class Heap | cell |
| class Frame | The type abstract a frame in the function calling stack. The instructions between `instruction_` and `end_` are executed. |
| class Value | The type abstract a value. A value object maybe: |
| class Instruction | The object of this type abstract an instruction that be executed by the VM. Each instruction has a `opcode`. |


### builtin
Builtins in `the code` which consist of `Base API`, `String API`, `Math API`, and `Extend Interface`.

Builtins module contains the following files: builtin.h/cc,  base_api.h, math_api.h, string_api.h.

| Name | Description |
| --- | --- |
| Base API | cell |
| String API | cell |
| Math API | cell |
| Extend Interface | Which contains three interface method: `RegisterCFunction()`, `RegisterFunctionTable()`, `RegisterTableFunction()` |

#### Extend Interface

1. RegisterCFunction()
```cpp
    void RegisterCFunction(Context* context, const char* name, CFunction function) {
        Value value;
        value.native_function_ = reinterpret_cast<void*>(function);
        value.type_ = Value_CFunction;
        context->SetGlobalData(context->string_pool()->NewString(name), value);
    }
```
`RegisterCFunction()`: Register a C function into global data of execution `context` with the `name`. This interface
is like the `lua_register` in Lua C API:
```c
    // https://www.lua.org/manual/5.3/manual.html
    void lua_register (lua_State *L, const char *name, lua_CFunction f);
    // Sets the C function f as the new value of global name.
``` 

2. RegisterFunctionTable()
```cpp
    void RegisterFunctionTable(Context* context, const char* name, void* table) {
        Value value;
        value.table_ = table;
        value.type_ = Value_Table;
        context->SetGlobalData(context->string_pool()->NewString(name), value);
    }
```
`RegisterFunctionTable()`: Register a `function table` into global data of execution `context` with the `name`. 
`function table` contains `functions` which is registered by `RegisterTableFunction()`. 

3. RegisterTableFunction()
```cpp
    void RegisterTableFunction(Context* context, Dictonary* table, const char* name, CFunction function) {
        Value value;
        value.native_function_ = reinterpret_cast<void*>(function);
        value.type_ = Value_CFunction;
        table->SetValue(context->string_pool()->NewString(name), value);
    }
```

#### Base API
Base API contains a `console` table with two functions(`log`, `assert`).
**TODO**: How to use this API in `the code`?

#### String API
String API contains a `String` table with a function(`indexOf`).

#### Math API
Math API contains a `Math` table with functions(`sin`, `abs`, `acos`, `atan`, `asin`, 
`ceil`, `cos`, `exp`, `floor`, `log`, `max`, `min`, `pow`, `random`, `round`, `sqrt`, `tan`).

## the code



