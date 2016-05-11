# Syncing Employee Information Between Banner and WordPress
## Retrieving Employee Information
You can refer to the plugin's readme to figure out how to retrieve employee information. All of the employee information should be publicly available, so you do not need any type of authentication to retrieve it.

## Updating Employee Information
### Authenticating Yourself
To begin with, you will need to be an authenticated WordPress user in order to update any employee information. For testing purposes, we are currently using Basic Auth with a username/password created specifically for this sync process. You may request the username/password combination from the UMW Webmaster to work with this.

### Matching Fields
**Native WordPress Fields**

* `post_title` => First Name Last Name (samaccountname)
* `ID` => A unique ID generated and used by WordPress (will not be present in Banner data, but will be necessary in order to update an existing employee)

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

In both situations described below, when updating an existing employee, you will need the employee's WordPress post ID, so you may need to retrieve the employee by different means (for instance, retrieve the employee by their username) in order to obtain the ID of that employee entry.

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

In order to update the "custom meta fields" mentioned above, you will need to use the URL structure of `/wp-json/wp/v2/posts/<id>/meta`. For instance, to update any of the meta information on the staging server for the employee with an ID of `2162`, you would use `http://umwwebmaster.staging.wpengine.com/directory/wp-json/wp/v2/posts/2162/meta`.

Again, your `PUT` or `POST` request should include the information you want to update.

### Adding a New Employee
The URL structure to create a new employee entry is `/wp-json/wp/v2/employee'. For instance, to add a new employee to the directory, you would send a `PUT` or `POST` request to `http://umwwebmaster.staging.wpengine.com/directory/wp-json/wp/v2/employee`.

### Complex Relationships
Each employee is matched up with their appropriate department(s) and building(s) through somewhat complex relationships. In order to update an employee's department or building, you will need to understand the underlying structure of those relationships.