#daemonize

From the very warm and deep Averno comes this coward Daemon who runs away as quick as his Master.

You can use this decorator for listeners and so forth and don't worry to close the thread. Did I say I love this stuff?

    @daemonize
    def foo(bar):
        do_you_daemonic_things_here()

It returns the thread, so you can handle it however you want:

    >>> daemon = foo("my_bar")
    >>> type(daemon)
    <class 'threading.Thread'>

Like before, here is the code:

    from threading import Thread    
    def daemonize(function):
        '''
        Make a function run asyncronously in a parallel thread
        as a hell's Daemon.
        '''
        def inner(*args, **kwargs):
            class ThreadDeco(Thread):
                def run(self):
                    function(*args, **kwargs)
            t = ThreadDeco()
            t.setDaemon(True)
            t.start()
            return t
        return inner
        _daemonize.__name__ = function.__name__