# Android应用启动流程
[Android应用启动全流程分析（源码深度分析）](https://www.jianshu.com/p/37370c1d17fc)
## Android事件驱动机制
* 系统进程system_server内的事件获取与分发：InputReader、InputDispatcher两个native线程，InboundQueue、OutboundQueue、WaitQueue、PendingInputEventQueue四个队列，InputChannel、Window、Socket等通信桥梁；
* 目标进程内的事件分发与处理：经过一系列InputStage传递之后交由ViewPostImeInputStage进行处理（责任链模式），接着，经过DecorView、PhoneWindow等类的方法调用之后通过dispatchTouchEvent、onInterceptTouchEvent以及onTouchEvent三个主要方法在View树上进行事件的分发和处理。
* 目标进程中可能会涉及滑动冲突问题，其本质原因是多个View可以处理ACTION_MOVE事件导致，解决方案分为外部拦截法和内部拦截法。此外，如何判断当前触摸事件序列对应的是点击动作还是长按动作（根据延时任务的执行与否来区分处理，延时默认为400ms）；
* ANR的监控触发与取消：依赖System_Server进程中的延时消息来检测是否出现ANR，出现之后开启ANR现场信息的收集和处理；
### 应用侧事件分发机制
1. 首先，触摸事件交由ViewGroup判断是否需要拦截事件：
* 对于ACTION_DOWN类型的触摸事件，一定会调用ViewGroup#onInterceptTouchEvent方法尝试拦截，是否拦截取决于方法的返回值（此处是外部解决滑动冲突的关键）;
* 对于非ACTION_DOWN类型的触摸事件，如果前序事件没有被子View消费过，那么一定会被ViewGroup拦截（不会调用ViewGroup#onInterceptTouchEvent），即不会分发给子View；
* 对于非ACTION_DOWN类型的触摸事件，如果前序事件有被子View消费过，那么会判断是否存在子View调用ViewGroup#requestDisallowInterceptTouchEvent方法禁止ViewGroup拦截事件，如果没有就会调用ViewGroup#onInterceptTouchEvent方法尝试拦截，否则不会拦截，直接分发给子View进行处理；
2. 接着，根据当前ViewGroup是否拦截触摸事件（变量intercepted的取值）来决定是否遍历子View来处理本次触摸事件；
* 如果确定拦截，则交由ViewGroup并调用其dispatchTouchEvent方法进行事件处理；
* 如果确定不拦截，则遍历子View并调用其dispatchTouchEvent进行事件处理，一旦被某个子View进行消费，那么将会更新TouchTarget；

## Android进程创建
* 进程创建：通过Socket跨进程通知zygote进程fork创建应用进程；
* 进程初始化：重定向日志、创建Java异常处理器、native层进行Binder线程池的创建；
* 进程启动：执行入口方法ActivityThread#main，依次完成主线程的消息队列的创建、ActivityThread实例的创建并调用其attach方法（Binder调用到system_server进程的AMS并对IApplication句柄进行绑定，之后Binder跨进程通知应用进程创建Application，然后继续后续的Activity的启动）、开启Looper；
* 冷启首帧渲染流程：Activity反射实例化->Activity#attach方法调用->创建PhoneWindow->Activity#onCreate方法调用->Activity#setContentView方法调用->创建DecorView->Activity#onStart方法调用->Activity#onResume方法调用->WindowManagerImpl#addView方法调用->创建ViewRootImpl实例->创建Choreographer实例->创建FrameDiaplayEventReceiver实例->ViewRootImpl#setView方法调用->ViewRootImpl#requestLayout方法调用->ViewRootImpl#scheduleTraversal方法调用；

## Android Activity启动
* 启动模式：standard（每次都会重新实例化）、singleTop（栈顶复用）、singleTask（栈内复用）、singleInstance（全局复用），以及各自的适用场景（结合DeepLink SDK的实现）；
* 生命周期：当前Activity的生命周期以及新Activity的生命周期，新Activity是如何一步步触发渲染的（反射实例化、attach方法并创建PhoneWindow、onCreate方法并创建DecorView、onResume方法之后addView、ViewRootImpl和Choreographer的实例化、ViewRootImpl的setView、ViewRootImpl的requestLayout、ViewRootImpl的scheduleTraversal（**插入同步屏障**）、Choreographer的postCallback、FrameDisplayEventReceivier的scheduleVsync）；
* 布局绘制：FrameDisplayEventReceivier的dispatchVsync方法会调用onVsync方法，之后向主线程抛了一个异步消息，异步消息会调用Choreographer的doFrame方法，doFrame方法会计算Vsync信号到达App进程之后经过多久才执行到doFrame方法（并用于计算丢帧），之后会依次处理Callback数组中的任务，其中CALLBACK_TRAVERSAL类型的任务会调用ViewRootImpl的doTraversal（**移除同步屏障**），会调用performTraversal方法，开始对新Activity的UI进行测量、布局以及绘制，最终将绘制指令等数据交由RenderThread进行渲染，最终通过Surface获取到的Buffer将帧数据交给SurfaceFlinger进程进行上屏显示；

# Android渲染流程与原理
[Android流畅度优化之Choreographer篇](https://github.com/HuberHan/TechnicalKnowledgeSystem/wiki/Android%E6%B5%81%E7%95%85%E5%BA%A6%E4%BC%98%E5%8C%96%E4%B9%8BChoreographer%E7%AF%87)

## Choreographer机制
* Choreographer的创建时机：Activity#onResume方法执行之后会调用ViewManager#addView方法，此时会创建ViewRootImpl实例，并且在ViewRootImpl的构造函数中创建Choreographer实例，Choreographer的构造函数中会实例化FrameDisplayEventReceiver对象，FrameDisplayEventReceiver负责调度（scheduleVsync方法）和接收Vsync（onVsync方法）信号；
* Choreographer和Activity之间的关系：Choreographer是线程单例的（通过ThreadLocal来实现），同时Choreographer依赖线程提供Looper实例，因此只有Looper线程才可以创建Choreographer实例，因此不是每个Activity实例的创建都会实例化Choreographer。**正常情况下，主线程会持有一个Choreographer实例，其他线程如果没有特殊处理是没有Choreographer实例的；**
* Choreographer的作用：在应用层和系统层之间充当中转站的角色，承上：通过CallbackQueue承接上层应用提交的各种类型的任务（包括INPUT、ANIMATION、TRAVERSAL、COMMIT）,启下通过持有FrameDisplayEventReceiver实例实现Vsync信号的调度和接收，在不断的调度和接收Vsync信号中，对不同的类型任务进行处理，有序完成每一帧内容的生产并刷新屏幕。
* Choreographer内部通过Callback数组来维护四种类型的任务，分别是INPUT、ANIMATION、TRAVERSAL、COMMIT，ANIMATION任务通过Choreographer的postFrameCallback方法进行提交，INPUT、TRAVERSAL类型的任务分别通过Choreographer的postCallback/postCallbackDelayed方法进行提交。
## 丢帧/FPS监控
* 方案一：通过Choreographer的postFrameCallback方法提交一个下次Vsync信号到达之后执行的回调，在回调中进行每一帧的耗时统计，基于每一帧的耗时判断当前是否出现掉帧的问题；通过统计每秒的Vsync信号数量来计算FPS；
* 方案二：通过Android API 24+的系统API（即FrameMetrics）来统计丢帧以及FPS，对应Window的addOnFrameMetricsAvailableListener方法来注册监听器；

# Android自定义View
## 针对测量、布局以及绘制需要注意的地方
* **自定义View的宽高包含自身的padding，不包含自身的margin**；
* 对于自定义的ViewGroup（即布局容器）来说，需要处理子View的margin（对应onMeasure方法）；
* 对于自定义的View（即具体视图）来说，需要处理wrap_content的情况（对应onMeasure方法），否则将无法实现仅包裹自身内容的效果； 
* 对于自定义的ViewGroup（即布局容器）来说，需要根据自身特点对子View的位置进行确定（对应onLayout方法）；
## 针对手势处理需要注意的地方
* 多指触控事件的处理

## 测量流程
* 触发前提：**只有调用了ViewRootImpl的requestLayout方法才会执行实际的测量工作**；
* **对于可见性为GONE的View，一般不会对其进行测量；**
* **如果测量缓存可用的话，不会对其进行再次测量；**
* 测量工作：对于ViewGroup来说是测量的分发、对于View来说是宽高的测量；
* 目标View的padding占用自身的空间，目标View的margin占用的是父容器的空间，因此，**目标View的宽高包含自身的padding，不包含自身的margin**；
* 测量规格的确定规则：对于目标View明确在LayoutParams中声明为具体值的情况，无论父容器施加的测量规格模式是什么，最终都是EXACTLY；MATCH_PARENT则与父容器的测量规格保持一致，WRAP_CONTENT则是AT_MOST;
* 目标View的宽高确定规则：默认的实现对MATCH_PARENT、WRAP_CONTENT以及具体值的处理都是一样的，取剩余的空间作为结果；
* **自定义View需要解决的问题**
1. 对于自定义ViewGroup来说，需要处理子View的margin；
2. 对于自定义View来说，需要处理wrap_content的情况，否则将无法实现仅包裹自身内容的效果； 

## 布局流程
* **对于可见性为GONE的View，一般不会对其进行布局，除非其布局发生变化；**
* 确定目标View在父容器中的位置，即mLeft、mTop、mRight以及mBottom等四个成员变量；
* 当确定了四个变量的值之后，调用setFrame方法完成最终的布局，此时目标View的宽高就确定了；

## 绘制流程
* **对于可见性不为VISIBLE的View，不会对其进行绘制；**
* **没有标记为dirty的View，不会对其进行绘制；**
* 硬件绘制流程：
首先，在ViewRootImpl的setView方法中初始化硬件绘制环境（包括ThreadedRenderer、RenderNode以及native层的RootRenderNode、CanvasContext其持有了渲染管线），之后在测量之后通过ViewRootImpl的relayoutWindow方法申请surface，当surface可用之后将其设置到native层的CanvasContext中，此时硬件渲染的准备工作已经全部完成，接下来就是遍历View树开始生成DisplayList，并将其设置到native层，之后同步到RenderThread，通过GPU对渲染命令进行处理，生成渲染数据。
对于每一个View的绘制主要按以下顺序进行：
1. 绘制背景
2. 绘制自身内容
3. 分发给子View进行绘制
4. 绘制前景或其他装饰
* 硬件绘制流程相比软件绘制流程来说存在以下不同点：
1. 硬件绘制在主线程主要负责记录绘制命令并同步绘制命令，而软件绘制则是在主线程完成绘制命令的处理，生成最终的数据；
2. 硬件绘制**通过RenderNode记录当前View是否需要重新构建DisplayList来减少不必要的绘制处理**，而**软件绘制则会对所有View重新进行绘制**；
3. 硬件绘制引入渲染线程降低主线程的压力，软件绘制则是在主线程完成所有的绘制命令处理；


## requestLayout和invalidate的区别
* requestLayout会将ViewRootImpl的mLayoutRequested变量置为true，Vsync信号接收到之后会进行测量、布局以及绘制；
* invalidate不会将ViewRootImpl的mLayoutRequested变量置为true，Vsync信号接收到之后只会绘制，不会进行测量和布局；

# Android通信机制
## [线程间通信机制：Handler机制](https://blog.csdn.net/boker_han/article/details/143387358?sharetype=blogdetail&sharerId=143387358&sharerefer=PC&sharesource=boker_han&spm=1011.2480.3001.8118)
* 组成以及作用：Handler（发送和处理消息）、Looper（获取消息以及线程的阻塞和环形）、MessageQueue（消息的存储）以及Message
* 线程的阻塞与唤醒：普通消息如果插入队头则唤醒线程，普通消息如果插入队列的中间或者尾部则不唤醒线程，插入异步消息时如果队头消息是同步屏障，则当待插入的异步消息是同步屏障之后的第一个异步消息时唤醒线程，否则不唤醒线程。
* 消息的插入（插入头部）：sendMessageAtTime、postAtTime
* 消息的分发处理以及IdleHandler：一次MessageQueue#next方法调用的过程中最多处理一次mIdleHandlers。
* 内存泄漏以及解决：匿名内部类换成静态内部类
* 同步屏障与异步消息：UI渲染机制

## 进程间通信机制：Binder机制
* 通信基础：每个应用进程所运行的虚拟地址空间都分为用户空间和内核空间，其中内核空间是不同应用进程之间所共享的，而这恰恰是Binder机制实现跨进程通信的关键。
* 关键组成：Binder驱动、ServiceManager进程、Client进程（BpBinder）以及Server进程（BBinder）
* 关键实现：Binder实体与Binder引用（句柄）之间的关系维护（binder_node）、应用进程的虚拟地址映射、Binder线程池以及请求线程管理、Binder死亡通知机制、todo队列
* ServiceManager进程
1. 功能：跨进程服务的注册与查询
2. 启动过程：首先打开binder驱动并通过mmap映射虚拟地址空间（128KB），接着将自身注册为binder的manager，最后通过bind_loop进入循环，处理后续其他进程发起的请求（服务的注册和查询）；
3. 
* 应用进程中的Binder初始化：全局单例的ProcessState实例化过程中，会打开binder驱动，并设置最大虚拟地址空间为1MB-8KB（通过mmap分配虚拟地址空间），最大线程数为15；
* Binder驱动
1. Binder高效内存操作：通过mmap将服务端进程的用户虚拟地址空间与内核虚拟地址空间映射到同一块物理地址空间上，实现客户端进程只需要通过一次内存拷贝copy_from_user即可完成数据的通信；
[Binder系列2—Binder Driver再探](http://gityuan.com/2015/11/02/binder-driver-2/)
2. Binder线程池管理：最多16个线程，相关的API包括：spawnPooledThread、joinThreadPool、
[进程的Binder线程池工作过程](http://gityuan.com/2016/10/29/binder-thread-pool/)


## 进程间通信机制：Socket

# 运行时与虚拟机
## 

## JNI机制



# 性能优化
## 启动速度优化

### 启动速度优化手段
* 将启动过程中关键的主线程消息进行提前处理，[Android流畅度优化之消息重排篇](https://github.com/HuberHan/TechnicalKnowledgeSystem/wiki/Android%E6%B5%81%E7%95%85%E5%BA%A6%E4%BC%98%E5%8C%96%E4%B9%8B%E6%B6%88%E6%81%AF%E9%87%8D%E6%8E%92%E7%AF%87)
* 将不必要的任务进行延迟加载，[一种 DelayLoad 的实现和原理](https://androidperformance.com/2015/12/29/Android%E5%BA%94%E7%94%A8%E5%90%AF%E5%8A%A8%E4%BC%98%E5%8C%96-%E4%B8%80%E7%A7%8DDelayLoad%E7%9A%84%E5%AE%9E%E7%8E%B0%E5%92%8C%E5%8E%9F%E7%90%86-%E4%B8%8B%E7%AF%87/)
* 

## 流畅度优化

### 渲染流程优化
> [Android 性能优化典范 - Understanding VSYNC](https://androidperformance.com/2015/04/19/Android-Performance-Patterns-3/)
* VSYNC信号用于解决设备的刷新率和应用的帧率之间不协调导致出现撕裂（刷新率小于帧率）或者跳帧（刷新率大于帧率）的问题；
> [Android 性能优化典范 - Profile GPU Rendering](https://androidperformance.com/2015/04/19/Android-Performance-Patterns-4/)
* 通过开发者工具中的Profile GPU Rendering发现渲染管线过度耗时的情况，定位卡顿或者丢帧的现场；
> [Matrix TraceCanary -- 初恋·卡顿](https://mp.weixin.qq.com/s?__biz=MzAwNDY1ODY2OQ==&mid=2649287054&idx=1&sn=40f1b9935c280547926fc5f799c0b9c2&chksm=8334cd0cb443441aad977bd462df6cafcb20ae55bf9d70c99a7b3045178c848a7e75b6e02aa1&mpshare=1&scene=1&srcid=#rd)
* 通过在编译器修改字节码进行方法的代码插桩，并将方法进行编码并对其方法的耗时信息进行编码存储，实现对卡顿现场信息的记录与还原；通过Choreographer的postFrameCallback方法来统计两帧之间的耗时，当耗时超过阈值时将之前记录的方法调用以及耗时信息进行处理并上报，用于还原卡顿现场并分析卡顿的具体原因。此外，还可以通过在每帧开始绘制前抛一个延时（5s）消息来监控ANR问题，当ANR发生时也可以通过记录的方法调用耗时信息进行分析解决。

### 过度绘制优化
> [Google对于过度绘制的视频讲解](https://androidperformance.com/2015/04/19/Android-Performance-Patterns-2/)
> [过度绘制 - 原理篇](https://androidperformance.com/2014/10/20/android-performance-optimization-overdraw-1/)
> [过渡绘制 - 实战篇](https://androidperformance.com/2015/01/13/android-performance-optimization-overdraw-2/)
* 过度绘制指的是在一帧画面的形成过程中，某个像素点出现多次绘制的问题（正常绘制时每个像素点只需绘制一次）；
* 过度绘制的常见原因：
1. 不同View的绘制区域出现重叠；
2. 重复背景的设置；
* 过度绘制的分析工具
1. 手机设置中的开发者选项中，打开「显示GPU过度绘制」选项；根据不同颜色找到过度绘制的区域，其中，蓝色表示1x过度绘制，绿色表示2x，浅红色表示3x，红色表示4x，不允许出现4x，出现3x的区域不能超过屏幕的1/4，最好是没有过度绘制，即区域的标识为原色；
* 过度绘制的优化实践
1. 移除不必要的背景
2. 按需裁剪View的绘制区域
* 过度绘制的相关源码实现：/frameworks/base/libs/hwui/OpenGLRenderer.cpp


## 功耗优化

# 稳定性
## 内存泄漏

## 内存溢出

## Crash

## ANR

# Android架构设计
## Jetpack MVVM

### Lifecycle[浅析Android Jetpack ACC之Lifecycle](https://blog.csdn.net/boker_han/article/details/146476067?sharetype=blogdetail&sharerId=146476067&sharerefer=PC&sharesource=boker_han&spm=1011.2480.3001.8118)
* 通过在Activity#onCreate方法中调用ReportFragment#injectIfNeededIn，针对不同API版本使用不同的方式监听生命周期的变化：
1. API 29及以上通过Activity#registerActivityLifecycleCallbacks直接注册回调来监听和分发生命周期；
2. API 29以下通过添加ReportFragment（空白Fragment）到Activity中来间接地监听和分发生命周期（Activity与Fragment之间的生命周期存在关联）；
* 通过LifecycleRegistry#handleLifecycleEvent将生命周期的变化分发给观察者；

### LiveData[浅析Android Jetpack ACC之LiveData](https://blog.csdn.net/boker_han/article/details/146499880?spm=1001.2014.3001.5502)
* 通过LifecycleRegistry#addObserver方法将观察者注册到Lifecycle中，实现Activity等组件的生命周期变化的自动同步；
* 数据变化的同步方式：通过LiveData#dispatchingValue主动同步数据变化到相关的观察者，或者当生命周期变化时自动调用LiveData#dispatchingValue方法来同步当前数据给相关的观察者；

### ViewModel[浅析Android Jetpack ACC之ViewModel](https://blog.csdn.net/boker_han/article/details/146530583?spm=1001.2014.3001.5502)
* ViewModel支持在屏幕旋转之后恢复之前的数据，主要是ViewModel是在旧Activity实例调用onDestroy方法之前会调用Activity#retainNonConfigurationInstances将ViewModelStore实例进行保存，并在新Activity实例创建之后通过Activity#attach方法（在Activity#onCreate方法调用之前）将ViewModelStore实例传递并赋值给新Activity实例继续使用，从而保证了ViewModel实例在横竖屏切换之后依旧能继续使用；
* ViewModel支持在同一个Activity下的不同Fragment之间进行共享，主要是

