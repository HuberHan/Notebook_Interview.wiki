# Android应用启动流程
## Android事件分发机制
* 系统进程system_server内的事件获取与分发：InputReader、InputDispatcher两个native线程，InboundQueue、OutboundQueue、WaitQueue、PendingInputEventQueue四个队列，InputChannel、Window等通信桥梁；
* 目标进程内的事件分发与处理：dispatchTouchEvent、onInterceptTouchEvent以及onTouchEvent三个主要方法、滑动冲突的本质原因以及解决方案；
* ANR的监控触发与取消：延时消息以及ANR现场信息的生产；

## Android进程创建
* 通过socket通知zygote进程fork进程
* 进程初始化：重定向日志、创建异常处理器、创建Binder线程池
* 进程的入口方法执行：创建主线程的消息队列、创建ActivityThread实例并调用attach方法（Binder调用到system_server进程的AMS绑定句柄并通知应用进程创建Application以及后续的Activity的创建）、开启Looper；

## 


# Android渲染流程与原理

## Android屏幕刷新机制

## requestLayout和invalidate的区别

# Android自定义View

# Android通信机制
## 线程间通信机制：Handler机制

## 进程间通信机制：Binder机制

## 进程间通信机制：Socket

# 性能优化
## 启动速度优化

## 流畅度优化

## 功耗优化

# 稳定性
## 内存泄漏

## 内存溢出

## Crash

## ANR



