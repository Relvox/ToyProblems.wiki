The problem: we have two or more interacting actors that need to communicate and affect each other, at the same time.

## Toy example
1. Android application that plays music
2. Native library that performs algorithms

Android app initializes the native library, which then proceeds to work in its own thread.

When music events happen (e.g. start, stop) the app must notify the library. When the library wants to show messages on screen, it must notify the app.

Constraints:
1. App notifications sent to the library must be handled on the library's main thread (started earlier by itself).

## The easy solution: Variables and locks
At the beginning there's usually a single type of notification that the app can send the library, in this case: music started playing or it has stopped. This can easily be modeled as a single boolean. Solution:

1. Add a variable `music_playing` in the library, and a `mutex`.
2. When we want to change the value from the app, we take a lock on the mutex.
3. When we want to read it in the native library, in every loop of something, we also take a lock on the mutex.

When we want to add notifications, we can add state variables in the library. This quickly leads to trouble.

Advantages:
1. Easy to implement for a single/dual type.
2. Easy to understand where and when a value is changed.

Disadvantages:
1. Easy to dead lock.
2. Easy to create data races.
3. Doesn't scale well.

The three disadvantages are fundamental, lying at the core of this approach.

## The other solution: Queue
Once there are a few notifications, it is much more worthwhile to have a uniform method of passing them on to the library. This can be done with a thread-safe queue:

1. Add a thread-safe queue in the library.
2. When we to add a notification from the app, put it in the queue.
3. When we want to read notifications in the library, in a loop, get them from the queue.

Advantages:
1. No dead locks.
2. No data races.
3. Scales well.
4. Easy to add uniform actions, e.g. logging.
5. Easy to add multiple producers and consumers (given an appropriate queue library).

Disadvantages:
1. Must have a good queue library. Not always available.
2. Learning curve of particular library.
3. Almost always includes importing external code.
4. Standard debuggers aren't as helpful. For example, can't always put a watch to breakpoint on type of event, in contrast to breakpoint on lines interacting with a value.
5. Harder to reason about when values change.

These disadvantages can be mitigated.

1. Good library: for every language we work with other time, we must take care to get familiar with a single good queue library. For example, python has `Queue.Queue` out of the box which works very well for basically all use cases except large bandwidth numerical data. C++ has one in folly (Facebook's library), and there's moodycamel. Every language has one.
2. Learning curve: see (1).
3. Importing external code: So what. Get used to it.
4. Debugging: This can be mitigated by adding data to the queued objects, such as origin, timestamp, etc. As for breakpoints, we must take care to get familiar with the native debuggers of our environment. Even in gdb it's possible to write watches that check conditions written in python.
5. When do values change: When programming concurrent actors, we must take care to *not* think of single values. This illusion of a value that we can change is the root cause of dead locks and data races in the first approach.

## Discussion

Working at a company for a while I have noticed that colleagues reach for the queue in python more often than in C++. I am certain this is related to the availability and ease-of-use of a good queue library. Also, debugging in python has less of a learning curve than debugging native code (e.g. with gdb). It also easier to use a queue in a dynamic language than in a language that isn't dynamic __and__ doesn't have algebraic types. C++, without adding external libraries or using recent standards (i.e. C++17), is such a language.

It might be worthwhile to maintain a table that records, for each programming language we work in, a good queue library and the relevant knowledge on best practices of usage and debugging.

### Queue in Python
The standard library includes the `queue.Queue` class. It can hold anything pickleable. Just put anything you want in there, and read on the other side. You can use `singledispatch` to dispatch based on type, or use a dictionary on the type name or simply a string you put in.

### Queue in C++
There are a few implementations around. I think the major issue is the polymorphism of what we store in the queue. All solutions involve some type-erasure. Here are a few in decreasing order of erasure:

1. Algebraic Types - use `std::variant` or something similar, encompassing all possible types that can be used in notifications.
2. Visitor pattern - create a "notifiable" interface for types that can be called with all notification types; create a base interface for notifications that includes a "notify" function that takes a "notifiable" object; use the visitor pattern by letting the "notifiable" call the notification's "notify" method on itself (the "notifiable"), which then calls the appropriate function with argument type deduction.
3. Serialize notifications to a common denominator, e.g. strings, json. For example, store pairs of strings `(name, data)` in the queue.
4. Down cast to `void*` - save an enum/int representing the type and a `void*` pointing to the value. Upcast back when reading from the queue.

Each of these has upsides and downsides. The learning curve generally reduces as we go down the list - `void*` is much easier to handle than `std::variant` when starting out. On the other hand, the scalability goes in the opposite direction - it will be much easier to shoot yourself in the foot with `void*` than with `std::variant`.

One reflections hit C++, maybe in 2023, these solutions can be made much cleaner. Finger crossed!