# Syncing Employee Information Between Banner and WordPress
## Retrieving Employee Information
You can refer to the plugin's readme to figure out how to retrieve employee information. All of the employee information should be publicly available, so you do not need any type of authentication to retrieve it.

## Updating Employee Information
### Authenticating Yourself
To begin with, you will need to be an authenticated WordPress user in order to update any employee information. For testing purposes, we are currently using Basic Auth with a username/password created specifically for this sync process. You may request the username/password combination from the UMW Webmaster to work with this.

### Matching Fields
**Native WordPress Fields**

* `title` => First Name Last Name (samaccountname)
* `ID` => A unique ID generated and used by WordPress (will not be present in Banner data, but will be necessary in order to update an existing employee)
* `status` => This should always be set to `publish` and does not correspond to any Banner/Active Directory fields

**Custom Meta Fields**

* `wpcf-first-name` => First Name
* `wpcf-last-name` => Last Name
* `wpcf-title` => Job Title
* `wpcf-email` => UMW Email Address
* `wpcf-phone` => UMW Phone Number (formatted as (###) ###-####)
* `wpcf-office-room-number` => UMW Office Number
* `wpcf-username` => Banner Username/SAMAccountName

These are all of the standard fields that you will be able to update for employees. Their department/building information is a bit more complex, and is outlined later in this document.

### Updating Basic Information
To update any of the information listed above, you will need to make an authenticated `PUT` or `POST` request to the REST API. 

In both situations described below, when updating an existing employee, you will **need the employee's WordPress post ID**, so you may need to retrieve the employee by different means (for instance, retrieve the employee by their username) in order to obtain the ID of that employee entry.

**Updating Native WordPress Fields**

The URL structure to update an existing employee is `/wp-json/wp/v2/employee/<id>`. For instance, to update the employee with a WordPress ID of `2162` on the staging version of the employee directory, you would send a `PUT` or `POST` request to `http://umwwebmaster.staging.wpengine.com/directory/wp-json/wp/v2/employee/2162`.

This URL is only useful for updating the employee's display name (in the format of `[First Name] [Last Name] ([samaccountname])` e.g. `Curtiss Grymala (cgrymala)`).

Your `PUT` or `POST` request should include the information that you want to update. For instance, to send a request using WordPress PHP to update the employee with an ID of 2162, you would use some code similar to the following:

```php
<?php
$body = array(
    'ID'     => 2162, 
    'title'  => 'Curtiss Grymala (cgrymala)', 
    'status' => 'publish', 
);
$headers = array(
    'Authorization' => 'Basic ' . base64_encode( [username] . ':' . [password] ), 
);
$args = array( 
    'method' => 'PUT', 
    'headers' => $headers, 
    'body' => http_build_query( $body ) 
);
$done = wp_remote_request( $url, $args );
$result = @json_decode( wp_remote_retrieve_body( $done ) );
```

The example above uses the following native PHP and WordPress functions:
* [`http_build_query()`](http://php.net/manual/en/function.http-build-query.php) - processes the body array and returns it as a URL-encoded string to be sent through the request.
* [`base64_encode()`](http://php.net/manual/en/function.base64-encode.php) - necessary to encode the Basic Auth username/password information.
* [`wp_remote_request()`](http://codex.wordpress.org/Function_Reference/wp_remote_request) - performs the actual PUT/POST request. This is a wrapper function in WordPress that attempts to utilize cURL first, but falls back to various other methods if cURL is not available on the server.
* [`wp_remote_retrieve_body()`](http://codex.wordpress.org/Function_Reference/wp_remote_retrieve_body) - processes the response from the request, and retrieves the meat of it.
* [`json_decode()`](http://php.net/manual/en/function.json-decode.php) - decodes a JSON string into a native PHP string, array or object.

**Updating Custom Meta Fields**

In order to update the "custom meta fields" mentioned above, you will need to make a few requests. Since this employee will already have some custom meta information associated with it, you'll need to get the list of that information before you can update any of it.

The first step you need to take is to retrieve all of the existing meta information. You can do that by sending a `GET` request to `/wp-json/wp/v2/posts/<id>/meta`. For instance, in order to retrieve all of the meta information associated with the employee with an ID of 2162 on the staging site, you would send a GET request to `http://umwwebmaster.staging.wpengine.com/directory/wp-json/wp/v2/posts/2162/meta`.

The meta information is considered private by the API, so this GET request will need to be authenticated.

Once you have retrieved all of the existing meta data, you'll need to run a separate request to add/update each individual field.

For instance, in order to update the first name and last name of the employee with an ID of 2162, you will first need to run a query to retrieve all of that employee's existing meta data; then you will need to run a query to update the employee's first name, then you will need to run another query to update the employee's last name.

If you are updating an existing field, you will need to run a `PUT` request. If you are adding a new field that doesn't already exist, you need to run a `POST` request.

Following is some sample WordPress PHP code that would update that user's meta data.

```php
<?php
/**
 * Define the meta data that we want to add/update for the employee
 */
$meta = array(
	(object)array(
		'key'   => 'wpcf-username', 
		'value' => 'cgrymala',
	), 
	(object)array(
		'key'   => 'wpcf-first-name', 
		'value' => 'Curtiss', 
	), 
	(object)array(
		'key'   => 'wpcf-last-name', 
		'value' => 'Grymala', 
	), 
);

/**
 * Define the base API URL for adding/updating meta data
 */
$url = 'http://umwwebmaster.staging.wpengine.com/directory/wp-json/wp/v2/posts/2162/meta';

/**
 * Set the authentication header
 */
$headers = array(
    'Authorization' => 'Basic ' . base64_encode( [username] . ':' . [password] ), 
);

/**
 * Set up our request arguments
 * To begin with, we are querying for all of the meta data associated
 * 		with this employee
 */
$args = array( 
    'method' => 'GET', 
    'headers' => $headers, 
    'body' => ''
);
/**
 * Request the data
 */
$done = wp_remote_request( $url, $args );
/**
 * Process the returned data and convert it back into PHP from JSON
 */
$existing_meta_data = @json_decode( wp_remote_retrieve_body( $done ) );

/**
 * Loop through the meta data we want to add/modify so we can run an API
 *		request for each field
 */
foreach ( $meta as $m ) {
	/**
	 * Set a temporary variable to hold the request URL
	 * This variable will be modified below, which is why we're not 
	 * 		just using the original $url variable
	 */
	$u = $url;
	
	/**
	 * We now loop through all of the meta data we retrieved from the 
	 * 		existing post, so we can see if the meta data we're trying 
	 * 		to manipulate already exists
	 */
	foreach ( $existing_meta_data as $o ) {
		if ( $o->key != $m->key )
			continue;
		
		/**
		 * If the field we're trying to manipulate exists in the data 
		 * 		we retrieved from the employee, we need to add the meta 
		 * 		data ID to the API URL
		 */
		if ( $o->key == $m->key ) {
			$u .= '/' . $o->id;
			$m->id = $o->id;
		}
		
		/**
		 * Add the meta key and new value to the API request via the URL
		 */
		$u = add_query_arg( array( 'key' => urlencode( $m->key ), 'value' => urlencode( $m->value ) ), $u );
		/**
		 * If the meta field already exists for the employee, we need to run a 
		 * 		PUT request
		 * If it doesn't, we need to run a POST request
		 */
		if ( property_exists( $m, 'id' ) ) {
			$u = add_query_arg( 'id', intval( $m->id ), $u );
			$method = 'PUT';
		} else {
			$method = 'POST';
		}
				
		if ( 'PUT' == $method ) {
			$args['method'] = 'PUT';
			$tmp = wp_remote_request( $u, $args );
		} else {
			$args['method'] = 'POST';
			$tmp = wp_safe_remote_post( $u, $args );
		}
	}
}
```

### Adding a New Employee
The URL structure to create a new employee entry is `/wp-json/wp/v2/employee'. For instance, to add a new employee to the directory, you would send a `POST` request to `http://umwwebmaster.staging.wpengine.com/directory/wp-json/wp/v2/employee`.

**Adding the Employee**

The first step is to actually add the employee to the directory. You should send the `title` and `status` for the employee, and capture the request response. That request response will be an object that includes the new WordPress ID for the new employee.

**Adding Employee Data**

The next step is to add the custom meta data for the employee. Once you have inserted the employee and retrieved the ID for that new entry, you'll need to insert all of the meta data. Because this is a new entry, we know that there is no existing meta data in the database for this entry, so you can run `POST` requests for each meta field without needing to retrieve any existing data.

Some sample code below shows the process of inserting a new employee and adding all of the appropriate meta data to that new employee on the staging server, using WordPress PHP.

```php
/**
 * Define the base information that's needed to insert a new employee
 */
$body = array(
	'title'  => 'New Employee (nemploye)',
	'status' => 'publish',
);

/**
 * Define the meta data that we want to add for the employee
 */
$meta = array(
	(object)array(
		'key'   => 'wpcf-username', 
		'value' => 'nemploye',
	), 
	(object)array(
		'key'   => 'wpcf-first-name', 
		'value' => 'New', 
	), 
	(object)array(
		'key'   => 'wpcf-last-name', 
		'value' => 'Employee', 
	), 
	(object)array(
		'key'   => 'wpcf-title', 
		'value' => 'Fake Test Person', 
	), 
	(object)array(
		'key'   => 'wpcf-email', 
		'value' => 'nemploye@umw.edu', 
	), 
	(object)array(
		'key'   => 'wpcf-phone', 
		'value' => '(123) 456-7890', 
	), 
	(object)array(
		'key'   => 'wpcf-office-room-number', 
		'value' => 'Room 1408', 
	), 
);

/**
 * Define the base API URL for adding/updating meta data
 */
$url = 'http://umwwebmaster.staging.wpengine.com/directory/wp-json/wp/v2/employee';

/**
 * Set the authentication header
 */
$headers = array(
    'Authorization' => 'Basic ' . base64_encode( [username] . ':' . [password] ), 
);

/**
 * Set up our request arguments to insert the new employee
 */
$args = array( 
    'method' => 'POST', 
    'headers' => $headers, 
    'body' => $body
);

/**
 * Perform the initial insertion request
 * This should create the new employee entry, and return that employee object
 */
$done = wp_safe_remote_post( $url, $args );

/**
 * Process the returned data and convert it back into PHP from JSON
 */
$new_employee = @json_decode( wp_remote_retrieve_body( $done ) );
if ( is_wp_error( $new_employee ) || ( ! is_object( $new_employee ) && ! is_array( $new_employee ) ) ) {
	echo $new_employee->get_error_message();
	die();
}

/**
 * Make sure that the employee was inserted into WordPress properly, and 
 * 		grab the ID of that new entry
 * The employee should be an object, so we'll look for the id property of 
 * 		that object; if it's an array instead, we'll try to get the id key
 * 		of that array.
 * If we can't get the ID of the employee, we need to bail out.
 */
if ( is_object( $new_employee ) && property_exists( $new_employee, 'id' ) ) {
	$id = $new_employee->id;
} else if ( is_array( $new_employee ) && array_key_exists( 'id', $new_employee ) ) {
	$id = $new_employee['id'];
} else {
	echo 'Invalid post ID. The employee was not inserted into WordPress correctly.';
	die();
}

/**
 * Set a new URL to add the new meta data for the new employee
 */
$url = 'http://umwwebmaster.staging.wpengine.com/directory/wp-json/wp/v2/posts/' . $id . '/meta';

/**
 * Loop through the meta data we want to add/modify so we can run an API
 *		request for each field
 */
foreach ( $meta as $m ) {
	/**
	 * Set a temporary variable to hold the request URL
	 * This variable will be modified below, which is why we're not 
	 * 		just using the original $url variable
	 */
	$u = $url;
	
	/**
	 * Add the meta key and new value to the API request via the URL
	 */
	$u = add_query_arg( array( 'key' => urlencode( $m->key ), 'value' => urlencode( $m->value ) ), $u );
	
	/**
	 * Set up and run a POST request to insert the new meta data
	 */
	$args['method'] = 'POST';
	$tmp = wp_safe_remote_post( $u, $args );
}
```

### Complex Relationships
Each employee is matched up with their appropriate department(s) and building(s) through somewhat complex relationships. In order to update an employee's department or building, you will need to understand the underlying structure of those relationships.