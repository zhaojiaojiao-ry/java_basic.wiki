# 【Map】接口
一个map结构将keys映射成values。keys不允许重复，一个key至多映射成一个value。
提供3种视图：
	•	Keys set 无重复：keySet方法，返回类型Set<K>，如果map的keys变化，这个keys set集合内容会跟着变化！
	•	Values collection 可能重复：values方法，返回类型Collection<V>，如果map的values变化，这个values collection集合内容会跟着变化！
	•	Key-value map：entrySet方法，返回类型Set<Map.Entry<K,V>>
注意如果map中元素是可修改的，那么修改map中元素可能导致不可预期的结果
 
Map接口继承树
Dictionary抽象类：是所有keys和values map结构的父类。非null的元素可以做key或value。1个key至多有1个value。key数据类型的equals方法用来判断2个key是否相同。
Map接口
	•	Hashtable实现类：继承Dictionary抽象类，实现Map接口。key的数据类型必须实现hashCode和equals方法。有2个成员变量initial capacity和load factor。Initial capacity决定分桶数目，每个桶内可能有多个value顺序存储；load factor决定当hashtable达到多满的时候对其扩容。扩容时需要rehash，所以如果可以预估hash key的个数可以设定hashtable的初始容量为hash key最大个数*0.75向上取2的n次方。iterator具有fail-fast特性。Key value不允许null。
	◦	实现使用一个Entry<K,V>数组，Entry<K,V>包含key/value/hash/next（下一个Entry），是一个链表结点。
	◦	插入时，先计算key的hash值模capacity，得到Entry<K,V>。再沿着next链查看是否有key，如果有则覆盖，如果没有则在next链末尾插入。
	•	AbstractMap抽象类
	◦	HashMap实现类：继承AbstractMap抽象类，实现Map接口。基于hashtable实现Map接口。不保证遍历顺序。Get/put方法的时间复杂度O(1)，保证hash function将元素均匀分布到bucket中。
	•	hashmap是非线程安全的，尤其是在rehash的过程中
	•	HashMap和Hashtable的区别？二者实现方式都是数组加链表。
	▪	hashmap：非线程安全，允许key value是null，默认初始化大小16，扩容*2，计算hash值用位运算，效率更高。
	▪	hashtable：线程安全，不允许key value是null，默认初始化大小11，扩容*2+1，是奇数，这样hash更容易均匀。
	•	但如果要线程安全高并发，更推荐用ConcurrentHashMap，而不是Hashtable，为什么？
	▪	hashtable：synchronized加锁，是对hashtable对象加锁
	▪	concurrenthashmap：用到segment，将hashtable中的map分成多个segment，lock加锁，是对操作的segment对象加锁，只影响segment相关的key的写。
	•	LinkedHashMap实现类：继承HashMap类，实现Map接口。在hashmap的基础上，使用链表保存key value插入顺序，用于遍历。非线程安全。
	◦	EnumMap实现类：继承AbstractMap抽象类，key必须是Enum类型。遍历顺序是按照key在enum结构中的定义顺序。
	◦	IdentityHashMap实现类：用==而不是equals方法类判定两个key元素是否相同。违背了map的统一约定。线层不安全。
	•	== 和equals有什么不同？hashCode做什么用？https://blog.csdn.net/justloveyou_/article/details/52464440
	▪	==：对基础数据类型（整型、浮点、布尔、字符），==比较的是数值；对引用类型（Integer、Float、Boolean、String、自定义对象），==比较的是引用的对象的内存地址，而非对象的数值。
	▪	equals：用于比较对象的内容是否一样。虽然Object类的equals直接使用了==，但大多数类都自己重写了equals，如String类的equals是看字符串内容是否一样而不是字符串对象地址是否一样。
	▪	hashCode：用于hashmap等类的内部调用，Object类的hashCode用了内存地址。大多数类自己重写了hashCode。两个对象如果equals返回true，则hashCode必须相同；如果hashCode不同，equals必须返回false。重写equals和hashCode时要使用一样的成员属性来计算。
	•	SortedMap接口：实现Map接口。遍历时key按照指定comparator排序。comparator的实现和equals的实现要一致。
	◦	NavigableMap接口：实现SortedMap接口
	•	TreeMap实现类：继承AbstractMap，实现NavigableMap接口。基于红黑树实现，常用操作log(n)开销。非线程安全。
	▪	红黑树
	•	一种二叉查找树（左子树<根<右子树），从根到叶的最长路径不超过最短路径的2倍-比较平衡。
	•	普通二叉查找树如果退化成链，时间代价是O(n)；红黑树保证了比较平衡，get/add/remove时间代价是O(logn)，遍历时间代价是O(n)。
	•	5个特性：1节点红或黑；2根是黑；3叶(最下层的null)是黑；4如果父是红，子都是黑；5对任意节点，其到叶（最下层null）的每条路径上有相同数目的黑。
	▪	如何实现比较：元素类型实现Comparable接口中的compareTo方法；或者，treemap对象构造时指定实现了Comparator接口的对象（实现compare方法）；如果两者都有则后者优先。
	▪	Comparable接口与Comparator接口的区别？
	•	Comparable接口：只有一个方法compareTo。
	•	compareTo的实现方法应该和equals的实现方法一致。
	•	实现了Comparable的数组或list可以用Arrays.sort或Collections.sort排序
	•	用于数据类内部来实现，如果自定义的数据类型想用有序的集合类，就要实现Comparable接口了
	•	Comparator接口：有2个方法compare、equals
	•	用于外部实现排序策略，传给负责sort排序类使用。不用修改数据类。
	•	ConcurrentNavigableMap接口：实现NavigableMap、ConcurrentMap接口
	▪	ConcurrentSkipListMap实现类
	◦	实现map排序的2种方法
	•	Treemap
	•	Hashmap=>ArrayList<Map.Entry<K,V>>=>Collections.sort(ArrayList, Comparator)=>此时的ArrayList就是key有序的了
	•	Collection和Collections的区别？
	▪	collection是接口，集合的上层接口
	▪	collections是包装类，包含对集合类操作的多个静态方法，如sort。arrays和collections类似，是对数组类操作的包装类。
	•	ConcurrentMap接口：实现Map接口。提供线程安全map。
	◦	ConcurrentHashMap实现类：继承AbstractMap抽象类，实现ConcurrentMap接口。保证写线程安全，但读不block可能与写重叠。
	•	默认理想最高支持16个写线程并行。
	•	基于Segment数组（数组大小决定并发级别）、Entry数组、Entry链表。
	•	Segment充当锁的角色，每个Segment可以守护对应的那部分hashmap。
	•	读不需要加锁，因为Entry中的value是volatile标识的。写会对当前segment加锁，新节点写在链表头插入，删除节点要把节点在链表中前面的所有节点复制一遍。
	•	读读这个啦：https://blog.csdn.net/justloveyou_/article/details/72783008
 
 
