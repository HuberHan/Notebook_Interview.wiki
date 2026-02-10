# Kotlin

## Kotlin协程
[一文看透 Kotlin 协程本质](https://blog.csdn.net/m0_37796683/article/details/119106967)

### 协程作用域（CoroutineScope）
* 顶级作用域
* 协同作用域
* 主从作用域

### 协程上下文（CoroutineContext）
* CoroutineDispatcher
* CoroutineExceptionHandler
* CoroutineName
* Job

### 协程调度器（CoroutineDispatcher）
* Dispatchers.Default
* Dispatchers.Main
* Dispatchers.Unconfined
* Dispatchers.IO

### 协程构建器
* launch：不支持返回结果，
* async：支持返回结果，通常配合await方法使用，如果不调用await方法，协程内部的异常将会被丢弃（无法被处理）；

### 协程启动模式
* **DEFAULT**：默认启动模式，立即调度（非立即执行，执行时机取决于调度器何时处理）
* **LAZY**：懒启动模式，需要手动调用API触发调度
* ATOMIC：立即调度并执行（不可取消）
* UNDISPATCHED：立即执行，直到它在当前线程中的第一个挂起点

### 挂起和恢复
> 本质上Kotlin通过使用堆栈帧来管理运行的函数以及所有局部变量，当协程挂起时将当前堆栈帧保存到Continuation对象中，当恢复协程时，将堆栈帧从其保存位置复制回来，通过调用Continuation的resumeWith函数恢复协程的执行，然后函数再次开始运行。同时返回Result<T>类型的成功或者异常的结果。
* 挂起函数：suspend关键字修饰的函数
* 