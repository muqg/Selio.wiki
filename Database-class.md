This class handles database connections via PDO. It also loads the database dataset file and attempts to keep track of active database connections.

**Namespace:** \selio\db

# Constants
#### STATEMENT_CLASS
```PHP
const STATEMENT_CLASS = '\\selio\\db\\DatabaseStatement';
```
**Type:** string

Holds the namespaced Selio class that is used instead of [PDOStatement](http://php.net/manual/en/class.pdostatement.php).

---

# Properties
#### dataset
```PHP
private static $dataset = null;
```
**Type:** array

Holds the db.php data preloaded on the first connection attempt.

---

#### activeConnections
```PHP
private static $activeConnections = [];
```
**Type:** array

Holds the active connection objects. [Database::closeConnection()](####closeConnection) should be used in order to close a
connection instantiated via this class.

---

# Methods
#### connect()

---

#### closeConnection()

---

#### getDSN()