Setting up local database  
(http://192.168.1.229/phpmyadmin - for alpha users  
 http://192.168.0.250/phpmyadmin - for beta users) for your project:

1. Create a database on the local server.  

2. Import your backed up sql file into the database.  

3. Run the query by replacing "database_name"(2 places) and "username"(3 places) in the following query:     

```
CREATE USER 'username'@'%' IDENTIFIED BY '***';GRANT USAGE ON `database_name`.* TO 'username'@'%' IDENTIFIED BY '***' WITH MAX_QUERIES_PER_HOUR 0 MAX_CONNECTIONS_PER_HOUR 0 MAX_UPDATES_PER_HOUR 0 MAX_USER_CONNECTIONS 0;GRANT ALL PRIVILEGES ON `database_name`.* TO 'username'@'%';  
```

4 . Use this user for database connection instead of default root user.  
