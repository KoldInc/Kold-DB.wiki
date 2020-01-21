entries (blob) - log- structured (append only)

write in efficient chunks - right now the buffer for RecordLog class is 8k
read in efficient chunks - ?

API
construct a table from a file / stream - load the index.
Get - hash the key, find in index, get offset in blob, return offset
Put - write to RecordLog, update index
Delete - same as put with some kind of known value
destructor will write index back to file to maintain consistency.
