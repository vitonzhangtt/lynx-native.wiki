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

