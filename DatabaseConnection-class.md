# DatabaseConnection
**Namespace:** [[selio\db|selio.db namespace]]
```PHP
class DatabaseConnection extends PDO
```

Class represents an extended version of [PDO](http://php.net/manual/en/class.pdo.php). It extends query and execution methods in order to make them throw [[DatabaseException|DatabaseException class]] instead of returning `false` on failure.

---

## Methods
#### exec
```PHP
public function exec($query) : int
```
Execute an SQL statement and return the number of affected rows. Method is extended to throw a [[DatabaseException|DatabaseException class]] on failure instead of returning `false`. See [PDO::exec](http://php.net/manual/en/pdo.exec.php) for more information.

Returns the number of rows that were modified or deleted by the SQL statement you issued. If no rows were affected, returns 0.

- **$query** - The SQL statement to prepare and execute. Data inside the query should be properly escaped.

---

#### query
```PHP
public function query($statement) : DatabaseStatement
```
Executes an SQL statement, returning a result set as a [[DatabaseStatement|DatabaseStatement class]] object. Method is extended to throw a [[DatabaseException|DatabaseException class]] on failure instead of returning `false`. See [PDO::query](http://php.net/manual/en/pdo.query.php) for more information.

- **$statement** - The SQL statement to prepare and execute. Data inside the query should be properly escaped.

---