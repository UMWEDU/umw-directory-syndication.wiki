In order to remove an employee completely from the database, you will need to perform a few steps.

1. Retrieve the WordPress ID of the employee being removed
1. Identify and remove any associated employee/department relationships ("office" objects)
1. Delete the employee

## Retrieve the WordPress ID of an Employee
As outlined in the ["Get the Employee ID"](https://github.com/UMWEDU/umw-directory-syndication/wiki/Associating-an-Employee-With-a-Department#get-the-employee-id) section of the **Employee/Department Relationships** document, you can find an employee by that employee's samaccountname/Banner username by sending a request to `/wp-json/wp/v2/employee/username/<username>`.

## Identifying and Removing Employee/Department Relationships
Follow the process outlined in the ["Employee/Department Relationships for Existing Employees"](https://github.com/UMWEDU/umw-directory-syndication/wiki/Associating-an-Employee-With-a-Department#employeedepartment-relationships-for-existing-employees) section of the **Employee/Department Relationships** document to retrieve a list of existing relationships between the employee and any departments in the directory.

You can then follow the process in the ["Deleting Existing Offices"](https://github.com/UMWEDU/umw-directory-syndication/wiki/Associating-an-Employee-With-a-Department#deleting-existing-offices) section of that document to delete all of the existing relationships.

## Deleting an Employee
To finish the process of removing an employee from the directory, you will need to send an authenticated `DELETE` request to `/wp-json/wp/v2/employee/<id>` using the employee's WordPress ID. You should set the `force` query parameter to `1` in order to force the complete deletion of the employee object from the database.

## Full Example
Some sample WordPress PHP code follows, showing how to completely delete an employee with the username of `nemploye`.

```php
<?php
/**
 * Set the authentication header
 */
$headers = array(
    'Authorization' => 'Basic ' . base64_encode( [username] . ':' . [password] ), 
);

/**
 * First, let's retrieve the employee ID, in case we don't have it
 */
$url = 'http://umwwebmaster.staging.wpengine.com/directory/wp-json/wp/v2/employee/username/nemploye';

$args = array(
	'method' => 'GET', 
	'headers' => array(), 
	'body' => '', 
);

$result = wp_safe_remote_get( $url, $args );
$employee = @json_decode( wp_remote_retrieve_body( $result ) );

if ( is_wp_error( $employee ) ) {
	echo $employee->get_error_message();
	die();
}

if ( is_array( $employee ) ) {
	$employee = array_shift( $employee );
}

if ( is_object( $employee ) && property_exists( $employee, 'id' ) ) {
	$empl_id = $employee->id;
} else if ( is_array( $employee ) && array_key_exists( 'id', $employee ) ) {
	$empl_id = $employee['id'];
} else {
	echo 'Unknown error. The employee was not retrieved properly.';
	die();
}

/**
 * Next, we need to retrieve a resultset of all of the employee/department 
 * 		relationships associated with this employee
 */
$url = 'http://umwwebmaster.staging.wpengine.com/directory/wp-json/swp_api/search?post_type=office&meta_query[key]=_wpcf_belongs_employee_id&meta_query[value]=' . $empl_id;
$result = wp_safe_remote_get( $url, $args );
$relationships = @json_decode( wp_remote_retrieve_body( $result ) );

/**
 * Loop through the result set and permanently delete 
 * 		any employee/department relationships for this 
 * 		employee
 */
foreach ( $relationships as $rel ) {
	$u = 'http://umwwebmaster.staging.wpengine.com/directory/wp-json/wp/v2/office/' . $rel->id;
	$u = add_query_arg( 'force', true, $u );
	$args['method'] = 'DELETE'; 
	$args['headers'] = $headers;
	
	$result = wp_remote_request( $u, $args );
}

/**
 * Permanently delete the employee
 */
$url = 'http://umwwebmaster.staging.wpengine.com/directory/wp-json/wp/v2/employee/' . $empl_id;
$url = add_query_arg( 'force', true, $url );
/**
 * We already set our args when deleting the employee/department
 * 		relationships above, so we don't really need to re-set 
 * 		them
 */
$result = wp_remote_request( $url, $args );
```