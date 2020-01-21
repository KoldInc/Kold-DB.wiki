I strongly suggest we have a full test case.
An organization needs a database to manage its registered clients and products / assets.
Build it's frontend & backend, define its database and perform tests that way.

a very common thing to do is to get a user's purchase history and render relevant results on the home page after login. What would it take to support something like ---
Users table -> user purchases -> purchases table -> last 10 entries by date -> extract keywords.
Products table -> contains some keywords -> render to screen ?