## Log Format

Log is in the following format:

```
[2020-6-3 23:46:59.678] [module_name] [log_level] Some message
```

## Logger Creation

### Basic logger creation:

The module name is a unique identification for a certain logger, when you define multiple loggers with the same module name in  an application, they share the first initialized logger and write to the same log file.

```c++
auto logger = std::make_shared<cdcf::Logger>("module_name");
```

Logger initialize this way has not limit on its log file size.

```c++
auto logger = std::make_shared<cdcf::Logger>("actor_system", "/tmp/actor_system.log");
```

### Rotating logger creation:

When the max file size is reached, close the file, rename it, and create a new file, the number of new file that can be created is limited by the log file number.

The following example creates a rotating logger that has maximum log file size of 1024 bytes and allows 1 extra log file, when 1024 bytes are reached, the logger will rename actor_system.log  to actor_system.1.log and create a new actor_system.log, when the new actor_system.log is filled again, the same renaming happens and the old actor_system.1.log will be deleted, hence the ROTATING LOGGER.

```c++
auto logger = std::make_shared<cdcf::Logger>("actor_system", "/tmp/actor_system.log", 1024, 1);
```

## Logger Usage

### Log Level

The logger has the following log levels:

```
"trace", "debug", "info", "warning", "error", "critical", "off"
```

Use certain function like 'Info' to log in that level:

```c++
logger->Info("Hello World");
// [2020-6-3 23:46:59.678] [actor_system] [info] Hello World
```

To change log level of the logger:

```c++
logger->SetLevel("error");
// Now the logger will only write "error" and "critical" log
```

### Message Formatting

The logger use the [fmt](https://github.com/fmtlib/fmt) formatting library

```c++
logger->Debug("detect node {}:{} up.", "127.0.0.1", 55555);
// [2020-6-3 23:46:59.678] [actor_system] [debug] detect node 127.0.0.1:55555 up
```

### File Name and Line Number

Use the following form to add file name and line number to the log:

Note the first argument should be a (smart) pointer to the logger.

```c++
CDCF_LOGGER_DEBUG(logger, "a bug");
// [2020-6-3 23:46:59.678] [actor_system] [debug] /cdcf/logger.cc:32: a bug
```

