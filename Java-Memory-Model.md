# What is the Java memory model?

* References
    * [Java memory model - Jenkov](http://tutorials.jenkov.com/java-concurrency/java-memory-model.html)
    * [Primitives stored on heap - Stack Overflow](http://stackoverflow.com/questions/3646632/do-java-primitives-go-on-the-stack-or-the-heap)
    * [Stack and Heap in Java - JavaRevisited](http://javarevisited.blogspot.com/2013/01/difference-between-stack-and-heap-java.html)

## Java Memory Model
![Java thread stack and heap memory](http://tutorials.jenkov.com/images/java-concurrency/java-memory-model-1.png)

The JVM divides memory between **thread stacks** and the **heap**.

**What is a thread stack?**
* each thread has its own stack that consists of the following:
    * local variables
        * references to objects or the primitive data itself
    * each method on the call stack for that thread
* local primitive variables on the stack are only visible to the thread that owns it.
* local reference variables that point to objects on the heap are also only visible to the owning thread.

**What is the heap?**
* The heap contains all objects created by the application.
* Objects reside here regardless of which thread created them.
* Primitive member variables are stored on the heap, while local primitives are stored on the thread stack.
* Objects on the heap are visible to all threads.

![stack and heap references](http://tutorials.jenkov.com/images/java-concurrency/java-memory-model-3.png)

## Computer Hardware Memory

![Computer memory](http://tutorials.jenkov.com/images/java-concurrency/java-memory-model-4.png)

## The Java Memory Model and how it maps to Computer Hardware Memory
