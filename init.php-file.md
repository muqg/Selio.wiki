Selio's **init.php** is located at **web_root/source/init.php**. This is the initialization script for the whole project. It sets some constants, autoloader, initializes [[settings|settings]] and defines a few functions for global usage. Including this file in PHP scripts that do not follow the Selio model allows for the usage of Selio's autoloader and [[settings|settings]] while leaving the rest up to you. This is useful for example when creating cron job scripts.

---

## Autoloader
Selio's default autloader loads classes from inside the **web_root/source/classes** directory and throws a `ClassException` on failure to locate a class. The `ClassException` is defined inside the **init.php** file.

---

## Constants
#### SELIO_VERSION
```PHP
const SELIO_VERSION = 'year.iteration'
```
**Type:** string

This constant holds Selio's currently installed [[version|versioning]]. It should **NOT** be modified manually because it might interfere with Selio's updating.

---

#### SELIO_ROOT
```PHP
define('SELIO_ROOT', strtr(realpath(__DIR__ . '/..'), '\\', '/'))
```
**Type:** string

This is equal to the parent directory of **init.php**'s path, as can be seen from the definition. This constant is used by Selio internally to locate and manage resources.

It is not recomended to use this constant in production on your own. Directory and URL getter methods in [[Base|base class]] should be used instead to write future proof code.

---

## Global functions
#### setting
```PHP
function setting(string $key)
```
Returns a Selio [[setting|settings]] value. Alternatively the global constant [[SELIO_SETTINGS|settings]] may be used, but this function will aim to simplify usage and perform safety and crash checks in the future. In other words, it is a syntatic sugar access.

- **$key** - The key to the [[setting|settings]]. 

---

#### redirect
```PHP
function redirect(string $location, string $message, int $responseCode = 301)
```
Redirects to a URL location, logs a message and exits execution.

- **$location** - The header location to redirect to.
- **$message** - The message to log and exit with.
- **$responseCode** - Redirection response code.

---

#### getArrayElementRecursively
```PHP
function getArrayElementRecursively(string $key, array $arr)
```
Returns a nested array element by digging array keys recursively or `null` if it is not found. It is not recomended to use this in production since it might be subject to change or removal at any moment.

- **$key** - The key to the array element. A recursive key consists of keys separated by slashes (/) which are split and used as array keys on each array level.
- **$arr** - The subject array to get an element from.