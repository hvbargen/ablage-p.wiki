Processing LION/RION objects in the right way (or DB block containing such objects as I described recentyl) means to NOT extract the individual fields.
Instead, for optimal performance copying data should be avoided.

Consider applying a filter which decides which of the rows in a DB block match a given condition, or a security function which inspects network requests containing LION data and allows or denies access.

In both cases, we need to test the values inside the LION data, e,g, test if the "vendor" field matches "Sincl%".

Of course an an easy way is to extract the "vendor" field and use the string functions of your programming language to check if it matches.

But this involves copying data, and depending on the programming language, garbage collection etc.

An more efficient test would work directly with the string inside the LION object.

This is what I think about and what I'll elaborate in more detail... 