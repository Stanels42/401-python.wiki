## General Security
The most common types of attacks are those that use some form of code injection. Either with SQL or Cross-site scripting. The first is a lot easier to understand for me. It's basically when a hacker can create a SQL query and inject it into the site to collect information or otherwise tamper with the Database. The other is when someone has client side code that can injected into a server allowing them either special permissions or bypassing the security layer.
## Security with Django
#### Code Injection
While Django templates help cover some cases of code injection they aren't perfect. Most of the time it is an HTML based attack that can cause the most harm.
#### SQL Injection
While Django allows for custom SQL queries it is import to use the sparingly. On top of that keeping close control over what variables the user has any control over.