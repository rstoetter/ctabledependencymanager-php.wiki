
# Reference of the github repository \\rstoetter\\ctabledependencymanager-php

## purpose

the repository rstoetter\\ctabledependencymanager-php helps you to keep track of the various table dependencies in a mysql database. It is able to find dependencies, which last over several tables between and to find dependencies with self-referring tables

## namespace

- The namespace of the classes is **\\rstoetter\\ctabledependencymanager**.

## The API for those, who want to use the classes in their code

  - the classes are listed in the **[Api Index](pub-rstoetter-ctabledependencymanager--index)**

- The repository consists of

  - The main class

    **[cTableDependencyManager](pub-rstoetter-ctabledependencymanager-cTableDependencyManager)** which implements the Table Dependency Manager

  - Helper classes 
    **[cTableDependency](pub-rstoetter-ctabledependencymanager-cTableDependency)** which implements a dependency between two tables
    **[cTableDependencyPath](pub-rstoetter-ctabledependencymanager-cTableDependencyPath)** which implements a
single dependency path

## The Dev API for developers, who want to add features to the classes or to subclass the classes

  - the classes are listed in the **[Api Index](dev-rstoetter-ctabledependencymanager--index)**

- The repository consists of

  - The main class

    **[cTableDependencyManager](dev-rstoetter-ctabledependencymanager-cTableDependencyManager)** which implements the Table Dependency Manager

  - Helper classes 
    **[cTableDependency](dev-rstoetter-ctabledependencymanager-cTableDependency)** which implements a dependency between two tables
    **[cTableDependencyPath](dev-rstoetter-ctabledependencymanager-cTableDependencyPath)** which implements a
single dependency path

## howto

## description  

The class cTableDependencyManager is the main class of the repository \\rstoetter\\ctabledependencymanager-php.

The class cTableDependencyManager keeps the various dependencies to a certain target table. There can be lots of dependency paths to a certain table in the database. The dependencies can consist of many tables, which establish the dependency between the source table and the target table. Self-referencing tables are considered, too
  
Actually merely dependencies of a mysql database are supported
  
  The class \\rstoetter\\ctabledependencymanager\\cTableDependencyManager keeps all dependencies of the database, which refer to a 
  certain target table


## helper classes

There are some helper classes, which are significantly involved in adding functionality to the class cTableDependencyManager:

* The class **cTableDependency** implements one dependency between two tables

* The class cTableDependency uses the class **cTableDependencyPath**, which implements the dependency between two tables and provides the table dependency path

You will need PHP 7 or later to use this repository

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

// print the table dependecies for the table $table_name managed by the table dependency manager
echo "\n in the database $schema_name refer the following tables to $table_name - directly and indirectly";

for ( $i = 0; $i < $obj_table_dependency_manager->GetTableDependencyCount( ); $i++ ) {

    // retrieve object of type \rstoetter\ctabledependencymanager\cTableDependency
    $obj_table_dependency = $obj_table_dependency_manager->GetTableDependency( $i );
    echo "\n ";
    // GetPathObject( ) returns type \rstoetter\ctabledependencymanager\cTableDependencyPath
    echo $obj_table_dependency->GetPathObject( )->AsString( );  
    
}


```

_____

## The API documentation

- If you want to use the repository \\rstoetter\\ctabledependencymanager-php in your projects, then use the reference: [[pub-rstoetter-ctabledependencymanager--index.md]]

- If you want to use protected methods and member variables by subclassing the classes of the repository \\rstoetter\\ctabledependencymanager-php in your projects, then use the reference: [[dev-rstoetter-ctabledependencymanager--index.md]]

_____




