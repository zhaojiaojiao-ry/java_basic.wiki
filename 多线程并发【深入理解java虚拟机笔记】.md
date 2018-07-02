放在前面，一个非常认真的博主。https://github.com/CL0610/Java-concurrency

# java线程、工作内存、主内存
* 每个线程有独立的工作内存，保存了被该线程用到的变量的主内存副本拷贝，线程对变量的所有操作都在工作内存中进行，而不能直接操作主内存。不同的线程也无法直接访问对方工作内存中的变量，变量传递需要通过主内存完成。
* 主内存：主要对应java堆中的对象实例数据部分。对应于物理硬件的内存。
* 工作内存：主要对应vm栈中的部分区域。优先存储于寄存器和高速缓存中。

# java内存模型中的8种操作
1. lock：作用于主内存的变量，把一个变量标识成一个线程独占的状态。主lock。
2. unlock：作用于主内存的变量，把一个变量解锁，可以被其他线程占用。主unlock。
3. read：作用于主内存的变量，把变量值传给工作内存。主，主->工
4. load：作用于工作内存的变量，从主内存读变量，放到工作内存的副本中。工，写工作
5. use：作用于工作内存的变量，把工作内存中的变量值传给执行引擎使用。工，工->执行
6. assign：作用于工作内存的变量，把执行引擎接受到的值赋给工作内存的变量。工，执行->工
7. store：作用于工作内存的变量，把工作内存中一个变量值传到主内存中。工，工->主
8. write：作用于主内存，把store得到的变量写入主内存变量中。主，写主
read+load，store+write必须两两一起执行。

# volatile同步机制
1. volatile标识的变量，保证对所有线程的【可见性】，一旦一个线程修改了这个变量的值，其他线程自己可得知新值。use之前一定有load，read->load->use。只有assign之后才能store，assign+store+write。
2. 但是volatile仍旧【不能保证线程安全】。因为对volatile变量的操作不一定是原子性的，比如++操作。
3. volatile标识的变量，可以【关闭指令重排】。防止flag变量被提前赋值，但实际并未处理完，导致其他线程错误读取flag变量做出错误行为。保证对volatile标识变量赋值的指令前、后的指令集合执行时间不会错乱。

# synchronized同步机制
synchronized允许对一个变量执行lock、unlock。unlock之前必须将工作内存中变量同步到主内存。

# final同步机制
被final修饰的字段对所有成员可见。因为类成员属性final是在类加载的时候初始化赋值的？非类成员属性的变量赋值也是在构造函数中，只要一个类没有在构造函数返回前被其他线程持有了改对象的引用，那么构造完成，变量就是确定的，就不可修改了？

# 线程安全
当多个线程访问一个对象时，不用考虑这些线程在运行时环境下的调度和交替执行，也不需要进行额外的同步，或者在调用方进行任何其他的协调操作，调用这个对象的行为都可以获得正确的结果，那这个对象就是【线程安全】的。
## java数据分类
1. 不可变，如final
2. 绝对线程安全，不存在啊
3. 相对线程安全，如vector，读的时候没有加锁
4. 线程兼容，可以通过synchronized等操作达到安全，如arraylist
5. 线程对立，无论调用端采用怎样的方法都不能保证多线程并发使用
## 如何实现线程安全
### 互斥同步
1. synchronized：如果指定了对象参数，就lock这个对象；如果没有指定，就看修饰的是实例方法还是类方法，实例方法lock对象实例，类方法lock类的Class对象实例。不同线程不能同时lock一个对象，同一个线程可以lock多次同一个对象（会计数）。拿不到lock的线程会被阻塞等待。但阻塞再唤醒，比较heavy。jdk 1.6之后已经优化，现在仍是互斥同步的首选方案。
2. Reentrant lock：和synchronized类似。高级点有：等待可中断（可放弃等待）、可实现公平锁（按申请时间长短来决定释放后给谁用）、锁可以绑定多个条件（可以绑定多个Condition对象）。性能稳定。
3. 乐观并发，非阻塞，CAS（compare and swap）：前一条指令先获取变量V的当前值A。在修改变量V时，如果旧值是A，新值是B就修改，V=B；否则代表V已经被别人改过了，不操作。但是有个逻辑漏洞，即使旧值是A，也不能保证没有线程修改过V呀。。。增加版本号。
4. ThreadLocal：每个线程单独拥有一个对象实例，不存在线程安全问题。https://www.cnblogs.com/jasongj/p/8079718.html
5. 【是不是使用了synchronized就一定线程安全了？什么时候同时使用synchronized和volatile？】如果synchronized内部存在对flag赋值且可能存在指令重排，那么可能导致flag字段被提前赋值但实际应该在前面执行的指令还没执行完，此时为了禁止指令重排，为flag变量加上volatile标识。如果synchronized内部内逻辑不存在对flag赋值，就不用加volatile了。
6. volatile常用场景：1. 单独flag变量作为状态判断，用volatile；2. double check如单例模式，用synchronized加volatile。（单例模式为什么要synchronized加双重检查，假设线程1和2都经过了第一个instance为空的判断到达synchronized，线程1创建了instance，第二重检查是为了不让线程2重复instance创建；那为什么要用volatile，因为线程1在synchronized内部可能出现指令重排导致instance先赋值再初始化，这样线程3发现instance非空就直接用了错误的instance）。https://blog.csdn.net/chenchaofuck1/article/details/51702129

# 进程与线程
* 进程：资源分配的单元。
* 线程：执行调度的单元。属于同一个进程的多个线程可以共享进程资源，独立调度。

# spring框架下什么时候需要考虑多线程
如果定义的是单例bean，那么web服务器接收到的多个线程都会共享这个单例bean。如controller、dao。如果其中有成员变量，就需要考虑线程安全了。

# 多线程使用
相关接口和类有以下几种。

可执行任务 | 任务状态结果 | 任务执行器

Runnable | 无结果可获取 | Thread、Executor、ExecutorService

Callable | Future (通过ExecutorService.submit返回获得) | ExecutorService

FutureTask(实现了Runnbable和Future） | FutureTask本身 | Thread、Executor、ExecutorService 

* 继承关系从父到子是Executor、ExecutorService、AbstractExecutorService、ThreadPoolExecutor。Executor支持运行，ExecutorService可以获得运行返回、还提供了shutdown用来停止运行。ThreadPoolExecutor就是线程池了，线程池的成员属性主要包括任务队列和线程集合。
* 另有Executors类，作为这些类的工厂类，常用来返回ExecutorService实例，实际是ThreadPoolExecutor实例。