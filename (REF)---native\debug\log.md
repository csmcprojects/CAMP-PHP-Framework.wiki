# native\debug\log

## The log class allows programmers to add log entries to the application log and display it as needed.

All the public methods are static methods.

### Attributes

The are no attributes for this class but there are public constants used to set the level of the log entry.

```php
	const EMERGENCY = "emergency";		// System is unusable.
    const ALERT     = "alert";			// Action must be taken immediately.Example: Entire website down, database unavailable, etc. 
										// This should trigger the SMS alerts and wake you up.
    const CRITICAL  = "critical";		// Critical conditions. Example: Application component unavailable, unexpected exception.
    const ERROR     = "error";			// Runtime errors that do not require immediate action but should typically be logged and monitored.
    const WARNING   = "warning";		// Exceptional occurrences that are not errors.
    const NOTICE    = "notice";			// Normal but significant events.
    const INFO      = "info"; 			// Interesting events. Example: User logs in, SQL logs.
	const DEBUG		= "debug"; 			// Detailed debug information.
```

## Public Methods

### add

**Description: ** Adds a new message to the log.

**Parameters: **

* $level - One of the public constants that determine the level of the log.
* $entry - The log message.

**Example:**
```php
public static function test(){
		if($login === true){
			$wrap = "Login sucessfull.";
			log::add(log::NOTICE, "User logged in successfully.");
		} else {
			$wrap = "Login failed.";
			log::add(log::NOTICE, "Loggin failed.")
		}
        ios::out("", $wrap);
	}
```

### show

**Description: ** Displays the log.

**Example:**
```php
public static function test(){
		if($showLog === true){
                    log::show();
                }
	}
```