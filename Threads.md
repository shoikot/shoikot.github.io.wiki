### Process
A process is a self contained execution environment and it can be seen as a program or application. However a program itself contains multiple processes inside it. Java runtime environment runs as a single process which contains different classes and programs as processes.

### Thread
Thread can be called lightweight process. Thread requires less resources to create and exists in the process, thread shares the process resources.Every java application has at least one thread – **main thread.** Although there are so many other java threads running in background like memory management, system management, signal processing etc. But from application point of view – main is the first java thread and we can create multiple threads from it.

### Multithreading 
Multithreading refers to two or more threads executing concurrently in a single program. A computer single core processor can execute only one thread at a time and time slicing is the OS feature to share processor time between different processes and threads.

### Java Thread Benefits
1. Java Threads are lightweight compared to processes, it takes less time and resource to create a thread.
1. Threads share their parent process data and code
1. Context switching between threads is usually less expensive than between processes.
1. Thread intercommunication is relatively easy than process communication.

**Java provides two ways to create a thread programmatically.**

* Implementing the java.lang.Runnable interface.
* Extending the java.lang.Thread class.

### Java Thread Example – implementing Runnable interface

To make a class `runnable`, we can implement `java.lang.Runnable` interface and provide implementation in public void `run()` method. To use this class as Thread, we need to create a Thread object by passing object of this `runnable` class and then call `start()` method to execute the `run()` method in a separate thread.

```
public class HeavyWorkRunnable implements Runnable {

    @Override
    public void run() {
        System.out.println("Doing heavy processing - START "+Thread.currentThread().getName());
        try {
            Thread.sleep(1000);
            //Get database connection, delete unused data from DB
            doDBProcessing();
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
        System.out.println("Doing heavy processing - END "+Thread.currentThread().getName());
    }

    private void doDBProcessing() throws InterruptedException {
        Thread.sleep(5000);
    }

}
```