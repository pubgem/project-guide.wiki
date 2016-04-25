Consider this system in terms of UNIX file metaphors.  A publisher is like the inverse form of a printer.  In the same way that postscript may be piped to a printer:

    cat ~/test.ps > /dev/lp

we could imagine a printer spooler device that produced postscript rather than consumed it.

The file metaphor for pubgem looks like:

    cat < /dev/publisher/[imprint] >> /var/www/pubgem/bib/[imprint].bib

For example:

    cat < /dev/publisher/wiley >> /var/www/pubgem/bib/wiley.bib

In the case of spaces, we'll use a hyphen:

    cat < /dev/publisher/addison-wesley >> /var/www/pubgem/bib/addison-wesley.bib

More realistically, it will look like this:

    curl http://[publisher].com/feed.rss | rss_to_bibtex.py - >> /var/www/pubgem/bib/[publisher].bib

In the typical case of journals, it looks like:

    curl http://[publisher].com/feeds/[journal].rss | rss_to_bibtex.py - >> /var/www/pubgem/bib/[journal].bib