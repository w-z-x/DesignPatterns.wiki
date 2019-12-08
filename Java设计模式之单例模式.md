经典实现，线程不安全。
```java
public class ClassicSingleton {
    private static ClassicSingleton instance;

    private ClassicSingleton() {
    }

    public static ClassicSingleton getInstance() {
        if (instance == null) {
            instance = new ClassicSingleton();
        }
        return instance;
    }
}
```
同步getInstance实现，线程安全。但同步会降低性能，更严重的是只有第一次实例化时才需要同步，之后同步都是累赘。
```java
public class ThreadSafeClassicSingleton {
    private static ThreadSafeClassicSingleton instance;

    private ThreadSafeClassicSingleton() {
    }

    public static synchronized ThreadSafeClassicSingleton getInstance() {
        if (instance == null) {
            instance = new ThreadSafeClassicSingleton();
        }
        return instance;
    }
}
``` 
饿汉式
```java
public class EagerSingleton {
    private static EagerSingleton instance = new EagerSingleton();

    private EagerSingleton() {
    }

    public static EagerSingleton getInstance() {
        return instance;
    }
}
```
双重检查锁
```java
public class DoubleCheckedLockingSingleton {
    private static volatile DoubleCheckedLockingSingleton instance;

    private DoubleCheckedLockingSingleton() {
    }

    public static DoubleCheckedLockingSingleton getInstance() {
        if (instance == null) {
            synchronized (DoubleCheckedLockingSingleton.class) {
                if (instance == null) {
                    instance = new DoubleCheckedLockingSingleton();
                }
            }
        }
        return instance;
    }
}
```
静态内部类
```java
public class StaticInnerClassSingleton {
    private static class SingletonHolder {
        private static final StaticInnerClassSingleton instance = new StaticInnerClassSingleton();
    }

    private StaticInnerClassSingleton() {
    }

    public static StaticInnerClassSingleton getInstance() {
        return SingletonHolder.instance;
    }
}
```
枚举
```java
public enum EnumSingleton {
    INSTANCE;
}
```