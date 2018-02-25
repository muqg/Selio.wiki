## Structure overview
```
website-root
    assets
        js
            admin
            pub
            selio
        css
            admin
            pub
        ...other asset folders
    source
        classes
            ajax
            components
            pages
                admin
                pub
            routes
            selio
                db
                page
                ...other classes
        include
            selio
            BaseExtension.php
            db.php
            settings.php
        init.php
    .htaccess
    index.php
```

## website root path
The website root folder contains the [source](#source-path) folder and [assets](#assets-path) folder of Selio. You can also find the [[.htaccess file|.htaccess file]] and the **index.php** which every page and request should be redirected to from within the [[.htaccess file|.htaccess file]].
```
website-root
    assets
        ...
    source
        ...
    .htaccess
    index.php
```

## assets path

## source path

## source/include path

## source/classes path

## General rules
Feel free to create any paths and files you like so long as they suit you and get the job done. Any files located within a parent directory named `selio` can be used in any possible way as they are provided. It is advisable not to modify any of these core files since any changes will be lost upon update. Most core Selio files provide the needed extensibility though some parts may be missing. In a case that you think a modification is needed or extensibility is lacking, please, create a new [issue](https://github.com/muqg/Selio/issues) explaining why and what modification is needed or is lacking and in what way.