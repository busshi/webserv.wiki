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

The static member function `Logger::getTimestamp` returns the current timestamp. For example, given that current date is 2021/11/11 01:29 AM
the returned timestamp would be `[2021-11-11-01-29-00]`.

Below is an example of how it would typically be used:

```cpp
generalLogger << Logger::getTimestamp() << " Oh my dog something happened!\n"';
```