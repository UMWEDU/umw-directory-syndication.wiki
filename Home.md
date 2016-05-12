# Syncing Employee Information Between Banner and WordPress
## Retrieving Employee Information
You can refer to the plugin's readme to figure out how to retrieve employee information. All of the employee information should be publicly available, so you do not need any type of authentication to retrieve it.

## Updating Employee Information
### Authenticating Yourself
To begin with, you will need to be an authenticated WordPress user in order to update any employee information. For testing purposes, we are currently using Basic Auth with a username/password created specifically for this sync process. You may request the username/password combination from the UMW Webmaster to work with this.

To use Basic Auth, you will need to concatenate the username and the password, with a colon in between the two, then base64 encode that entire string. That base64 encoded string should be sent as an `Authorization` header with the request.

### Matching Fields
**Native WordPress Fields**

* `title` => First Name Last Name (samaccountname)
* `ID` => A unique ID generated and used by WordPress (will not be present in Banner data, but will be necessary in order to update an existing employee)
* `status` => This should always be set to `publish` and does not correspond to any Banner/Active Directory fields

**Custom Meta Fields**

* `employee_first-name` => First Name
* `employee_last-name` => Last Name
* `employee_title` => Job Title
* `employee_email` => UMW Email Address
* `employee_phone` => UMW Phone Number (formatted as (###) ###-####)
* `employee_office-room-number` => UMW Office Number
* `employee_username` => Banner Username/SAMAccountName

These are all of the standard fields that you will be able to update for employees. Their department/building information is a bit more complex, and is outlined later in this document.

### Updating Employee Information
To update any of the information listed above, you will need to make an authenticated `PUT` or `POST` request to the REST API. 

In both situations described below, when updating an existing employee, you will **need the employee's WordPress post ID**, so you may need to retrieve the employee by different means (for instance, retrieve the employee by their username) in order to obtain the ID of that employee entry.

The URL structure to update an existing employee is `/wp-json/wp/v2/employee/<id>`. For instance, to update the employee with a WordPress ID of `1234` on the staging version of the employee directory, you would send a `PUT` or `POST` request to `http://umwwebmaster.staging.wpengine.com/directory/wp-json/wp/v2/employee/1234`.

This URL is only useful for updating the employee's display name (in the format of `[First Name] [Last Name] ([samaccountname])` e.g. `Curtiss Grymala (cgrymala)`).

Your `PUT` or `POST` request should include the information that you want to update. For instance, to send a request using WordPress PHP to update the employee with an ID of 2162, you would use some code similar to the following:

```php
<?php
$url = 'http://umwwebmaster.staging.wpengine.com/directory/wp-json/wp/v2/employee/2162';
/**
 * Build out the body of the request as an associative array with 
 * 		the field names as the keys, and the field values as the
 * 		array values.
 */
$body = array(
	'ID'                  => 2162, 
	'title'               => 'New Employee (nemploye)', 
	'status'              => 'publish', 
	'employee_username'   => 'nemploye', 
	'employee_first-name' => 'New', 
	'employee_last-name'  => 'Employee', 
	'employee_title'      => 'API Tester', 
	'employee_email'      => 'nemploye@umw.edu', 
	'employee_phone'      => '(123) 456-7890', 
	'employee_office-room-number' => 'Room 1408', 
);
/**
 * Set the necessary headers for the API request. In this case, the 
 * 		only header necessary is the Authorization header. That should 
 * 		be a base64 encoded string that concatenates the username and 
 * 		the password with a colon between the two.
 */
$headers = array(
    'Authorization' => 'Basic ' . base64_encode( UMW_ALERTS_USER_NAME . ':' . UMW_ALERTS_USER_PWD ), 
);
/**
 * Set up the request arguments, including the method, necessary 
 * 		headers, and the body of the request
 */
$args = array( 
    'method' => 'PUT', 
    'headers' => $headers, 
    'body' => http_build_query( $body ) 
);
/**
 * Perform the PUT request
 */
$done = wp_remote_request( $url, $args );
/**
 * Store the returned value (a JSON object) in case we need it 
 * 		for use later in the process
 */
$result = @json_decode( wp_remote_retrieve_body( $done ) );
```

The example above uses the following native PHP and WordPress functions:
* [`http_build_query()`](http://php.net/manual/en/function.http-build-query.php) - processes the body array and returns it as a URL-encoded string to be sent through the request.
* [`base64_encode()`](http://php.net/manual/en/function.base64-encode.php) - necessary to encode the Basic Auth username/password information.
* [`wp_remote_request()`](http://codex.wordpress.org/Function_Reference/wp_remote_request) - performs the actual PUT/POST request. This is a wrapper function in WordPress that attempts to utilize cURL first, but falls back to various other methods if cURL is not available on the server.
* [`wp_remote_retrieve_body()`](http://codex.wordpress.org/Function_Reference/wp_remote_retrieve_body) - processes the response from the request, and retrieves the meat of it.
* [`json_decode()`](http://php.net/manual/en/function.json-decode.php) - decodes a JSON string into a native PHP string, array or object.

### Adding a New Employee
The URL structure to create a new employee entry is `/wp-json/wp/v2/employee'. For instance, to add a new employee to the directory, you would send a `POST` request to `http://umwwebmaster.staging.wpengine.com/directory/wp-json/wp/v2/employee`. The process is essentially the same as the process outlined above for editing an employee, but you will not include the `ID` parameter in your request body. You should, at a minimum, include the `title`, `status` (always set to `publish`), `employee_username`, `employee_first-name` and `employee_last-name`.

### Complex Relationships
Each employee is matched up with their appropriate department(s) and building(s) through somewhat complex relationships. In order to update an employee's department or building, you will need to understand the underlying structure of those relationships.