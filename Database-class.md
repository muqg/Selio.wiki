# Database
**Namespace:** [[selio\db|selio.db namespace]]
```PHP
final class Database
```
This class handles database connections via [PDO](http://php.net/manual/en/class.pdo.php). It also loads the database dataset file and attempts to keep track of active database connections.

---

## Constants
#### STATEMENT_CLASS
```PHP
const STATEMENT_CLASS = '\\selio\\db\\DatabaseStatement';
```
**Type:** string

Holds the namespaced Selio class that is used instead of [PDOStatement](http://php.net/manual/en/class.pdostatement.php).

---

## Properties
#### dataset
```PHP
private static $dataset = null;
```
**Type:** array

Holds the db.php data, preloaded on the first connection attempt.

---

#### activeConnections
```PHP
private static $activeConnections = [];
```
**Type:** array

Holds the active connection objects. [Database::closeConnection()](#closeconnection) should be used in order to close a connection instantiated via this class.

---

## Methods
#### connect
```PHP
public static function connect(string $name) : DatabaseConnection
```

Creates a new connection for the specified connection name (see [[Database connections|Database connections]]). If a connection of that name is already active returns the active instance instead. Also preloads the database dataset on first connection attempt.
Connections instantiated via this method should be closed using [Database::closeConnection()](#closeconnection).

- **$name** - The connection name (see [[Database connections|Database connections]] for more information).

---

#### closeConnection
```PHP
public static function closeConnection(string $name)
```

Closes a connection on the [active connections](#activeconnections) list. This method is meant to be called in order to clear the tracked instance in this class when a connection needs to be closed before script execution terminates.

- **$name** - The connection name (see [[Database connections|Database connections]] for more information).

---

#### getDSN
```PHP
private static function getDSN(array $connectionData) : string
```

Constructs a valid dsn based on the connection data.

- **$connectionData** - Connection data in array format as in db.php file (see [[Database connections|Database connections]] for more information).

---