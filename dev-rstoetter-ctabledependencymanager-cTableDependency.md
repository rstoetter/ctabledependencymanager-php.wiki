rstoetter\ctabledependencymanager\cTableDependency - of API Reference dev
-------


* Class name: cTableDependency
* Namespace: rstoetter\ctabledependencymanager


## description

The class cTableDependency implements the dependency between two tables in a tree of the
type \rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree.

The class \rstoetter\ctabledependencymanager\cTableDependencyManager keeps all dependencies of the database, which refer to a
certain target table

The member variable $m_a_path consists of table names. The first entry is the table, from which the dependency is starting from and
the last entry in $m_a_path is the table the path is referring to. Between the source table and the target table there can be lots of
other tables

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

// print all table dependencies managed by the table dependency manager
echo "\n in the database $schema_name refer the following tables to $table_name - directly and indirectly";

for ( $i = 0; $i < $obj_table_dependency_manager->GetTableDependencyCount( ); $i++ ) {

    // retrieve object of type \rstoetter\ctabledependencymanager\cTableDependency
    $obj_table_dependency = $obj_table_dependency_manager->GetTableDependency( $i );
    echo "\n ";
    // GetPathObject( ) returns type \rstoetter\ctabledependencymanager\cTableDependencyPath
    echo $obj_table_dependency->GetPathObject( )->AsString( );

}


 ```




## properties of class cTableDependency
----------


*   public [cTableDependency::$m_obj_path](dev-rstoetter-ctabledependencymanager-cTableDependency%3A%3A%24m_obj_path)
*   public [cTableDependency::$m_table_name](dev-rstoetter-ctabledependencymanager-cTableDependency%3A%3A%24m_table_name)
*   static  public [cTableDependency::$m_version](dev-rstoetter-ctabledependencymanager-cTableDependency%3A%3A%24m_version)

## methods of class cTableDependency
-------

* [cTableDependency::GetPathObject()](dev-rstoetter-ctabledependencymanager-cTableDependency%3A%3AGetPathObject())
```
      public  \rstoetter\cbalancedbinarytree\cTableDependencyPath rstoetter\ctabledependencymanager\cTableDependency::GetPathObject()
```
* [cTableDependency::__construct()](dev-rstoetter-ctabledependencymanager-cTableDependency%3A%3A__construct())
```
      public  \rstoetter\ctabledependencymanager\cTableDependency rstoetter\ctabledependencymanager\cTableDependency::__construct(string $table_name, array $a_path)
```
