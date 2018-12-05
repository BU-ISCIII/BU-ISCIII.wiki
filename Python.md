## General Code Style

While you should follow the code style that's already there for files that you're modifying, the following are required for any new code.

### Indentation

Indent 4 spaces. No tabs.

Use blank lines between blocks to improve readability. Indentation is four spaces. Whatever you do, don't use tabs. For existing files, stay faithful to the existing indentation.

### Catching and logging

When designing exceptions, it's important to remember that they should be targeted both at humans and computers. That's why they should include an explicit message, and embed as much information as possible. 

That will help to debug and write resilient programs that can pivot their behaviour depending on the attributes of exception, as seen above.

Also, silencing exceptions completely is to be considered as bad practice. 
You should **not** write code like that:

`try:
    do_something()
except Exception:
    # Whatever
    pass
`



