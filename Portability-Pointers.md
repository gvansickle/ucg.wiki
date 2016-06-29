# Portability Pointers

Some hints, tips, and things I've discovered in my efforts to write portable code in the 21st century.

## The First Rule of Portability is: Nothing is Portable

While it sounds like hyperbole (I mean, after all, this *is* the 21st century!  ...Right?), the fact of the matter is, virtually nothing is portable.  Ok, ok, maybe not _nothing_, but if you need to use it in your program, or to build your program, or to test your program, chances are it ain't portable.  And I'm just talking POSIX-oid platforms here.  To wit:

## sed: Not Portable

So you want to use something like `sed -r -n 's/^.*([0-9]+\.[0-9]+\.[0-9]+).*$/\1/p'` to extract the version of some program in your Makefile and put it into a variable?  Well I hope you like walled gardens, because that, my friend, is NON-PORTABLE!  Works fine on Linux and Cygwin, luring you in with its false sense of security, then BAM, it totally collapses on a *BSD or OSX system.  And the worst part about it is, the problem is not what you think: the backref is fine.

It's the `-r`.

Yep, in the year 200-ought-16, 21st century, extended regular expressions are not portable.

