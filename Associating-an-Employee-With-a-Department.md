The relationship between an employee and a department is somewhat complex. Because an employee can potentially belong to more than one department, and, obviously, most departments will have more than one employee, it was necessary to set up a many-to-many relationship between the employees and departments.

Because of the way the data is managed, it was actually necessary to set up two separate many-to-one relationships, and tie them together through the use of intermediary objects.

Therefore, an intermediary object called an "office" was set up to serve that purpose. Each "office" is associated with a single department and a single employee; each department can be associated with multiple "offices" and each employee can be associated with multiple "offices".

A meta key in the structure of `_wpcf_belongs_[post_type]_id` is set up to associate the "office" with the appropriate department and employee.

There are a handful of steps you'll need to take in order to associate a new employee with a department.

1. Ensure you have the ID for the employee
1. Retrieve the ID for the department
1. Insert a new "office" (the intermediary post type). Ensure that you send the following fields:
    1. `title` - A semi-descriptive name for the link/relationship (for instance, employee name followed by department abbreviation)
    1. `status` - Always set to `publish`
    1. `office_department` - the ID of the department to which the employee should be associated
    1. `office_employee` - the ID of the employee to which the department should be associated
    1. `office_empdept-rel-last-name` - The employee's last name
    1. `office_empdept-rel-first-name` - The employee's first name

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
 * We need to retrieve the ID of the department to which the 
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

This time, though, you will use a URL structure of `/wp-json/wp/v2/office` to insert the new object.

In addition, as a reminder, the fields that you should send with the request are as follows:

1. `title` - A semi-descriptive name for the link/relationship (for instance, employee name followed by department abbreviation)
1. `status` - Always set to `publish`
1. `office_department` - the ID of the department to which the employee should be associated
1. `office_employee` - the ID of the employee to which the department should be associated
1. `office_empdept-rel-last-name` - The employee's last name
1. `office_empdept-rel-first-name` - The employee's first name

Some sample WordPress PHP code follows, which shows the process of inserting that new "office" object. In the sample below, the variable `$dept_id` represents the ID of the department that we retrieved above, and the variable `$empl_id` represents the ID of the employee that we retrieved above.

```php
<?php
/**
 * Set the authentication header
 */
$headers = array(
    'Authorization' => 'Basic ' . base64_encode( [username] . ':' . [password] ), 
);

/**
 * Define the base information that's needed to insert a new "office"
 */
$body = array(
	'title'  => 'New Employee -- UREL',
	'status' => 'publish', 
	'office_employee' => $empl_id, 
	'office_department' => $dept_id, 
	'office_empdept-rel-last-name' => 'Employee', 
	'office_empdept-rel-first-name' => 'New', 
);

/**
 * Define the base API URL for adding/updating meta data
 */
$url = 'http://umwwebmaster.staging.wpengine.com/directory/wp-json/wp/v2/office';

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
```