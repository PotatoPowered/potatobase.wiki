Potatobase\Migration\AbstractMigration
===============

Class AbstractMigration

This class is an extension to the CakePHP AbstractMigration class that allows us to specify our own Table Class so
that we can use the new functionality that we have added.


* Class name: AbstractMigration
* Namespace: Potatobase\Migration
* Parent class: Migrations\AbstractMigration







Methods
-------


### table

    \Potatobase\DB\Table Potatobase\Migration\AbstractMigration::table(string $tableName, array $options)

Returns an instance of the <code>\Table</code> class.

You can use this class to create and manipulate tables.

* Visibility: **public**


#### Arguments
* $tableName **string** - &lt;p&gt;Table Name&lt;/p&gt;
* $options **array** - &lt;p&gt;Options&lt;/p&gt;


