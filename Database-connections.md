Selio manages database connections by utilizing classes extending PHP's [PDO](http://php.net/manual/en/class.pdo.php) and [PDOStatement](http://php.net/manual/en/class.pdostatement.php). It adds minor improvements to them while still allowing to use Selio's database objects just like you would [PDO](http://php.net/manual/en/class.pdo.php) and [PDOStatement](http://php.net/manual/en/class.pdostatement.php).

## The db.php file
The _db.php_ file is located at _*/source/include/db.php_ and contains structured information about database connections used by Selio's classes. The file returns an array which is a list of arrays with information about the database connections:
```PHP
'connection_name' => [
    'driver' => '',
    'host' => '',
    'dbname' => '',
    'username' => '',
    'password' => '',
]
```

- **connection_name** is the name that identifies the database information
- **driver** is the database driver that is to be used. It can be any driver supported by [PDO](http://php.net/manual/en/class.pdo.php)
- **host** is the host name
- **dbname** is the database name
- **username** is the database username
- **password** is the database password

Additional array entries in the same format can be added in order to have more than one database connection information available at hand.

## Automatic database connections
Automatic database connections can only be created by a class extending [[PublicPage|PublicPage class]], [[AdminPage|AdminPage class]] or [[AjaxPage|AjaxPage class]] by hard-coding a database field inside the class where **connection_name** is the name of the connection mentioned above:
```PHP
class classname extends PublicPage {

    protected $db = 'connection_name';

}
```

Automatic database connections can also be created by a class extending the [[Base|Base class]] class in the same way as above. There is a minor exception that the class extending the [[Base|Base class]] class must explicitly pass true to the [[Base|Base class]] class' constructor:
```PHP
class classname extends Base {

    protected $db = 'connection_name';

    function __construct() {
        parent::__construct(true); // This enables the automatic database connection.

    }

}
```

The automatically established database connection is stored in a protected field variable and thus the connection can be used by calling `$this->connection`. Components of any type can use this very same connection in the same way.

## Manual database connections
While automatic database connections are convenient one may need more than one database connection. Automatic database connections are actually created by calling [[Base|Base class]] class' `connectToDatabase()` method in its constructor if a database connection name has been coded into the class as described above. Manual connections can be created by calling this very same method yourself and passing the database connection name to it inside a class derived from [[Base|Base class]]:
```PHP
$anotherConnection = $this->connectToDatabase('connection_name');
$yetAnotherConnection = $this->connectToDatabase('another_connection_name');
```

> **Note:** Selio's [[Database|Database class]] class stores any database connection objects and thus returns the existing connection on attempt to create a connection for the same connection name.

[[Base|Base class]] class' `connectToDatabase()` method is actually a wrapper around [[Database|Database class]] class' static `connect()` method and thus the latter can be used in classes and scripts that are not derived from [[Base|Base class]]:
```PHP
$connection = \selio\db\Database::connect('connection_name');
```

## See also
- [[Database class|Database class]]
- [[DatabaseConnection class|DatabaseConnection class]]
- [[DatabaseStatement class|DatabaseStatement class]]
- [[Base class|Base class]]
- [[PublicPage class|PublicPage class]]
- [[Adminpage class|AdminPage class]]
- [[AjaxPage class|AjaxPage class]]