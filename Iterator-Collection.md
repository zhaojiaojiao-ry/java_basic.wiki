# 【Iterator】接口
* 主要方法？next, hasNext。
* 为什么存在？抽象出了hasNext、next、remove、forEachRemaining等方法，将不同集合的遍历实现对客户端统一封装，客户端不用关心集合内部结构。每个集合有各自实现了Iterator接口的成员变量。因为这个成员变量的实现要关心集合内部结构，所以会定义成集合类的【内部类】。
Execise：MyListCollection、MyListIterator
 
# 【Iterable】接口
* 主要方法？iterator，返回一个实现了Iterator接口的对象。
* 集合类都实现了Collection接口，Collection接口继承了Iterable接口
* 为什么有了Iterator还要有Iterable，为什么Collection接口不是继承Iterator接口？为什么Collection继承Iterable，而不是把Iterable当做成员变量？
> 1. 如果Collection继承Iterator，那就要实现next和hasNext方法，那就要保存迭代器内部的下标比如cursor。这样1个collection集合就只能有1个cursor。而1个数据集合应该可以有多个迭代器才对。所以不满足需求。
> 2. 如果Collection继承Iterable，那就要实现iterator方法，每次调用iterator方法时时返回一个全新的Iterator对象，能满足1个数据集合可以有多个迭代器的需求。
> 3. 如果Collection有1个Iterator对象做成员变量，那1个数据集合只能有1个迭代器，不满足需求。如果有多个Iterator对象做成员变量，没有必要啊，数据集合和迭代器并不是组成部分的关联关系，不需要绑定的那么紧。
 
# 【Collection】接口
* 集合类都实现了Collection接口，Collection接口继承了Iterable接口。
* 为什么存在？在Iterable可迭代的操作上，集合增加了size、contains等通用操作。可迭代为什么从集合操作中单独封装出来，当然是因为除了集合还有别的人在用Iterable啊（以后再说吧）。
* Collection接口的继承树
> * AbstractCollection抽象类：Collection接口的一个简单实现，为了减少实现这个接口的成本，将可以通用的方法实现写好了，其他类只需要实现iterator和size方法就可以了。以后的Abstract开头的类都是类似的作用。
> * List接口
>> * AbstractList抽象类：继承AbstractCollection抽象类，存在原因和AbstractCollection类似，减少随机访问list的实现成本。
>>> * list的迭代器有fast-fail的特质：这是指，如果在iterator执行next、remove等操作时，发现list的size发生不期望的变化，那这些操作会抛出CocurrentModificationException，避免对list的错误操作。实现的方法是，list维护一个成员变量modTime记录list size变化的次数，iterator维护一个成员变量expectedModTime记录iterator期望的list size变化次数，每次操作时比较两者。
>>> * ArrayList实现类：继承AbstractList抽象类，数组实现，【非线程安全】。
>>> * AbstractSequentialList抽象类：继承AbstractList抽象类，减少顺序访问list的实现成本，和AbtractList抽象类相比，用list iterator实现了增删改查。
>>>> * LinkedList实现类：继承AbtractSequentiallist抽象类，实现List接口和Deque接口，链表实现，【非线程安全】。
>>> * Vector实现类：继承AbstractList抽象类，数组实现，【线程安全】但开销大。
>>>> * Stack实现类：继承Vector类，数组实现，【线程安全】。
>> * CopyOnWriteArrayList类：实现List接口，【线程安全】，数组实现。
>>> * 如何实现线程安全？读操作无锁可并行；写操作有锁不能并行，实现方式是创建底层数据副本，对副本数据写，然后再将数据引用指向副本数据。通过volatile保证写线程对底层数据的操作对读线程立即可见；因为读写操作的是不同的底层数据，所以不会像AbstractList那样触发ConcurrentModificationException。适合读多写少场景，因为复制底层数组占用内存高，无法保证非常实时。关于volatile：https://www.cnblogs.com/dolphin0520/p/3920373.html （有空再看）
> * Queue接口：单向队列，尾进头出，除了正常的三个操作add、remove、examine（add、remove、element方法）外，还提供了一组这三个操作（offer、poll、peek），前者失败返回exception，后者失败返回false（适合失败是normal的场景，如使用容量有限的queue时insert失败是normal）。
>> * AbstractQueue抽象类：继承AbstractCollection抽象类
>>> * PriorityQueue实现类：继承AbstractQueue抽象类。无限长度优先队列，基于priority heap实现。排序靠Comparator决定，如果没有指定就按对应数据类型默认的排序方法从小到大排序。
>>> * ConcurrentLinkedQueue实现类：继承AbstractQueue抽象类，实现Queue接口。基于链表。【线程安全】【非阻塞】。线程安全通过CAS无锁实现，什么是CAS？
>> * Deque接口：继承Queue接口。双向队列，头尾均可进出，常用操作add/remove/get/offer/poll/peek x First/Last
>>> * ArrayDeque实现类：继承AbstractCollection抽象类，实现Deque接口。基于数组实现，队列无大小限制。非线程安全。
>>> * ConcurrentLinkedDeque实现类：继承AbstractCollection抽象类，实现Deque接口。支持多线程访问的，基于链表的双头队列。【线程安全】【非阻塞】。
>> * BlockingQueue接口：继承Queue接口，阻塞队列是指支持再add遇到队列满或remove遇到队列空，不立刻返回，而是等待队列不满或不空再执行。4组模式，失败抛异常add/remove/element、失败返回值offer/poll/peek、阻塞线程直到成功put/take/无、阻塞线程指定限时offer/poll/无。不支持null元素。适用于生产者-消费者队列场景，生产者消费者都可以有多个。【线程安全】【阻塞】，【读写均加锁】。
>>> * ArrayBlockingQueue实现类：继承AbstractQueue抽象类，实现BlockingQueue。基于循环数组实现的定长阻塞队列，FIFO，对满数组put或对空数组take会阻塞。线程安全通过lock实现，阻塞通过condition的await/singal方法实现。
>>> * LinkedBlockingQueue实现类：继承AbstractQueue抽象类，实现BlockingQueue。基于链表实现的可选长度阻塞队列，FIFO，线程安全。
>>> * PriorityBlockingQueue实现类：继承AbstractQueue抽象类，实现BlockingQueue。
>>> * DelayQueue实现类：继承AbstractQueue抽象类，实现BlockingQueue。基于时间的延迟队列，队列中元素只有在达到delay时间设置时才能被take。队列头是超时最多的元素，如果没有超时元素则没有队列头。队列中元素类型要实现Delayed接口，实现getDelay方法。在DelayQueue实现中通过检查元素的getDelay方法返回，判断元素是否达到delay时间。
>>> * SynchronousQueue实现类：继承AbstractQueue抽象类，实现BlockingQueue。生产线程写入时如果没有消费线程读取，则阻塞写，当有消费者读取时，唤醒生产线程。消费线程阻塞同理。
>>> * BlockingDeque接口：继承BlockingQueue和Deque接口
>>>> * LinkedBlockDeque实现类：继承AbstractQueue抽象类，实现BlockingDeque接口。
>>> * TransferQueue接口：继承BlockingQueue接口。生产者可以被阻塞等待消费者来接受数据，也可以直接写入不阻塞。
>>>> * LinkedTransferQueue实现类：继承AbstractQueue抽象类，实现TransferQueue接口。
>> * ConcurrentLinkedQueue和LinkedBlockQueue的区别是什么？
>>> * 二者都是线程安全，允许多线程访问且不会有不确定的结果
>>> * 前者非阻塞，后者阻塞
>>> * ConcurrentLinkedQueue基于CAS算法实现；LinkedBlockQueue基于锁实现。前者效率更高。
>>> * ConcurrentLinkedQueue的size方法需要遍历链表开销大，且不能保证在遍历过程中没有新的读写，所以得到的size不保证准确；LinkedBlockQueue有属性size记录了size，可以直接返回。
> * Set接口：不重复元素，如果set中的元素是可修改的mutable且元素被修改导致equal属性发生变化那set的行为是不可预期的。
>> * AbstractSet抽象类：继承AbstractCollection抽象类，实现Set接口。
>>> * HashSet实现类：继承AbstractSet抽象类，实现Set接口。基于hashmap实现的set。非线程安全。不保证元素遍历顺序。会依次使用【hashCode】和【equals】方法来判断两个元素是否相同。【非线程安全】
>>>> * LinkedHashSet实现类：继承HashSet类，实现Set接口。基于hash table和双向链表实现的set。【非线程安全】。保证元素遍历顺序和初次插入顺序一致。
>>> * CopyOnWriteArraySet实现类：继承AbstractSet抽象类，实现Set接口。基于数组实现的set。【线程安全】。读开销小，写开销大因为需要copy数组副本。
>> * SortedSet接口：实现Set接口。元素有序的set，元素遍历是按照comparator定义从小到大，comparator的定义和equals要一致。
>>> * NavigableSet接口：继承SortedSet接口。支持返回查询元素的最match元素，如查询元素的lower、floor、ceiling、higher元素。
>>>> * TreeSet实现类：继承AbstractSet抽象类，实现NavigableSet接口。基于treemap实现的有序set。add、remove、contains操作时间复杂度log(n)。【非线程安全】。

