# Portability Pointers

Some hints, tips, and things I've discovered in my efforts to write portable code in the 21st century.

## The First Rule of Portability is: Nothing is Portable

While it sounds like hyperbole (I mean, after all, this *is* the 21st century!  ...Right?), the fact of the matter is, virtually nothing is portable.  Ok, ok, maybe not _nothing_, but if you need to use it in your program, or to build your program, or to test your program, chances are it ain't portable.  And I'm just talking POSIX-oid platforms here.  To wit:

## sed: Not Portable

So you want to use something like `sed -r -n 's/^.*([0-9]+\.[0-9]+\.[0-9]+).*$/\1/p'` to extract the version of some program in your Makefile and put it into a variable?  Well I hope you like walled gardens, because that, my friend, is NON-PORTABLE!  Works fine on Linux and Cygwin, luring you in with its false sense of security, then BAM, it totally collapses on a *BSD or OSX system.  And the worst part about it is, the problem is not what you think: the backref is totally fine.

It's the `-r`.  Meaning "use extended regular expressions instead of the 'basic' regexes that nobody would ever use because they make an already impossible-to-read expression even less possible to read, if that's even possible", at least to [GNU `sed`](http://www.gnu.org/software/sed/).

Yep, in the year 200-ought-16, 21st century, [extended regular expressions are not portable](http://pubs.opengroup.org/onlinepubs/9699919799/utilities/sed.html):

> Regular Expressions in sed
> 
> The sed utility shall support the BREs [Basic Regular Expressions] described in XBD Basic Regular Expressions,[...]

Well, at least not in `sed` anyway.  Thanks [Open Group Base Specifications Issue 7](http://pubs.opengroup.org/onlinepubs/9699919799/).  If that is your real name.

### sed Portability Options

"So what do we do Gary!?!?!??!?", you ask?  Well, you only have three options:

1. Learn to read and write Basic Regular Expressions

    This is what Open Group would have you do.  Yep, me neither, I only list it for completeness.

2. Do `autoconf`'s job for it, and write an `M4` macro to find an installed `sed`, then determine the correct command-line param... and I lost you at `M4`.  No prob, this next one is what I do currently:

3. Cheat: Use `sed -E`

Fun fact: GNU `sed` accepts `-E` as a synonym for `-r`.  It's not in the `--help`, nor `man` page, but it's there and it works - on at least the Linuxes, Cygwins, PC-BSDs (FreeBSDs), and even OSXs I've tried.  Number 3 for the win!  You.  Are.  Welcome!

... most definitely more to come ...