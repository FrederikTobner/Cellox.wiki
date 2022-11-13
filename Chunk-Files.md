A Chunk can be stored as a file on disk and executed at a later point in time.
A chunk file has the following structure:
 * ----file metadata------
 * ----top level chunk----

The metadata of a file starts with the compileflags stored in a single byte. It is followed by a byte indicating the major and another byte indicating the minor version of cellox that was used to create the chunk.

Each chunk is stored in three different segments:
 * ----constants-----
 * ----inner chunks--
 * ----bytecode------

The inner chunks segment contains all the functions that were declared in the parent chunk.