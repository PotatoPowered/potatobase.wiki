Potatobase\DB\Table
===============

Class Table

This class is an extension to the default migration tools Table object. The goal of this object is to extend the base
table so that we can provide some default column builders and other tools.


* Class name: Table
* Namespace: Potatobase\DB
* Parent class: Phinx\Db\Table







Methods
-------


### addCreated

    \Phinx\Db\Table Potatobase\DB\Table::addCreated()

Add a Created Timestamp Column

This function is a simple accessor to allow a universal design for the created timestamp.

* Visibility: **public**




### addModified

    \Phinx\Db\Table Potatobase\DB\Table::addModified()

Add a Modified Timestamp Column

This function is a simple accessor to allow a universal design for the modified timestamp.

* Visibility: **public**




### addVarChar

    \Phinx\Db\Table Potatobase\DB\Table::addVarChar(string $name, integer $size, boolean $nullable, string $default)

Add a varchar column to the table

This function will be used to add a different styles of varchar type columns to the table. It can be called
directly but it is recommended to use the specific column creation methods.

* Visibility: **public**


#### Arguments
* $name **string** - &lt;p&gt;Name of the column to add&lt;/p&gt;
* $size **integer** - &lt;p&gt;Character limit of the new column&lt;/p&gt;
* $nullable **boolean** - &lt;p&gt;Is the field be nullable&lt;/p&gt;
* $default **string** - &lt;p&gt;The default value for the field&lt;/p&gt;



### addTinyText

    \Phinx\Db\Table Potatobase\DB\Table::addTinyText(string $name, boolean $nullable, string $default)

Add a tiny varchar column to the table

This function adds a 25 character length varchar column to the table.
  + **Type:** varchar
  + **Size:** 25
  + **Nullable:** false
  + **Default:**  null

* Visibility: **public**


#### Arguments
* $name **string** - &lt;p&gt;Name of the column to add&lt;/p&gt;
* $nullable **boolean** - &lt;p&gt;Is the field be nullable&lt;/p&gt;
* $default **string** - &lt;p&gt;The default value for the field&lt;/p&gt;


