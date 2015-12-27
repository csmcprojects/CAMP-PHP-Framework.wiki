#omysqli
## The omysqli class is allows to connect to a mysql database and perform any query as necessary.
This class is the only class from the native namespace that you **MUST create an instance of**. The others can be accessed statically.
### Attributes
* protected $omysqli - This variable holds the database connection object and it is returned by the construct of the class when a new instance is created.
* public $errorFlag - This variable is set to false by default. If any problem occurs with the connection the value is set to true.

## Public Methods

### error
Description: Returns a verbose error about a mysqli query
Return type: string

Example:
``php
<?php
    namespace csmc\modules\myModuleNamespace;
    use csmc\native\db\omysqli as omysqli;
    class myClass{
	 	public static myCoolMethod(){
	 		$myCon = new omysqli();
	 		$wrap = "";
	 		if($data = $omysqli->dataExecute("SELECT * FROM table", "id,name,age")){
	 			//show stuff
	 		} else {
	 			$wrap .= "An error occurred: ". $myCon->error();
	 		}
	 		ios::out($wrap);
	 	}
 	}
?>
``
	