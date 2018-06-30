# jvm内存构成
1. 线程私有区域
* 程序计数寄存器program counter register：保存【指令执行地址】，占用内存很小。
* 虚拟机栈vm stack：生命周期和线程一样，线程退出时释放，【不存在垃圾收集问题】。每个【JAVA方法执行】时都会创建栈帧然后入栈入栈，执行完会出栈，【栈帧】中保存了java方法中的局部变量等。如果超过栈深度限制会抛出StackOverflowError，如果栈可以扩展但内存不足会抛出OutOfMemeoryError。
* 本地方法栈native method stack：和vm stack类似。只是vm stack保存java方法服务，native method stack保存【native方法】服务。
2. 多线程共享区域
* java堆java heap：保存对象实例、数组。这部分是【垃圾管理器主要负责的部分】。，也叫GC（garbage collectin） Heap。
* 方法取method area：保存类信息、常量、静态变量等。内部包含runtime constant pool，保存字符量、符号引用。垃圾回收在这部分比较少见。

除了jvm内存外，还有一部分直接内存direct memory属于主机内存，是可以使用native函数库直接分配的内存。

# 对象创建过程
1. 语句new Student()。
2. 到runtime constant pool查看Student这个符号引用。
3. Student类是否被加载过？如果没有，执行【类加载】；如果有，执行【对象创建】。
## 【对象创建】
### 创建过程-jvm相关
1. 在java堆中分配内存（内存大小在加载类完成后就确定了），分配内存时如何保证线程安全？CAS（compare and swap）通过版本号比较确认当前这次分配是否是最新的，如果不是就要重试，保证分配的原子性；为每个线程分配独立的堆内存空间thread local allocation buffer。
2. 内存初始化为零值。
3. 设置对象头，保存对象所属类的实例、对象hashcode等信息。
### 对象堆内存
1. 对象头：保存类型指针、分代年龄等。
2. 实例数据：从父类继承的和自身定义的字段数据。
3. 对齐填充：填充为8字节整数倍。
