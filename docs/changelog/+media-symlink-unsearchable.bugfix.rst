Return a configured media directory that is a symlink into a directory the user cannot search when ``ensure_exists``
is set on Python 3.13 and older, instead of raising :class:`PermissionError`. Python 3.14 already returned the link.
