The relationship between an employee and a department is somewhat complex. Because an employee can potentially belong to more than one department, and, obviously, most departments will have more than one employee, it was necessary to set up a many-to-many relationship between the employees and departments.

Because of the way the data is managed, it was actually necessary to set up two separate many-to-one relationships, and tie them together through the use of intermediary objects.

Therefore, an intermediary object called an "office" was set up to serve that purpose. Each "office" is associated with a single department and a single employee; each department can be associated with multiple "offices" and each employee can be associated with multiple "offices".

A meta key in the structure of `_wpcf_belongs_[post_type]_id` is set up to associate the "office" with the appropriate department and employee.

There are a handful of steps you'll need to take in order to associate a new employee with a department.

1. Ensure you have the ID for the employee
1. Retrieve the ID for the department
1. Insert a new "office" (the intermediary post type)
1. Retrieve the ID for that new "office"
1. Insert a new meta field for `_wpcf_belongs_employee_id` for the "office" that uses the employee ID as the value
1. Insert a new meta field for `_wpcf_belongs_department_id` for the "office" that uses the department ID as the value

## Get the Employee ID
If you just inserted a new employee, you should have gotten the employee's WordPress ID as part of the response when you inserted that item.

If you do not have the employee ID, you will need to follow the procedures in the earlier documentation explaining how to get the ID for that employee.

Some sample WordPress PHP code for retrieving the employee ID can be seen below.

```php
<?php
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
} else if ( is_object( $employee ) && property_exists( $employee, 'id' ) ) {
	$empl_id = $employee->id;
} else if ( is_array( $employee ) && array_key_exists( 'id', $employee ) ) {
	$empl_id = $employee['id'];
} else {
	echo 'Unknown error. The employee was not retrieved properly.';
	die();
}
```

## Get the Department ID
The most efficient way to retrieve the department ID is most likely to use the SearchWP API to search for a unique string that will return the department. For instance, if you are searching for University Relations, try `/wp-json/swp_api/search?post_type=department&s=University Relations`. If all goes well, you should retrieve a result set with just one item included. You can then grab the `id` property of that individual result.

Following is some sample WordPress PHP code to retrieve the department "University Relations and Communications".

```php
<?php
/**
 * We first need to retrieve the ID of the department to which the 
 * 		employee should be associated
 */
$url = 'http://umwwebmaster.staging.wpengine.com/directory/wp-json/swp_api/search?post_type=department&s=' . urlencode( 'University Relations and Communications' );

/**
 * Set the authentication header
 */
$headers = array(
    'Authorization' => 'Basic ' . base64_encode( [username] . ':' . [password] ), 
);

$args = array(
    'method' => 'GET', 
    'headers' => $headers, 
    'body' => '', 
);

$result = wp_safe_remote_get( $url, $args );
$departments = @json_decode( wp_remote_retrieve_body( $result ) );

/**
 * We'll grab the first result in the department list and hope that's the right one
 */
if ( is_array( $departments ) ) {
	$dept = array_shift( $departments );
	
	if ( is_wp_error( $dept ) ) {
		echo $dept->get_error_message();
		die();
	} else if ( is_object( $dept ) && property_exists( $dept, 'id' ) ) {
		$dept_id = $dept->id;
	} else if ( is_array( $dept ) && array_key_exists( 'id', $dept ) ) {
		$dept_id = $dept['id'];
	} else {
		echo 'Unknown error retrieving Department.';
		die();
	}
}
```

Although the code above is using authentication, it is most likely not necessary when retrieving the department ID.

## Insert a New "Office"
Again, the "office" is an intermediary post type that serves the sole purpose of connecting the many-to-many relationship between departments and employees.

To insert a new office, you'll need to follow a process similar to the process you followed to insert a new employee.

The office will only need a `title` and a `status` of `publish`. The title does not need to be unique, as it is not used anywhere on the front-end. It's recommended that the title be semi-descriptive of the link between the employee and the department, in case there's data corruption somewhere.

This time, though, you will use a URL structure of `/wp-json/wp/v2/office` to insert the new object.