rstoetter\ctabledependencymanager\cTableDependencyPath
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



-   [[cTableDependencyPath::$m_a_path]]


-   static  [[cTableDependencyPath::$m_version]]



## methods of class cTableDependencyPath
-------


* [[cTableDependencyPath::AddToPath()]]



* [[cTableDependencyPath::AsString()]]



* [[cTableDependencyPath::GetLevel()]]



* [[cTableDependencyPath::HasPathFor()]]



* [[cTableDependencyPath::PathIsPart()]]



* [[cTableDependencyPath::PathObjectIsPart()]]



* [[cTableDependencyPath::ReferingTable()]]



* [[cTableDependencyPath::TargetTable()]]



* [[cTableDependencyPath::__construct()]]



* [[cTableDependencyPath::__destruct()]]


