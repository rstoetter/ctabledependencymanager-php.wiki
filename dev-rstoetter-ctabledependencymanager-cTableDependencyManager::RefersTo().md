Method RefersTo( )  - of API Reference dev
-----
```
 public   boolean rstoetter\ctabledependencymanager\cTableDependencyManager::RefersTo(string $referrer, string $referenced_table_name)
```
* Namespace : rstoetter\ctabledependencymanager
* Class name: [cTableDependencyManager](dev-rstoetter-ctabledependencymanager-cTableDependencyManager)
* This method is defined by the class rstoetter\ctabledependencymanager\cTableDependencyManager

Returns true, if there is a dependency between the table with the name $referrer and the table $referenced_table_name





#### Arguments
* $referrer **string** - &lt;p&gt;the name of the source table which could refer to the target table $referenced_table_name (perhaps with some table dependencies between)&lt;/p&gt;
* $referenced_table_name **string** - &lt;p&gt;the target table&lt;/p&gt;


#### Returns
    boolean true, if there is a dependency from $referrer to $referenced_table_name




