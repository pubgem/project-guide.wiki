I am also thinking that the metaphor for pubgem looks like:

    cat < /dev/publisher/[imprint] >> /var/www/pubgem/bib/[imprint].bib

For example:

    cat < /dev/publisher/wiley >> /var/www/pubgem/bib/wiley.bib

In the case of spaces, we'll use a hyphen:

    cat < /dev/publisher/addison-wesley >> /var/www/pubgem/bib/addison-wesley.bib

More realistically, it will look like this:

    curl http://[publisher].com/feed.rss | rss_to_bibtex.py - >> /var/www/pubgem/bib/[publisher].bib

In the typical case of journals, it looks like:

    curl http://[publisher].com/feeds/[journal].rss | rss_to_bibtex.py - >> /var/www/pubgem/bib/[journal].bib