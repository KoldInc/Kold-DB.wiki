Table - in essence, a persistent data structure. Consists a binary blob (file) and an index, which is loaded to in-memory ds upon loading (unless too large!). Supports Get, Put, Delete.

Database - a collection of tables under a single name. This should be configurable in max size, max number of files. Supports create / delete table.

Backend client to retrieve data from db (i.e nuget / npm package)

Query Parser - makes strings into sequences of calls to Table API
