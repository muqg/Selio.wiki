# DatabaseStatement
**Namespace:** [[selio\db|selio.db namespace]]
```PHP
class DatabaseStatement extends PDOStatement
```
Class respresents an extended version of [PDOStatement](http://php.net/manual/en/class.pdostatement.php). It extends execute method in order to make it throw [[DatabaseException|DatabaseException class]] instead of returning `false` on failure.

---

## Methods
#### execute
```PHP
public function execute($input_parameters = null)
```
Executes a prepared statement. Extends the method by making it throw a [[DatabaseException|DatabaseException class]] instead of returning `false` on failure. See [PDOStatement](http://php.net/manual/en/class.pdostatement.php) for more information.

Returns `true` on success.

- **$input_paramenetrs** - An array of values with as many elements as there are bound parameters in the SQL statement being executed. See [PDOStatement::execute](http://php.net/manual/en/pdostatement.execute.php) for more information.

---