rstoetter\ctabledependencymanager\cTableDependencyManager
-------


* Class name: cTableDependencyManager
* Namespace: rstoetter\ctabledependencymanager



## description

The class cTableDependencyManager keeps the various dependencies to a certain target table. There can be lots of dependency paths to
a certain table in the database

Actually merely dependencies of a mysql database are supported

The class \rstoetter\ctabledependencymanager\cTableDependencyManager keeps all dependencies of the database, which refer to a
certain target table



## Usage:

 ```php

$schema_name = 'give me the name of my database';
$table_name = 'give me the name of an existing table in the schema';

// open the database
$mysqli = new mysqli(
                 'the database host',
                 'the database account name',
                 'the password of the database account',
                 $schema_name
             );


// retrieve the key column usage of the database
$obj_ac_key_column_usage = new \rstoetter\libsqlphp\cKEY_COLUMN_USAGE( $schema_name, $mysqli );

// build the sorted key column usage tree of the database
$obj_key_column_usage_tree = new \rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree( $obj_ac_key_column_usage );

// create the table dependency manager for the table $table_name
$obj_table_dependency_manager = new \rstoetter\ctabledependencymanager\cTableDependencyManager( $table_name, $obj_key_column_usage_tree );

// print the table dependecies managed by the table dependency manager
echo "\n in the database $schema_name refer the following tables to $table_name - directly and indirectly";

for ( $i = 0; $i < $obj_table_dependency_manager->GetTableDependencyCount( ); $i++ ) {

    // retrieve object of type \rstoetter\ctabledependencymanager\cTableDependency
    $obj_table_dependency = $obj_table_dependency_manager->GetTableDependency( $i );
    echo "\n ";
    // GetPathObject( ) returns type \rstoetter\ctabledependencymanager\cTableDependencyPath
    echo $obj_table_dependency->GetPathObject( )->AsString( );

}


 ```






## properties of class cTableDependencyManager
----------



-   [[cTableDependencyManager::$m_a_entries]]


-   [[cTableDependencyManager::$m_obj_key_column_usage_tree]]


-   [[cTableDependencyManager::$m_table_name]]


-   static  [[cTableDependencyManager::$m_version]]



## methods of class cTableDependencyManager
-------


* [[cTableDependencyManager::GetAllReferencingTables()]]



* [[cTableDependencyManager::GetTableDependency()]]



* [[cTableDependencyManager::GetTableDependencyCount()]]



* [[cTableDependencyManager::GetTreeObject()]]



* [[cTableDependencyManager::RefersTo()]]



* [[cTableDependencyManager::__construct()]]



* [[cTableDependencyManager::__destruct()]]


