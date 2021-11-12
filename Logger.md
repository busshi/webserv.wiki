# Logger API

## Basic usage

In order for webserv to provide useful debug information, a `Logger` class is available. It can easily be used like so:

```cpp
Logger generalLogger("logdir", "logfile.txt");
int age = 42;

generalLogger << "This is some really useful information: I'm " << age << " years old";
```
This would output "This is some really useful information: I'm 42 years old" in a file at location `./logdir/logfile.txt`.

## Printing timestamp

The static member function `Logger::

