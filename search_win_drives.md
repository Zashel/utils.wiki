#search_win_drives

Just for Windows.

This function gives you the full path of a drive with a given folder or tree. Easy to use and create, you can find so many variants in the Internet. I find it very useful. Given a foo/bar in the root of a path which drive you don't know you can access it with:

    >>> my_lost_path = search_win_drive(r"foo\bar")
    >>> my_lost_path
    'A:\\foo\\bar'

_Do you still use 3.5" drives?_

And here is the initial code uploaded, if you want to copy-paste:

    import os
    class PathError(Exception):
        pass
    def search_win_drive(path):
        '''
        Searches for a drive in a windows machine given a path to 
        look for from root.
        Returns the full path with the given path or raises
        PathError if not found.
        '''
        drives = "ACBCDEFGHIJKLMNOPQRSTUVWXYZ"
        for drive in drives:
            full_path = r"{}:\{}".format(drive, path)
            if os.path.exists(full_path):
                return full_path
        else:
            raise PathError