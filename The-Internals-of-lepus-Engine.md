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
The result of parsing `the code` is an object of class ASTree. There are many subclass of class ASTree.

### Context

### builtin
Builtins in `the code` which consist of `Base API`, `String API`, `Math API`, and `Extend Interface`.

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
`RegisterCFunction()`: Register a C function into global data of execution `context` with the `name`.

2. 



## the code



