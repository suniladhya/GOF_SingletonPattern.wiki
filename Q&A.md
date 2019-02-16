Static class vs Singleton
https://www.codeproject.com/Articles/19207/log4net-XmlConfigurator-Simplified

* Static class is a concept where class will be defined with static keyword and all the members need to be strictly static

What you will prefer for sharing, static class or singleton pattern?
First of all both allows us to share, but I personally prefer singleton pattern because we can derive our singleton class from other interfaces and so get polymorphic feature.

Example: IPerson s=SingletonPerson.GetObject(PersonEnum.Male); //s is Male

: IPerson s=SingletonPerson.GetObject(PersonEnum.Female); //s is Female

Secondly Singleton class may contain some non-static members as well.
And most importantly we can control the life of a singleton object. It can be explicitly destroyed in between the application.

### Understanding Padlock?
* when a thread is requesting an instance, it will create a lock on the Padlock Object.
* As a result if any other thread is trying to access the padlock than, it won't be able to gain as it is held by another thread.


### What is the disadvantage of ThreadSafeSingletonPattern??
* Every time when a thread is trying to access the public property to create a instance,first thread will have created the instance, so the expression will evaluate to false)
* performance suffers as a lock is acquired every time the instance is requested
 
