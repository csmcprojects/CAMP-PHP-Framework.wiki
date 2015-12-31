# native\framework\config

## This class is responsible of the configuration of the instance and parsing of the config file information.

All the public methods are static methods.

### Attributes

The are no attributes for this class.

## Public Methods

### getSalt

**Description: ** Returns the application salt.

**Return: **string

**Example:**
```php
public static function test(){
    ios::out(config::getSalt());
    //Outputs: 423%"$#%23fd3ewT&%#YTGf3e5T$"#
}
```

### getInstanceInfoDetails

**Description: ** The instance info details (app_name, url, image).

**Return: ** Returns an empty array if not set. Else a multidimensional associate array.

**Example:**
```php
public static function test(){
    $instanceInfo = getInstanceInfoDetails();
    ios::out("This website name is ".$instanceInfo["app_name"]." and the url is ".$instanceInfo["url"]." .");
    //Outputs: This website name is myWebsiteName and the url is http://mywebsitename.com .
}
```

### getInstanceHtmlDetails

**Description: ** Returns an array with the instance info as set in the config file.
                  The instance html info details (charset, viewport, generator, base,
	          favicon, user_lang, description, keywords, author, robots, atst, amwac, amawsbs).

**Return: ** Returns an empty array if not set. Else a multidimensional associate array.

**Example:**
```php
public static function test(){
    $instanceInfo = getInstanceHtmlDetails();
    ios::out("This website is set for ".$instanceInfo["user_lang"]." language.");
    //Outputs: This website is set for en language.
}
```

### getInstanceDatabaseDetails

**Description: **Returns an array with the instance omysqli database connection details as set in the config file.
                 This method retrieves the information directly from the config file each time

**Return: ** Returns an empty array if not set. Else a multidimensional associate array (host, user, password, db).

**Example:**
```php
public static function test(){
    $instanceInfo = getInstanceDatabaseDetails();
    ios::out("This website database is hosted in ".$instanceInfo["host"]." .");
    //Outputs: This website database is hosted in localhost .
    //Of course you SHOULD NOT display this kind of information
}
```