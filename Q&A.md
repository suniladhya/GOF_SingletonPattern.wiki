### Static class vs Singleton
* Static class is a concept where class will be defined with static keyword and all the members need to be strictly static

### What you will prefer for sharing, static class or singleton pattern?
* _First of all both allows us to share, but prefer singleton pattern because we can derive our singleton class from other interfaces and so get polymorphic feature._

Example: 
* IPerson s=SingletonPerson.GetObject(PersonEnum.Male); //s is Male
* IPerson s=SingletonPerson.GetObject(PersonEnum.Female); //s is Female

Secondly Singleton class may contain some non-static members as well.
And most importantly we can control the life of a singleton object. It can be explicitly destroyed in between the application.

### Lock Keyword
* Lock is the keyword in C# that will ensure one thread is executing a piece of code at one time. The lock keyword ensures that one thread does not enter a critical section of code while another thread is in that critical section. Lock is a keyword shortcut for acquiring a lock for the piece of code for only one thread
* [More on Locking](https://www.c-sharpcorner.com/UploadFile/de41d6/monitor-and-lock-in-C-Sharp/)

### Understanding Padlock?
* when a thread is requesting an instance, it will create a lock on the Padlock Object.
* As a result if any other thread is trying to access the padlock than, it won't be able to gain as it is held by another thread.


### What is the disadvantage of ThreadSafeSingletonPattern??
* Every time when a thread is trying to access the public property to create a instance,first thread will have created the instance, so the expression will evaluate to false)
* performance suffers as a lock is acquired every time the instance is requested
 
