**原则：**
1、**原子性**，主要为了解决:
   1>竞态条件
     如下代码,当两个线程同时调用getInstance方法时，如果线程调度恰好，可能会同时实例化两次，而不是只实例化一次。

    ((*class lazySingleton*))
    ((*{*))
	((*private Object instance=null;*))
	
	((*public Object getInstance()*))
	((*{*))
		((*if(instance==null)*))
		((*{*))
			((*return new Object();*))
		((*}*))
		((*return instance;*))
	((*}*))
    ((*}*))

可以采用多种方法去解决可变状态的变量，如：
1>、采用AtomicLong，AtomicInt等，因为他们本身就是一个原子变量。但是，当两个安全类之间又有引用时，依然会失效。

2、**加锁机制**
   1>、内置锁，synchornized 指锁代码块。尽量避免去锁服务接口，如果Servlet的DoPost和DoGet等，因为这会导致服务器性能大大降低。
此外，如果只是不区别地在方法级别加synchronized关键字，并不能确保一些符合操作是原子的。

   2>、重入，当子类继承父类时，子类和父类的同一方法都要加锁，简称重入锁。如果不加重入锁，则会陷入死锁。




**注意：**AtomicReference是替代引用对象的线程安全类。

