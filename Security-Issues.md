* Identify sensitive information kept by your software. Explain how you plan to protect it.

> Passwords - Use a hash function to protect the passwords

> Email, Location (Institution), Phone Number - Store in separate database

> Two-Factor authentication for the database account.

* Identify possible attack vectors, that is, ways malicious users could try to use your software to escalate their privileges. This includes root access to your server, access to other user's sensitive information (say via XSS attacks), root access to your database, etc. Explain protection plan.

> SQL/HTML Injection - Firebase and Android studio automatically adjust the input strings 