# Android应用启动流程
## Android事件分发机制
* 系统进程system_server内的事件获取与分发：InputReader、InputDispatcher两个native线程，InboundQueue、OutboundQueue、WaitQueue、PendingInputEventQueue四个队列，InputChannel、Window等通信桥梁；
* 目标进程内的事件分发与处理：dispatchTouchEvent、onInterceptTouchEvent以及onTouchEvent三个主要方法、滑动冲突的本质原因以及解决方案，系统是如何判断当前触摸事件属于点击还是长按的；
* ANR的监控触发与取消：延时消息以及ANR现场信息的生产；

## Android进程创建
* 通过socket通知zygote进程fork进程
* 进程初始化：重定向日志、创建异常处理器、创建Binder线程池
* 进程的入口方法执行：创建主线程的消息队列、创建ActivityThread实例并调用attach方法（Binder调用到system_server进程的AMS绑定句柄并通知应用进程创建Application以及后续的Activity的创建）、开启Looper；

## Android Activity启动
* 启动模式：standard（每次都会重新实例化）、singleTop（栈顶复用）、singleTask（栈内复用）、singleInstance（全局复用），以及各自的适用场景（结合DeepLink SDK的实现）；
* 生命周期：当前Activity的生命周期以及新Activity的生命周期，新Activity是如何一步步触发渲染的（反射实例化、attach方法并创建PhoneWindow、onCreate方法并创建DecorView、onResume方法之后addView、ViewRootImpl和Choregrapher的实例化、ViewRootImpl的setView、ViewRootImpl的requestLayout、ViewRootImpl的scheduleTraversal、Choregrapher的postCallback、FrameDisplayEventReceview的scheduleVsync）；
* 布局绘制：FrameDisplayEventReceview的onVsync方法之后，ViewRootImpl的doTraversal会调用performTraversal方法，开始对新Activity的UI进行测量、布局以及绘制，最终将绘制指令等数据交由RenderThread进行渲染，最终通过Surface获取到的Buffer将帧数据交由SurfaceFlinger进程进行上屏显示；

# Android渲染流程与原理
## Choregrapher机制
* 
## 丢帧统计

## 流畅度优化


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



