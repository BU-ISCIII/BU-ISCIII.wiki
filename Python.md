## General Code Style

While you should follow the code style that's already there for files that you're modifying, the following are required for any new code.

### Indentation

Indent 4 spaces. No tabs.

Use blank lines between blocks to improve readability. Indentation is four spaces. Whatever you do, don't use tabs. For existing files, stay faithful to the existing indentation.

### Logging

Logging is an incredibly important feature of any application as it gives both programmers and people supporting the application key insight into what their systems are doing. Without proper logging we have no real idea as to why our applications fail and no real recourse for fixing these applications.


#### Logging Configuration File
Create a file named logging_config.ini in your application to configure the information in the logging file.

Example of logging file (logging_config.ini):
```
[loggers]
keys=root

[handlers]
keys=stream_handler

[formatters]
keys=formatter

[loggers]
keys=root

[handlers]
keys=logfile

[formatters]
keys=logfile_formatter

[logger_root]
level=DEBUG
handlers=logfile

[formatter_logfile_formatter]
format=%(asctime)s %(name)-12s %(levelname)-8s %(message)s

[handler_logfile]
class=handlers.RotatingFileHandler
level=NOTSET
## args(log_file_name, 'a', maxBytes , backupCount)
args=('/srv/taranis/testing.log','a',150,5)
formatter=logfile_formatter

```
Then use **logging.config.fileConfig()** in the code:
``` 
import logging
from logging.config import fileConfig
    def open_log (logger_name)
    fileConfig('logging_config.ini')
    logger = logging.getLogger(logger_name)
    return logger

``` 
* `print` statement should not be used unless exceptional cases to inform the user when it runs the code from console. 
* Write logging records everywhere with proper level and the information to debug the code.
* Use __name__ as the logger name, when the application and the logger code is in the same file. When the logger code is in a separate directory/file than the main application then use a logger name that identify the application.
* Capture exceptions and record them with traceback. It is always a good practice to record when something goes wrong, but it won’t be helpful if there is no traceback. You should capture exceptions and record them with traceback. By calling logger methods with exc_info=True parameter, traceback is dumped to the logger. 

Following is an example:

```
try:
    open('/path/to/does/not/exist', 'rb')
except (SystemExit, KeyboardInterrupt):
    raise
except Exception, e:
    logger.error('Failed to open file', exc_info=True)

```

* Use rotating file handler. 
* Setup a central log server when you have multiple servers





### Exception Handling Errors

Exceptions are a means of breaking out of the normal flow of control of a code block to handle errors or other exceptional conditions.

When designing exceptions, it's important to remember that they should be targeted both at humans and computers. That's why they should include an explicit message, and embed as much information as possible. 

That will help to debug and write resilient programs that can pivot their behaviour depending on the attributes of exception.

Silencing exceptions completely is to be considered as bad practice. 
You should **not** write code like that:

##### _Bad:_
```
try:
    do_something()
except Exception:
    # Whatever
    pass
```

Not having any kind of information in a program where an exception occurs is a nightmare to debug.

You should use the logging library. You can use the exc_info parameter to log a complete traceback when an exception occurs, which might help debugging on severe and unrecoverable failure:


##### _Good:_

```
try:
    do_something()
except Exception:
    logging.getLogger().error("Something bad happened", exc_info=True)
```

#### Exceptions must follow certain conditions:

* When an exception statement is written in the code this should be documented inside the function description help. Example:
      
```
def connect_to_next_port(self, minimum):
    """Connects to the next available port.

    Args:
      minimum: A port value greater or equal to 1024.
    Raises:
      ValueError: If the minimum port specified is less than 1024.
      ConnectionError: If no available port is found.
    Returns:
      The new minimum port.
    """
```
* Provide details about the error. This is extremely valuable to be able to log correctly errors or take further action and try to recover.
* Raise exceptions like this: `raise MyError('Error message')` or `raise MyError()`. Do not use the two-argument form `(raise MyError, 'Error message')`.
* Make use of built-in exception classes when it makes sense. For example, raise a `ValueError` if you were passed a negative number but were expecting a positive one. Do not use `assert` statements for validating argument values of a public API. `assert` is used to ensure internal correctness, not to enforce correct usage nor to indicate that some unexpected event occurred. If an exception is desired in the latter cases, use a raise statement.
* Libraries or packages may define their own exceptions. When doing so they must inherit from an existing exception class. Exception names should end in `Error` and should not introduce stutter `(foo.FooError)`.
* Never use catch-all `except`: statements, or `catch Exception` or `StandardError`, unless you are re-raising the exception or in the outermost block in your thread (and printing an error message). Python is very tolerant in this regard and except: will really catch everything including misspelled names, sys.exit() calls, Ctrl+C interrupts, unittest failures and all kinds of other exceptions that you simply don’t want to catch.
* Minimize the amount of code in a `try/except` block. The larger the body of the `try`, the more likely that an exception will be raised by a line of code that you didn’t expect to raise an exception. In those cases, the `try/except` block hides a real error.
* When capturing an exception, use `as` rather than a comma. For example:
```
try:
    file = open(filename)
except Exception as e:
    logging.getLogger().error("Something bad happened %s", e)
``` 
* Use the `finally` clause to execute code whether or not an exception is raised in the try block. This is often useful for cleanup, i.e., closing a file.






