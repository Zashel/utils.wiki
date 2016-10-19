#threadize

This decorator allows you to simplify the creation of a thread from a function. As easy as:

    @threadize
    def foo(bar):
        while True:
            some_stuff()
            if SPAM in fridge:
                break

It gives you the thread so you can join in whenever you've finished:

    >>> thread = foo("my_bar")
    >>> type(thread)
    <class 'threading.Thread'>
    >>> thread.join()

Don't forget to exit the infinite loop if you have done one. Either way it'll be block forever.

Here is the code, if you like it:

    from threading import Thread
    def threadize(function):
        '''
        Make a function run asyncronously in a parallel thread.
        '''
        def inner(*args, **kwargs):
            class ThreadDeco(Thread):
                def run(self):
                    function(*args, **kwargs)
            t = ThreadDeco()
            t.start()
            return t
        return inner
        _threadize.__name__ = function.__name__

 Remind me to talk to you about races.