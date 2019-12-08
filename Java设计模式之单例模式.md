### 单例模式

用来保证一个对象只能创建一个实例，并提供获取该实例的全局访问方法。所有构造器都被声明为私有，声明静态方法实现全局访问以获取单例实例。

### 单例模式的几种实现

1. 经典，线程不安全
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
2. 同步锁，线程安全（降低性能且累赘）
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
3. 饿汉式，线程安全（由类加载器保证），类加载时马上创建实例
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
4. 双重检查锁，线程安全（JDK1.5及之后版本），早期JVM的volatile实现会导致双重检查锁失效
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
5. 静态内部类，线程安全（由类加载器保证），类加载时不会马上创建实例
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
6. 枚举，单例模式的最优实现
```java
public enum EnumSingleton {
    INSTANCE;
}
```