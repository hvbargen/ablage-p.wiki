# The LION Format

Jakob Jenkov created the RION format (see https://github.com/nanosai/rion-ops-java), which can be seen as an alternative to CBOR etc.

When I saw this about 2 years ago (?), I thought that it could be very useful.
In fact in my day-work company, I rewrote an object-structure serializazion/deserialization routine using this format and it was blazingly fast.

Looking at the specification more closely, I found that there were some bit combinations left for extending the format.
So I created the LION format which specified the combinations.

The acronym LION for language independent object notation is a very good description for the format and it allows for puns with bytes and chunks.
Unfortunately I was a bit in a hurry and I forgot to publish it to GitHub or a similar public code repository.

A key difference between LION and RION is that LION defines a shortcut for repeated values.
OTOH a newer release of the RION format supports (in beta status AFAIK) references and thus the de/serialization of cyclic graphs.
Maybe I'll publish the LION format on GH one day.

