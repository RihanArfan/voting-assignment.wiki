The application is programmed to store all data in a SQLite database. As Entity Framework Core is used, it would be simple to switch database to other alternatives such as MySQL, Microsoft SQL or PostgreSQL, which would be necessary if running the application in production as scaling up with multiple instances would need access to the same underlying data.

Refer to the class diagram to see the specifics of what is stored.

All votes are stored, and it would be possible to generate reports for the voting history of a voter and a timeseries graph of votes per party in an election with the data currently stored, along with which party has the most votes in an election.

The project only asks for a token, but for added security the post code could also be requested while signing in to greatly prevent the chance of brute-force. Furthermore, there is no way for a user to delete their data.