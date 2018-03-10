# PageComponent
**Namespace:** [[selio\page|selio.page namespace]]
```PHP
abstract class PageComponent extends \selio\Base
```

This class allows for an easy creation of page component objects that hold a reference to the current page instance and allow for the usage of its features.

While its constructor accepts no parameters it should always be called when overriding it in extending classes.

---

## Properties
#### connection
```PHP
protected $connection;
```
**Type:** [[DatabaseConnection|DatabaseConnection class]]

Holds the current database connection instance. It is the same connection as the one instantiated automatically for the current page object. See [[database connections|Database connections]] for more information.

---
#### pageInstance
```PHP
protected $pageInstance;
```
**Type:** [[Page|Page class]]

Holds the reference to the current page instance object.

---

## Methods
#### initialize
```PHP
public function initialize()
```
Method is used to perform any initialization before building the component. It is also called by Selio along the page's initialization method when [[routing|Routing]] to the component.

---

#### build
```PHP
public function build()
```
Used to build the component and output its contents. Not calling this method allows for the usage of its other features without rendering/building it and thus allowing for a simple component code reusage.

This method is called by Selio in the place of the page's content method when [[routing|Routing]] to the component.

---