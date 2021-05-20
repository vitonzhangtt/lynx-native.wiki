- [VM: lepus](#vm--lepus)
  * [The caller of VM](#the-caller-of-vm)
    + [LxCrdCommandExecutor](#lxcrdcommandexecutor)
    + [CoordinatorExecutor](#coordinatorexecutor)
  * [VM Internals](#vm-internals)
    + [ASTree, Parser, Scanner, Token](#astree--parser--scanner--token)
    + [Code Generation](#code-generation)
    + [Context and VM](#context-and-vm)
      - [The Entry of VMContext](#the-entry-of-vmcontext)
      - [Runtime](#runtime)
    + [builtin](#builtin)
      - [Extend Interface](#extend-interface)
      - [Base API](#base-api)
      - [String API](#string-api)
      - [Math API](#math-api)
  * [the code](#the-code)
    + [Keywords](#keywords)

# VM: lepus
The source code for `lepus` is at `${PROJECT_ROOT}/Core/lepus`.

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
| class SemanticAnalysis | Analysis the semantic of `the code`. It is a subclass of `Visitor`. |

**Note**: `the code` is the source code which is supported by this VM.

### ASTree, Parser, Scanner, Token

The `scanner` scan the `input string`(a.k.a `the code`) and generate `token` object.
`The code` is parsed by the `parser`. The `parser` is dependent on the `scanner`.
The result of parsing `the code` is an object of class `ASTree`. There are many subclass of class `ASTree`.
In lepus, the `ASTree` is actually AST Node. The `Context` drive the parser to parse `the code`.

### Code Generation
This module contains the following files: code_generator.h/cc. After parsing and analyzing, this module
is responsible for generating code which will be executed by VM.
| Component | Description |
| --- | --- |
| class CodeGenerator | The code generator which is a subclass of `Visitor`. |
| class Function | The type abstract a function which is generated from AST Tree. It corresponds to this keyword `function` in `the code`. |
| class Instruction | The object of this type abstract an instruction that be executed by the VM. Each instruction has a `opcode`. Inaccurately, instruction is the byte code of VM. |
| class Closure | The type is just a wrapper of `Function`. |

### Context and VM
The `Context` module contains files: context.h, vm_context.h/cc. The `VM` module contains vm.h/cc.
The class VM is just a proxy(or, facade) of the `Context`. `The code` execution is happened in the `Context`.

| Component | Description |
| --- | --- |
| class Context | Define the interface for `Context`. |
| class VMContext | The concrete implementation of context interface. |
| class Heap | The type abstract the `register` by which parameters are passed between callables in VM. |
| class Frame | The type abstract a frame in the function calling stack. The instructions are between `instruction_` and `end_` are executed. |
| class Value | The type abstract a value. A value object maybe: Value_Nil, Value_Number, Value_Boolean, Value_String, Value_Table, Value_Closure, Value_CFunction. See `value.h`. |

#### The Entry of VMContext
```cpp
    // Execute the code in `source`.
    void VMContext::Execute(const std::string& source) {
        try {
            parser::InputStream input;
            input.Write(source);
            Scanner scanner(&input, &string_pool_);
            Parser parser(&scanner);
            SemanticAnalysis semantic_analysis;
            CodeGenerator code_generator(this);
            // `root` as the root of AST Tree.
            base::ScopedPtr<ASTree> root;
            // Parse the source code and generate AST Tree.
            root.Reset(parser.Parse());
            // Do semantic analysis.
            root->Accept(&semantic_analysis, nullptr);
            // Do code generation.
            root->Accept(&code_generator, &top_level_variables_);
        }catch(const lepus::Exception& exception) {
            std::cout<<exception.message()<<std::endl;
        }
        // Call the entry function.
        CallFunction(heap().top_ - 1, 0, nullptr);
        // Execute the source code.
        Run();
    }
```

```cpp
    // Call callable (function or closure) with the `name` and parameters(`args`) to callable.
    Value VMContext::Call(const std::string& name, const std::vector<Value>& args) {
        Value ret;
        base::ScopedRefPtr<String> scoped_str(string_pool()->NewString(name));
        auto reg_info = top_level_variables_.find(scoped_str.Get());
        if(reg_info == top_level_variables_.end())
            return Value();
        long reg = reg_info->second;
        Value* function = heap_.top_;
        // TODO: what does the following line mean?
        *(heap_.top_++) = *(heap_.base() + reg + 1);
        // Insert parameters into the heap.
        for(std::size_t i = 0; i < args.size(); ++i) {
            *(heap_.top_++) = args[i];
        }
        CallFunction(function, args.size(), &ret);
        Run();
        return ret;
    }
```

#### Runtime 
VM runtime contains `frame` and `heap`. Each object of class VMContext has a heap.

**TODO**: diagram for heap.

```cpp
    class Heap {
    public:
        Heap():heap_(kBaseHeapSize) {
            top_ = &heap_[0];
        }
        // The `top` of heap. `top` is first unused slot in the heap. The heap grows from zero. 
        Value* top_;
        Value* base() {
            return &heap_[0];
        }
    private:
        static const int kBaseHeapSize = 1000;
        std::vector<Value> heap_;
    };
    
    struct Frame {
        // The base address of registers which are used to save the parameters of the function. 
        Value* register_;
        // The address of function which is called. 
        Value* function_;
        // The address of return value. 
        Value* return_;
        // The start of instructions list. 
        const Instruction* instruction_;
        // The end of instructions list. 
        const Instruction* end_;
        
        Frame() : register_(nullptr), function_(nullptr), return_(nullptr), instruction_(nullptr){}
    };
```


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
`The code` is the source code that is parsed and executed by the `lepus` virtual machine. 

### Keywords
Keywords in `The code` are in `utils.h` file:
```cpp
    const static std::map<std::string, int> kKeyWords = {
        {"break", Token_Break},
        {"do", Token_Do},
        {"if", Token_If},
        {"else", Token_Else},
        {"elseif", Token_Elseif},
        {"false", Token_False},
        {"true", Token_True},
        {"function", Token_Function},
        {"for", Token_For},
        {"var", Token_Var},
        {"null", Token_Nil},
        {"while", Token_While},
        {"switch", Token_Switch},
        {"case", Token_Case},
        {"default", Token_Defalut},
        {"return", Token_Return}
    };
```


