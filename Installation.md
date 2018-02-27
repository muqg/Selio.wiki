## Installation
Download the [source](https://github.com/muqg/Selio) and move all contents from the **dist** folder to your website root folder. Then execute the **setup.php** script which performs any installation steps. Then navigate to **source/include** path where you will find:
- **settings.php** where you can manually manage [[settings|Settings]].
- **db.php** containing [[database connections|Database connections]] information in format initially presented in the file. You should fill in any database information for [[database connections|Database connections]] that you would like to use. This can be changed at any time.
- **.htpasswd** containing login information for the administration. The login information is in the same format as traditional **.htpasswd** files `username:password_hash` and is a temporary built-in method for authentication. The difference is that this file's password is encoded using [password_hash](http://php.net/manual/en/function.password-hash.php) function instead of [md5](https://en.wikipedia.org/wiki/MD5) which is traditionally used in **.htpasswd**. Default username is `selio` and password is `admin`. Feel free to manually change the username and password  so that they suit you.

Also make sure to check Selio's [[.htaccess file|.htaccess file]] and modify it to match your needs.

**Selio currently supports PHP 7.0+**

> **Note:** Installation will be improved in the future in order to be made simpler and require less manual intervention.

## Updating
In order to update an existing Selio application download the [source](https://github.com/muqg/Selio) and place the **dist** folder inside your website root folder. Then place the **update.php** inside the **dist** folder and run the **dist/update.php** script. That's all...

> It is advisable to learn more about the [[versioning|Versioning]] of Selio before updating.