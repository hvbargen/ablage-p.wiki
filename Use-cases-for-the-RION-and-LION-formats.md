Jakob writes on http://tutorials.jenkov.com/rion/index.html:

> RION is as fast, compact, versatile, binary data format designed for data exchange in distributed systems. RION is versatile enough that it can also be used as a data storage format.

This is a very concise description.

I think about using the LION format (a modification fo RION) for data exchange and for storage.

The format is a lot more effective than XML or JSON, especially if the data is processed in the right way.

It would be ideal for logging/tracing, but also more general as a data exchange format for communication between browser/JS and backend server or between micro services and for and event-driven architectures.

It could also be used for storage of records in databases.

However, the format is self-describing. This is good in a way, because it allows us to store arbitrary data e.g. in a schema-less DB system or to handle schema evolution.
OTOH if we would store each record in the form of a key:value object, the key names (and in many cases the values) would be duplicated a lot, so this would be ineffective regarding memory.

But usually, DB systems (this is the IT world I came from, though not internally) do not store single records on disks.
Instead they work with BLOCKS, where one block has a fixed size (e.g. 8K) and may contain one or more records (wihth special handling if a single record doesn't fit into one block).
So if I think about processing records logically per row, but technically per block, and with a block size that in average contains 3 or more rows,
then using some kind of "back-referencing" the key names and the values allows for de-duplication.

So, inside one block, 3 rows describing old computers may be stored internally like this:

    array (
        object (
             key("vendor")   : string("Sinclair"),
             key("name")     : string("ZX81"),
             key("memoryKB") : int(1)
        ),
        object (
            ref(key-1)       : ref(val-1),
            ref(key-2)       : string("Spectrum 48K"),
            ref(key-3)       : int(48)
        ),
        object (
           ref(key-1)        : ref(val-1),
           ref(key-2)        : string("QL"),
           ref(key-3)        : null           # I don't remember...
        )
    )

The refs will probably only take 2 bytes each.
The keys and strings (all are short, < 16 bytes), take 1+characters bytes, the integers need 1-2 bytes, and the null value one byte.

So the 3 records in the block will occupy 

    +7 +5 +9  (keys "vendor", "name", "memoryKB")
    +9 +5 +13 (value strings "Sinclair", "ZX81", "QL")
    +1 +2     (ints 1, 48)
    +1        (null)
    +2        (for the information "array with 3 rows")
    +24       (for the 8 back-references)
    ----
    88 bytes.

The overhead for storing the key names within the block instead of only the values (like SQL databases do), is 42 bytes in this example.
So this is not too bad, and the overhead percentage decreases if more rows are stored.

Using LIONs table instead of an array, the same data can be stored much more effectively like this:

    table (
        row (
             key("vendor"),
             key("name"),
             key("memoryKB")
        ),
        row (
             string("Sinclair"),
             string("ZX81"),
             int(1)
        ),
        row (
             ref(val-1),
             string("Spectrum 48K"),
             int(48)
        ),
        row (
             ref(val-1),
             string("QL"),
             null
        ),
     )

With this kind of storage, only 2 instead of 8 references are needed, so we only need 70 bytes and the overhead of storing the column names is now only 21 bytes, and as before, the overhead percentage decreases if a block containt more rows.

I think the increased flexibility e.g. (schema-less storage support) outweighs the storage overhead in many cases.
