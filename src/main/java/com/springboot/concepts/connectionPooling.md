Connection Pooling is a technique used in software systems (especially in database-driven applications) to reuse and manage a pool of active connections instead of creating a new connection every time one is needed. It improves performance, reduces latency, and efficiently manages resources.

Why Connection Pooling is Needed
Creating a new database connection is expensive (time and memory-wise).
High-traffic applications can overload the database if every request opens a new connection.
Connection pooling reuses existing connections, reducing the overhead.


HikariConfig config = new HikariConfig();
config.setJdbcUrl("jdbc:mysql://localhost:3306/mydb");
config.setUsername("user");
config.setPassword("pass");
config.setMaximumPoolSize(10);

HikariDataSource ds = new HikariDataSource(config);

Connection conn = ds.getConnection();
// Use connection
conn.close(); // returns to pool, not actually closed