The relationship between an employee and a building is fairly simple, but will require some preliminary queries to gather information before you can manipulate it.

## Retrieving a Building
To begin with, you will need to retrieve the building information. You will need the WordPress ID for the appropriate building before you can add that information to the employee profile.

To retrieve a specific building, you should use the SearchWP API to search for buildings that match the criteria you're able to provide. That request should be sent to `/wp-json/swp_api/search?post_type=building&s=<building name>` For instance, in order to retrieve the listing for "Eagle Village" from the staging server, you should send a request to `http://umwwebmaster.staging.wpengine.com/directory/wp-json/swp_api/search?post_type=building&s=Eagle%20Village`.

Following is some sample WordPress PHP code showing how we could retrieve the data for Eagle Village from the staging server.

```php
<?php
$url = 'http://umwwebmaster.staging.wpengine.com/directory/wp-json/swp_api/search?post_type=building&s=' . urlencode( 'Eagle Village' );
$args = array(
	'method'  => 'GET', 
	'headers' => array(), 
	'body'    => ''
);

$request = wp_safe_remote_get( $url, $args );
$result = @json_decode( wp_remote_retrieve_body( $result ) );
```

## Associating a Building With an Employee
There are two ways to associate the building with the employee, now.

### Standard Editing
The first is to actually edit the employee, as has been outlined in the [Adding/Modifying Employees](https://github.com/UMWEDU/umw-directory-syndication/wiki/Adding-and-Modifying-Employees) document. In this case, you would simply need to provide the employee's WordPress ID and send a value for the `employee_building` meta field.

In this case, you would want to push a new value for the `employee_building` field.

### Meta Queries
The second option is for you to update the specific meta field that needs to be updated. To do that, you would follow the instructions explained within the Updating Individual Meta Values section of the Adding/Modifying Employees document.

In this case, you would want to push a new value for the `_wpcf_belongs_building_id` field.