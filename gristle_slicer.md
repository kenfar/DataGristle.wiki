gristle_slicer is a hybrid of the unix cut utility and Python slicing syntax.

The user can provide two types of criteria: inclusion and exclusion.  Inclusion is applied first, then exclusion second.   And criteria can be applied to columns as well as rows.

So, for example a typical and simple usage would be to get columns 0-5, 8,9, and 20-25 and 26-30 from the first and last 100 rows of a file.  This would be expressed like this:

    $ gristle_slicer sample.csv -c 0:26 -C 5:8, 10:20 -R 100:-100

This expression first includes (-c) a large range of columns (0 to 26), then it excludes (-C) two smaller ranges within it.  Finally, it implicitly includes all rows (no -r) but then exclude the first and last sets (-R).

For more examples of this tool in action see this [posting](http://www.ken-far.com/2013/03/gristle-slicer-of-architects-chairs-and.html).
