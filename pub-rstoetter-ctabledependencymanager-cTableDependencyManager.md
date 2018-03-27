rstoetter\ctabledependencymanager\cTableDependencyManager - of API Reference pub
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


*   public [cTableDependencyManager::$m_a_entries](pub-rstoetter-ctabledependencymanager-cTableDependencyManager%3A%3A%24m_a_entries)
*   public [cTableDependencyManager::$m_table_name](pub-rstoetter-ctabledependencymanager-cTableDependencyManager%3A%3A%24m_table_name)
*   static  public [cTableDependencyManager::$m_version](pub-rstoetter-ctabledependencymanager-cTableDependencyManager%3A%3A%24m_version)

## methods of class cTableDependencyManager
-------

* [cTableDependencyManager::GetTableDependency()](pub-rstoetter-ctabledependencymanager-cTableDependencyManager%3A%3AGetTableDependency())
```
      public  \rstoetter\ctabledependencymanager\cTableDependency rstoetter\ctabledependencymanager\cTableDependencyManager::GetTableDependency(integer $index)
```
* [cTableDependencyManager::GetTableDependencyCount()](pub-rstoetter-ctabledependencymanager-cTableDependencyManager%3A%3AGetTableDependencyCount())
```
      public  integer rstoetter\ctabledependencymanager\cTableDependencyManager::GetTableDependencyCount()
```
* [cTableDependencyManager::GetTreeObject()](pub-rstoetter-ctabledependencymanager-cTableDependencyManager%3A%3AGetTreeObject())
```
      public  \rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree rstoetter\ctabledependencymanager\cTableDependencyManager::GetTreeObject()
```
* [cTableDependencyManager::RefersTo()](pub-rstoetter-ctabledependencymanager-cTableDependencyManager%3A%3ARefersTo())
```
      public  boolean rstoetter\ctabledependencymanager\cTableDependencyManager::RefersTo(string $referrer, string $referenced_table_name)
```
* [cTableDependencyManager::__construct()](pub-rstoetter-ctabledependencymanager-cTableDependencyManager%3A%3A__construct())
```
      public  \rstoetter\ctabledependencymanager\cTableDependencyManager rstoetter\ctabledependencymanager\cTableDependencyManager::__construct(string $table_name, \rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree $obj_key_column_usage_tree)
```
* [cTableDependencyManager::__destruct()](pub-rstoetter-ctabledependencymanager-cTableDependencyManager%3A%3A__destruct())
```
      public  mixed rstoetter\ctabledependencymanager\cTableDependencyManager::__destruct()
```
