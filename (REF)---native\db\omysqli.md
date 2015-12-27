#omysqli
## The omysqli class is allows to connect to a mysql database and perform any query as necessary.
This class is the only class from the native namespace that you **MUST create an instance of**. The others can be accessed statically.
### Attributes
* protected $omysqli - This variable holds the database connection object and it is returned by the construct of the class when a new instance is created.
* public $errorFlag - This variable is set to false by default. If any problem occurs with the connection the value is set to true.

## Public Methods

### error
**Description:** Returns a verbose error about a mysqli query.

**Return type:** string

**Example:**
```php
    public static function test(){
	$myCon = new omysqli();
        $wrap = "";
        if($data = $myCon->boolExecute("SET a=1")){
            //show stuff
        } else {
            $wrap .= "An error occurred: ". $myCon->error();
        }
        ios::out($wrap);
        //outputs: An error occurred: Unknown system variable 'a'
	}
```

### sanitize
**Description:** Sanitizes a string using real_escape_string, htmlentities and strip_tags.

**Return type:** string

**Example:**
```php
	public static function test(){
            $omysqli = new omysqli();
	    $wrap = $omysqli->sanitize(".nfcç/&40º#!\"\$\"!''dsad'.uO)%&(/E$%R\"\$#");
	    return ios::out($wrap);
            //outputs: .nfcç/&40º#!\"$\"!\'\'dsad\'.uO)%&(/E$%R\"$#
        }
```	

### sanitize
**Description:** Sanitizes a string using real_escape_string, htmlentities and strip_tags.

**Return type:** string

**Example:**
```php
	public static function test(){
            $omysqli = new omysqli();
	    $wrap = $omysqli->sanitize(".nfcç/&40º#!\"\$\"!''dsad'.uO)%&(/E$%R\"\$#");
	    return ios::out($wrap);
            //outputs: .nfcç/&40º#!\"$\"!\'\'dsad\'.uO)%&(/E$%R\"$#
        }
```

### dataExecute
**Description:** Returns a multidimensional associative array of data from a SELECT type query.

**Parameters:**
1. $query - The query string to be executed. Depending on the query this method is more appropriate for SELECT query's.
2. $rows - The rows names used in the associative array. They MUST be at least the same that are requested in the SELECT query. 

**Return type:** 
1. Single array - When there is only one result from the query.
2. Associative array - When there are multiple results from the query.
3. Boolean false - When the query fails to execute.

**Example: Single result **
```php
	public static function test(){
            $omysqli = new omysqli();
            $result = $omysqli->dataExecute("SELECT * FROM myTable", "id,name");
            var_dump($result);
            echo "My name is ".$result["name"]." and my id is ".$result["id"].".";
            //output example : array(2) {["id"]=> string(1) "1", ["name"]=> string(3) "Max" }
            //                 My name is Max and my id is 1.
        }
```
**Example: Multiple results **
```php
	public static function test(){
            $omysqli = new omysqli();
            $result = $omysqli->dataExecute("SELECT * FROM myTable", "id,name");
            var_dump($result);
            foreach($result as $key => $value){
                echo "My name is ".$result["name"]." and my id is ".$result["id"].".";
            }
            //output example : array(2){ [0] => array(2) {["id"]=> string(1) "1",
            //                 ["name"]=> string(3) "Max" }, [1] => array(2) {["id"]=> string(1)
            //                 "1", ["name"]=> string(3) "Max" }}
            //                 My name is Max and my id is 1.
            //                 My name is John and my id is 2.
        }
```

### countExecute
**Description:** Returns a certain number from a COUNT type query.

**Parameters:**
1. $query - The query string to be executed.

**Return type:** integer

**Example:**
```php
	public static function test(){
            $omysqli = new omysqli();
	    $count = $omysqli->countExecute("SELECT COUNT(column_name) FROM table_name");
	    return ios::out("I counted ".$count." values.");
            //output example: I counted 8 values.
        }
```

### boolExecute
**Description:** Executes a query that does not return a value. Returns true if the query executes successfully and false otherwise.

**Parameters:**
1. $query - The query string to be executed.

**Return type:** boolean(true or false)

**Example:**
```php
	public static function test(){
            $omysqli = new omysqli();
	    if($omysqli->boolExecute("UPDATE table_name SET column1=value1 WHERE some_column=some_value;"){
                $wrap = "The table was updated!";
            } else {
                $wrap = "Something went wrong: ". $omysqli->error();
            }
	    return ios::out($wrap);
            //output example: The table was updated!
            //output example: Something went wrong: Invalid column
        }
```