# Multithreading

A **thread** is an independent unit of execution created within the context of a process, they are basically sub-tasks of processes and if synchronized correctly can give the illusion that your application is performing everything at once.

**Multithreading** is a technique that allows for concurrent (simultaneous) execution of two or more parts of a program for maximum utilization of a CPU.

## Common Issues
- can create tough bugs to solve
- two threads can start reading and modifying the same data (**Race Conditions**). To avoid this use **locks**
- thread **starvation** and resource contention issues arise if many threads are trying to access a shared resource. To avoid this use **mutex**
- display issues can surface if threads are not coordinated correctly when displaying data
- **Deadlocks** happen when two or more threads aren’t able to make any progress because the resource required by the first thread is held by the second and the resource required by the second thread is held by the first. To prevent this avoid nested locks and unnecessary locks.
- **lLivelock** happens when two threads keep taking actions in response to the other thread instead of making any progress. The best analogy is to think of two persons trying to cross each other in a hallway. To avoid this if a thread can’t acquire a lock, it should release previously acquired locks to try again later.

**Concurrency** is the ability of your program to deal (not doing) with many things at once and is achieved through multithreading.

![](images/concurrency.jpg)

**Locks** are a synchronization technique used to limit access to a resource in an environment where there are many threads of execution. A good example of a lock is a **mutex**.

A **mutex** is used to guard shared data such as a linked-list, an array or any simple primitive type. A mutex allows only a single thread to access a resource.

### Multithread Example
```cpp
void print(int n, const std::string &str)  {
  std::string msg = std::to_string(n) + " : " + str;
  std::cout << msg  << std::endl;
}
 
int main() {
  std::vector<std::string> s = {
      "Carrots",
      "Onions",
      "Water",
      "Pasta"
  };
  std::vector<std::thread> threads;
 
  for (int i = 0; i < s.size(); i++) {
    threads.push_back(std::thread(print, i, s[i]));
  }
 
  for (auto &th : threads) {
    th.join();
  }
  return 0;
}
```

:warning: To compile use:
> g++ multithreading.cpp -lpthread -o multithreading && ./multithreading