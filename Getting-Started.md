Caching is one of the easiest ways to improve program performance. The ugliest caching code usually lookes like this:  

```java
private Map<Key, Value> cache = new HashMap<Key, Value>();
public Value get(Key key) {
  Value v = cache.get(key);
  if (v == null) {
    v = longCalculations(key);
    cache.put(key, v);
  }
  return v;
}
private Value longCalculations(Key key) { /* time-consuming actions */ return value; }
```

This method has an advantage – it’s simple, but it has a lot of disadvantages:

- Code duplication: you have to write an extra method always and everywhere so it is easy to make a mistake while copy-pasting.
- It’s not thread-safe: synchronization is not always installed at once (in 90 % of cases synchronization is installed only after the first failure).
- Some people don't care about cleaning cache timely, as a result -  outdated caches, inconsistent numbers and failures
- Memory leaks: nobody limits cache of this kind so it grows with  time.
- This method is more difficult to use with primitive types (you'll get a lot of boxing/unboxing).
- What if null is legitimate value that longCalculations(key) could return? It would be recalled for such key again and again!

Fortunately now there's a framework which is devoid of these disadvantages. More than that, it is even simpler in use. The code above can be rewritten with the use of framework as this:

```java
@Cached
public Value get(Key key) { /* time-consuming ations right here */ return value; }
```

##How it works

The idea is similar to that of EJB container, which adds the code after the routines during instrumentation (that could also be done during class loading and compilation). Here’s what happens:
- All methods marked with @Cached are chosen for instrumentation.
- For each of these methods a field of type XXXYYYCache is added to the class.
- The code that initializes field from step 2 is added to constructor / static initialization section.
- Original method body is moved to generated accessory method.
- Original method is replaced with content that addresses all invocations to cache object from field generated at step 2.
- If the value is not found in cache, it would be calculated by invoking the method generated at step 4. 
Resources

##Resources
"Resource" is any external data which can affect calculated value (f.e. fields of some class and/or  DB tables). Resources serve for cache cleaning: the values, saved in cache, are depended on the resource’s data so changes in the resources must be resulted in its cleaning.

Resource is identificated by its name. Any line could be used as a name. It  is recommented to use some hierarchical form where parts of the name are devided by dots: "name.of.resource".

For indication of code sections which read/modify data the  resource uses MxResource class containing readStart()/readEnd() methods, which mark the resource reading, and writeStart()/writeEnd() methods which mark the resource record/

To receive MxResource instance write

```java
MxResourceFactory.getResource("resource.name"); 
```

The access to MxResource is recommended to realize in try/finally block (as with locks)

```java
resource.writeStart();
try {
  // некоторые манипуляции
} finally {
  resource.writeEnd();
}
```

There is @ResourceReader({"list","name","resourse"}) и @ResourceWriter("the same here") annotations for reducing the number of code.  Quite enough to mark with them the method which reads/changes the resource.

If the resource name begins with (#), then it is connected with instance – i.e. unique resources will be created for each instance. It is usefull to track the dependence of some data inside the object.

The scope of such resources is private, i.e. child class bound resources don’t depend on parent class resources even if their names coincide.

For iditification of cache dependence from resources the following annotation can be used

```java
 @ResourceDependency({"list","name","resourse"})
```

In this case after one of the mentioned resource modification ends, cache will be cleaned. If after the cache value calculation there is some reference to one of these caches being in modification condition, the process will wait for the end of the modification.

If there is a cache method in a stack at the begginig or the resource modification (i.e. the reference to cache has caused  the resource modification), then  ResourceModificationException will be thrown out

If cache metod is caused by the thread producing the resource modification causes, then ResourceModificationException will be thrown out 

##Automatic tracking of resource dependancy

Exept the @ResourceDependency annotation in mxcache there is one more way of dependency identification and cache cleaning: automatic detection

For  engagement  of the dependency  automatic detection  it is neseccary to put the  @TrackDependency annotation on cahe method.At that all the resources which were addressed by the method for value calculation will be automatically identified.

Tracking has got two modes of operation:
- static (if some resource was read in one of the copies during method’s value calculation, then after the modification of this resource all the copies cache would be cleaned)
- dynamic  (the dependency is calculated for each copy separately)
Statistic mode is usually used for a large number of copies class, dependencies of which are alike.

Dynamic tracking demands more resources.

Example:
```java
@TrackDependency(DependencyTracking.STATIC)
@Cached
public Value calculate(Key key) {
  ...
}
```

In Maxifier by default  copies  dependency tracking (DependencyTracking.INSTANCE) is used for all cache. There is no need to indicate anything alternatively.

##FAQ

Q. What this annotation can be used for?

A. Any method that has realization and returns the value can be cached. Thus the following can not be cached:
- abstract method
- native method
- interface method
- void method

The annotation is used for THIS ONLY method and does not apply to overriding methods and methods that invoke it

The method can have a random number of parameters  (or can’t have it at all). The methods parameters must realize correctly methods equals and hashCode (to put it in hash vocabulary) or can be primitive (int, float, etc.).

Cached methods with several parameters can have significantly worse productivity than methods with one parameter (although that can also depends on its realization)

By default cached methods are synchronized by Read-Write lock'у ( ordinary Lock is used beginning with 2.0.5 version)

---

Q. Can arrays be used as cache keys?

A. Yes. Arrays will be compared elementwise with the help of Arrays.equals, and hash will be calculated through Arrays.hashCode

---

Q. Can some parameter be ignored?

A. Yes. Use the annotation @Ignore  for this parameter. Ignoring  a parameter usually says of bad design. 

There are few default hashing strategies

- TObjectIdentityHashingStrategy – compares objects to referential equality;
- ArrayHashingStrategy -  compares arrays with the help of methods Arrays.deepEquals, Arrays.deepHashCode;
- XxxArrayHashingStrategy (Xxx – primitive name) -  compares arrays with the help of methods Arrays.equals, Arrays.hashCode;
- The cited strategies are used by default for arrays, and to indicate the strategy TObjectIdentityHashingStrategy simple annotation @IdentityHashing can be used.

```java
@Cached
Value cached(
  int[][] key1, // this key will be compared for equality content
  @IdentityHashing int[][] key2) // this key will be compared for referential equality
```

---

Q. What if I am not satisfied with standart keys hashCode and equals? (I want the cache to ignore case of String-keys)

A. With the @HashingStrategy annotation for each parameter of cache method, it can be used you strategy of hashing and Trove. These strategies must inherit from the corresponding class  TXxxHashingStrategy, where Xxx – is the name of primitive type or Object.

For reference types redefinition of method equals is allowed

---

Q. How to clean my cache?

A. The right way – is to organize the right work of  the resources so it would be cleaned automatically

There is another way – use methods  CacheFactory.getCleaner() for cleaning

```java
CacheFactory.getCleaner().clearCacheByClass(MyClassWithCaches.class); // cleans all copies cache of its class and all statistic cache of the class 
CacheFactory.getCleaner().clearCacheByInstance(instanceOfClassWithCaches); // cleans all caches of the transferred copy 
CacheFactory.getCleaner().clearCacheByAnnotation(MyAnnotation.class); // cleans  all caches with given annotation
```

You can also clean cache on purpose  by setting the app

```java
CacheFactory.getCleaner().clearCacheByGroup("group name"); // cleans all caches that have the indicated group
CacheFactory.getCleaner().clearCacheByTag("tag name"); // cleans all caches that have the transmitted tag in its tag list.
```

Example:
```java
@Cached(group = "DB", tags = "ClearWhenDBUpdated.someTable")
public Value someMethod(Key key) { 
  return executeSQL("SELECT * FROM someTable"); 
}
  
statement.executeUpdate("DELETE FROM someTable WHERE dt < '2012-04-03'");
CacheFactory.getCleaner().clearCacheByTag("ClearWhenDBUpdated.someTable");
```

More correct variant that prevents dirty read:

```java
MxResource someTable = MxResourceFactory.getResource("DB.someTable");
  
@Cached
public Value someMethod(Key key) { 
  someTable.readStart(); 
  try {
    return executeSQL("SELECT * FROM someTable"); 
  } finally {
    someTable.readEnd();
  }
}
  
someTable.writeStart();
try {
  statement.executeUpdate("DELETE FROM someTable WHERE dt < '2012-04-03'")) {
} finally {
  someTable.writeEnd(); // all dependant resources are cleared
}
```

The following variant is completely  analogical but is shorter:

```java
@Cached
@ResourceDependency("DB.someTable")
public Value someMethod(Key key) { 
  return executeSQL("SELECT * FROM someTable"); 
}
  
MxResource someTable = MxResourceFactory.getResource("DB.someTable");
someTable.writeStart();
try {
  statement.executeUpdate("DELETE FROM someTable WHERE dt < '2012-04-03'")) {
} finally {
  someTable.writeEnd(); // all dependant resources are cleared
}
```