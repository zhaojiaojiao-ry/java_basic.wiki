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

# 【Map】接口
一个map结构将keys映射成values。keys不允许重复，一个key至多映射成一个value。
* 提供3种视图：
> * Keys set 无重复：keySet方法，返回类型Set<K>，如果map的keys变化，这个keys set集合内容会跟着变化！
> * Values collection 可能重复：values方法，返回类型Collection<V>，如果map的values变化，这个values collection集合内容会跟着变化！
> * Key-value map：entrySet方法，返回类型Set<Map.Entry<K,V>>
* 注意：如果map中元素是可修改的类型，那么修改map中元素可能导致不可预期的结果。
 
# Map接口继承树
* Dictionary抽象类：是所有keys和values map结构的父类。非null的元素可以做key或value。1个key至多有1个value。key数据类型的equals方法用来判断2个key是否相同。【废弃】
* Map接口
> * Hashtable实现类：继承Dictionary抽象类，实现Map接口。key的数据类型必须实现hashCode和equals方法。有2个成员变量initial capacity和load factor。Initial capacity决定分桶数目，每个桶内可能有多个value顺序存储；load factor决定当hashtable达到多满的时候对其扩容。扩容时需要rehash，所以如果可以预估hash key的个数可以设定hashtable的初始容量为hash key最大个数*0.75向上取2的n次方。iterator具有fail-fast特性。Key value不允许null。【线程安全】
>> * 实现使用一个Entry<K,V>数组，Entry<K,V>包含key/value/hash/next（下一个Entry），是一个链表结点。
>> * 插入时，先计算key的hash值模capacity，得到Entry<K,V>。再沿着next链查看是否有key，如果有则覆盖，如果没有则在next链末尾插入。
> * AbstractMap抽象类
>> * HashMap实现类：继承AbstractMap抽象类，实现Map接口。基于hashtable实现Map接口。不保证遍历顺序。Get/put方法的时间复杂度O(1)，保证hash function将元素均匀分布到bucket中。hashmap是【非线程安全】的，尤其是在rehash的过程中。
>> * HashMap和Hashtable的区别？二者实现方式都是数组加链表。
>>> * HashMap：【非线程安全】，允许key value是null，默认初始化大小16，扩容*2，计算hash值用位运算，效率更高。
>>> * Hashtable：【线程安全】，不允许key value是null，默认初始化大小11，扩容*2+1，是奇数，这样hash更容易均匀。
>>> * 但如果要线程安全高并发，更推荐用ConcurrentHashMap，而不是Hashtable，为什么？
>>>> * Hashtable：【synchronized加锁】，是对hashtable对象加锁。
>>>> * ConcurrentHashMap：用到【segment】，将hashtable中的map bucket分成多个segment子map，lock加锁是对操作的segment对象加锁，只影响segment相关的key的写。
>>> * LinkedHashMap实现类：继承HashMap类，实现Map接口。在hashmap的基础上，使用链表保存key value插入顺序，用于遍历。【非线程安全】。
>> * EnumMap实现类：继承AbstractMap抽象类，key必须是Enum类型。遍历顺序是按照key在enum结构中的定义顺序。【线程不安全】
>> * IdentityHashMap实现类：用==而不是equals方法类判定两个key元素是否相同。违背了map的统一约定。【线程不安全】。
>> * == 和equals有什么不同？hashCode做什么用？https://blog.csdn.net/justloveyou_/article/details/52464440
>>> * ==：对基础数据类型（整型、浮点、布尔、字符），==比较的是数值；对引用类型（Integer、Float、Boolean、String、自定义对象），==比较的是引用的对象的内存地址，而非对象的数值。
>>> * equals：用于比较对象的内容是否一样，Object类的equals直接使用了==，大多数类都自己重写了equals，如String类的equals是看字符串内容是否一样而不是字符串对象地址是否一样。
>>> * hashCode：用于hashmap等类的内部调用，Object类的hashCode用了内存地址，大多数类自己重写了hashCode。两个对象如果equals返回true，则hashCode必须相同；如果hashCode不同，equals必须返回false。重写equals和hashCode时要使用一样的成员属性来计算。
>> * SortedMap接口：实现Map接口。遍历时key按照指定comparator排序。comparator的实现和equals的实现要一致。
>>> * NavigableMap接口：实现SortedMap接口
>>>> * TreeMap实现类：继承AbstractMap，实现NavigableMap接口。基于红黑树实现，常用操作log(n)开销。【非线程安全】。
>>>> * 红黑树
>>>>> * 一种二叉查找树（左子树<根<右子树），从根到叶的最长路径不超过最短路径的2倍-比较平衡。
>>>>> * 普通二叉查找树如果退化成链，时间代价是O(n)；红黑树保证了比较平衡，get/add/remove时间代价是O(logn)，遍历时间代价是O(n)。
>>>>> * 5个特性：1节点红或黑；2根是黑；3叶(最下层的null)是黑；4如果父是红，子都是黑；5对任意节点，其到叶（最下层null）的每条路径上有相同数目的黑。
>>>> * 如何实现比较：元素类型实现Comparable接口中的compareTo方法；或者，treemap对象构造时指定实现了Comparator接口的对象（实现compare方法）；如果两者都有则后者优先。
>>>> * Comparable接口与Comparator接口的区别？
>>>>> * Comparable接口：
>>>>>> * 只有一个方法compareTo。
>>>>>> * compareTo的实现方法应该和equals的实现方法一致。
>>>>>> * 实现了Comparable的数组或list可以用Arrays.sort或Collections.sort排序
>>>>>> * 用于【数据类内部来实现】，如果自定义的数据类型想用有序的集合类，就要实现Comparable接口了
>>>>> * Comparator接口：有2个方法compare、equals
>>>>>> * 用于【外部实现排序策略】，传给负责sort排序类使用。不用修改数据类所以当无法修改数据类的时候用comparator再合适不过了。
>>>> * ConcurrentNavigableMap接口：实现NavigableMap、ConcurrentMap接口
>>>>> *ConcurrentSkipListMap实现类
>> * 实现map排序的2种方法
>>> *Treemap
>>> *Hashmap=>ArrayList<Map.Entry<K,V>>=>Collections.sort(ArrayList, Comparator)=>此时的ArrayList就是key有序的了
>> *Collection和Collections的区别？
>>> *collection是接口，集合的上层接口
>>> *collections是包装类，包含对集合类操作的多个静态方法，如sort。arrays和collections类似，是对数组类操作的包装类。
>> * ConcurrentMap接口：实现Map接口。提供线程安全map。
>>> * ConcurrentHashMap实现类：继承AbstractMap抽象类，实现ConcurrentMap接口。【保证写线程安全，但读不block可能与写重叠】。
>>>> * 默认理想最高支持16个写线程并行，与segment数目相同。
>>>> * 基于Segment数组（数组大小决定并发级别）、Entry数组、Entry链表。
>>>> * Segment充当锁的角色，每个Segment可以守护对应的那部分hashmap。
>>>> * 读不需要加锁，因为Entry中的value是volatile标识的。写会对当前segment加锁，新节点写在链表头插入，删除节点要把节点在链表中前面的所有节点复制一遍。
>>>> * 读读这个啦：https://blog.csdn.net/justloveyou_/article/details/72783008