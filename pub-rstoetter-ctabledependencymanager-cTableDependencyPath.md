rstoetter\ctabledependencymanager\cTableDependencyPath - of API Reference pub
-------


* Class name: cTableDependencyPath
* Namespace: rstoetter\ctabledependencymanager


## description

The class cTableDependencyPath implements the dependency between two tables in a tree of the
type \rstoetter\ckeycolumnusagetree\cKeyColumnUsageTree.

The class \rstoetter\ckeycolumnusagetree\cTableDependencyManager keeps all dependencies of the database, which refer to a
certain target table in objects of the type \rstoetter\ckeycolumnusagetree\cTableDependency which manage objects of type
\rstoetter\ctabledependencymanager\cTableDependencyPath among other things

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

// print the dependency paths found in the table dependency manager
echo "\n in the database $schema_name refer the following tables to $table_name - directly and indirectly";

for ( $i = 0; $i < $obj_table_dependency_manager->GetTableDependencyCount( ); $i++ ) {

    // retrieve object of type \rstoetter\ctabledependencymanager\cTableDependency
    $obj_table_dependency = $obj_table_dependency_manager->GetTableDependency( $i );
    echo "\n ";
    // GetPathObject( ) returns type \rstoetter\ctabledependencymanager\cTableDependencyPath
    echo $obj_table_dependency->GetPathObject( )->AsString( );

}


 ```




## properties of class cTableDependencyPath
----------


*   public [cTableDependencyPath::$m_a_path](pub-rstoetter-ctabledependencymanager-cTableDependencyPath%3A%3A%24m_a_path)
*   static  public [cTableDependencyPath::$m_version](pub-rstoetter-ctabledependencymanager-cTableDependencyPath%3A%3A%24m_version)

## methods of class cTableDependencyPath
-------

* [cTableDependencyPath::AddToPath()](pub-rstoetter-ctabledependencymanager-cTableDependencyPath%3A%3AAddToPath())
```
      public  mixed rstoetter\ctabledependencymanager\cTableDependencyPath::AddToPath(string $table_name)
```
* [cTableDependencyPath::AsString()](pub-rstoetter-ctabledependencymanager-cTableDependencyPath%3A%3AAsString())
```
      public  string rstoetter\ctabledependencymanager\cTableDependencyPath::AsString()
```
* [cTableDependencyPath::GetLevel()](pub-rstoetter-ctabledependencymanager-cTableDependencyPath%3A%3AGetLevel())
```
      public  integer rstoetter\ctabledependencymanager\cTableDependencyPath::GetLevel()
```
* [cTableDependencyPath::HasPathFor()](pub-rstoetter-ctabledependencymanager-cTableDependencyPath%3A%3AHasPathFor())
```
      public  boolean rstoetter\ctabledependencymanager\cTableDependencyPath::HasPathFor($refering_table_name, $target_table_name)
```
* [cTableDependencyPath::PathIsPart()](pub-rstoetter-ctabledependencymanager-cTableDependencyPath%3A%3APathIsPart())
```
      public  boolean rstoetter\ctabledependencymanager\cTableDependencyPath::PathIsPart(array $a_path)
```
* [cTableDependencyPath::PathObjectIsPart()](pub-rstoetter-ctabledependencymanager-cTableDependencyPath%3A%3APathObjectIsPart())
```
      public  boolean rstoetter\ctabledependencymanager\cTableDependencyPath::PathObjectIsPart(\rstoetter\cbalancedbinarytree\cTableDependencyPath $obj_path)
```
* [cTableDependencyPath::ReferingTable()](pub-rstoetter-ctabledependencymanager-cTableDependencyPath%3A%3AReferingTable())
```
      public  string rstoetter\ctabledependencymanager\cTableDependencyPath::ReferingTable()
```
* [cTableDependencyPath::TargetTable()](pub-rstoetter-ctabledependencymanager-cTableDependencyPath%3A%3ATargetTable())
```
      public  string rstoetter\ctabledependencymanager\cTableDependencyPath::TargetTable()
```
* [cTableDependencyPath::__construct()](pub-rstoetter-ctabledependencymanager-cTableDependencyPath%3A%3A__construct())
```
      public  \rstoetter\ctabledependencymanager\cTableDependencyPath rstoetter\ctabledependencymanager\cTableDependencyPath::__construct(array $a_path)
```
* [cTableDependencyPath::__destruct()](pub-rstoetter-ctabledependencymanager-cTableDependencyPath%3A%3A__destruct())
```
      public  mixed rstoetter\ctabledependencymanager\cTableDependencyPath::__destruct()
```
