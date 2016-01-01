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
    $instanceInfo = config::getInstanceInfoDetails();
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
    $instanceInfo = config::getInstanceHtmlDetails();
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
    $instanceInfo = config::getInstanceDatabaseDetails();
    ios::out("This website database is hosted in ".$instanceInfo["host"]." .");
    //Outputs: This website database is hosted in localhost .
    //Of course you SHOULD NOT display this kind of information
}
```

### getInstanceStartupDetails

**Description:** Returns the full qualified classname and method to be executed on startup as well the GET parameters.
                 If the user is logged in a different set of parameters is send as set in the config file.

**Return: ** Redirects to a erro page if not set. The full qualified classname, method and GET parameters if set and the class and method exist(classname, method, GET parameters). An empty array if set but the class or method don't exist.

**Example:**
```php
public static function test(){
    $instanceInfo = config::getInstanceStartupDetails();
    ios::out("This webapp initializes with the following class ".$instanceInfo[0]." and the following method
             ".$instanceInfo[1]." and with parameters ".$instanceInfo[2]." .");
    //Outputs: This webapp initializes with the following class \csmc\modules\csmc\myModule and the following method
    //         myMethod and with parameters parameter1value/parameter2value .
    //Of course you SHOULD NOT display this kind of information
}
```

### setInstanceTimezoneDetails

**Description:** Sets the timezone as configured in the config file.

**Return:** True if timezone set successfully. False if timezone identifier is invalid.

**Example:**
```php
public static function test(){
    if(config::setInstanceTimezoneDetails() == true){
        $wrap = "Timezone set!";
    } else {
        $wrap = "Timezone not set! Invalid timezone identifier.";
    }
    ios::out("", $wrap);
}
```

### getInstanceTimezoneDetails

**Description:** Sets the timezone as configured in the config file.

**Return:** True if timezone set successfully. False if timezone identifier is invalid.

**Example:**
```php
public static function test(){
    $wrap = "This server is set to the ".config::getInstanceTimezoneDetails()." timezone.";
    ios::out($wrap);
    //Outputs: This server is set to the Europe/Lisbon timezone.
}
```