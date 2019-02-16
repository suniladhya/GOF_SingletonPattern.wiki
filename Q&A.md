Static class vs Singleton
https://www.codeproject.com/Articles/19207/log4net-XmlConfigurator-Simplified

* Static class is a concept where class will be defined with static keyword and all the members need to be strictly static

What you will prefer for sharing, static class or singleton pattern?
First of all both allows us to share, but I personally prefer singleton pattern because we can derive our singleton class from other interfaces and so get polymorphic feature.

Example: IPerson s=SingletonPerson.GetObject(PersonEnum.Male); //s is Male

: IPerson s=SingletonPerson.GetObject(PersonEnum.Female); //s is Female

Secondly Singleton class may contain some non-static members as well.
And most importantly we can control the life of a singleton object. It can be explicitly destroyed in between the application.

 
